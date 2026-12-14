# PIE 테스트 가이드

> Unreal MCP(`unreal-mcp`)로 PIE 테스트를 시작하기 전에 읽는다.
> 기대 동작은 이 문서가 아니라 해당 기능의 설계 문서와 코드에서 확인한다. 복제 정책은 `core/network.md`.

---

## 1. 순서

1. 설계 문서와 코드에서 **기대 동작**을 정한다.
2. PIE 실행 여부, 현재 맵, dirty 패키지를 확인한다.
3. 테스트에 쓰이는 에셋 값(입력 액션, 초기 데이터)을 에디터에서 읽는다.
4. PIE 를 시작하고 초기 상태를 읽는다.
5. **테스트할 조작(입력, GE 적용, RPC 호출 등)을 1회 실행해 상태가 실제로 바뀌는지 확인한다.** 안 바뀌면 본 테스트로 넘어가지 않는다.
   조작 없이 초기 상태만 검사하는 테스트는 이 단계를 건너뛴다.
6. 본 테스트를 실행한다.
7. 로그를 확인하고 PIE 를 종료한 뒤, dirty 패키지가 생기지 않았는지 확인한다.

---

## 2. MCP 사용법

- 도구 탐색: `list_toolsets` → `describe_toolsets` → `describe_tools`(스키마) → `call_tool`.
  인자 이름을 추측하지 않는다. 세트 전체 스키마는 매우 크므로 필요한 도구만 조회한다.
- 호출이 백그라운드로 넘어가고 결과가 알림으로 올 수 있다. 앞 결과에 의존하는 호출은 결과를 받은 뒤 보낸다.
- 여러 단계는 `PythonScriptingTools.execute_python` 하나로 묶는다. 처음 쓰기 전에 `read_me` 를 호출한다.
  - 마지막 표현식이 반환값이다. 다른 도구는 `await call_tool('세트.도구', 인자=값)` 으로 부른다.
  - 대기는 `await asyncio.sleep()`. `time.sleep` 은 거부된다.
  - 변수는 다음 호출로 이어지지 않는다. 아래 예제의 `les`, `worlds`, `owner` 등을 쓰는 스크립트에는 그 정의를 함께 넣는다.
  - 예외가 나면 그때까지 모은 값도 반환되지 않는다. 진단용 읽기는 항목별로 `try` 로 감싼다.
  - Python 에 노출되지 않은 프로퍼티와 함수가 많다. getter 가 없으면 `get_editor_property()` 를 시도한다.
  - 반환값은 실패 목록과 요약만 담는다.

| 용도 | 도구 |
|------|------|
| 입력 | `InputToolset.InputToolset.ApplyInput` |
| GA · GE · 어트리뷰트 · 태그 | `GASToolsets.AbilitySystemInspectorToolset` |
| 로그 | `Engine.LogSubsystem.GetLogEntries` |

로그에는 에디터를 켠 뒤의 기록이 모두 있다. `pattern` 에 시각을 넣어 이번 PIE 구간만 거른다.

---

## 3. PIE 시작과 종료

`EditorAppToolset.StartPIE` 에는 플레이어 수와 넷 모드 옵션이 없다.
지정하려면 아래 방식을 쓴다. 설정 복사본을 넘기므로 사용자 설정은 바뀌지 않는다.

```python
import asyncio
les = unreal.get_editor_subsystem(unreal.LevelEditorSubsystem)
assert not les.is_in_play_in_editor(), 'PIE already running'

PLAYERS = 3   # total players; a listen server counts the host
s = les.get_play_settings()
s.set_editor_property('play_net_mode', unreal.PlayNetMode.PIE_LISTEN_SERVER)
s.set_editor_property('play_number_of_clients', PLAYERS)
s.set_editor_property('run_under_one_process', True)   # other processes are unreachable
les.editor_request_begin_play_with_settings(s)

ready = False
for _ in range(50):
    await asyncio.sleep(0.5)
    ws = list(unreal.EditorLevelLibrary.get_pie_worlds(True))
    if len(ws) == PLAYERS and all(
            len(unreal.GameplayStatics.get_all_actors_of_class(w, unreal.EWECharacter)) >= PLAYERS for w in ws):
        ready = True
        break
ready
```

- 종료는 `les.editor_request_end_play()`. `is_in_play_in_editor()` 가 `False` 가 될 때까지 기다린다.
- 스크립트가 실패해도 PIE 는 켜져 있을 수 있다. 다시 시작하기 전에 상태를 확인한다.

---

## 4. 월드와 플레이어 식별

```python
worlds = list(unreal.EditorLevelLibrary.get_pie_worlds(True))
CH = [{c.get_editor_property('player_state').get_editor_property('player_id'): c
       for c in unreal.GameplayStatics.get_all_actors_of_class(w, unreal.EWECharacter)} for w in worlds]
server = [i for i, w in enumerate(worlds) if unreal.SystemLibrary.is_server(w)][0]
owner = {p: i for i, m in enumerate(CH) for p, c in m.items() if c.is_locally_controlled()}
# CH[world_index][player_id] -> that player's character as seen in that world
```

월드 간 대응은 `player_id` 로 한다. 액터와 서브오브젝트의 이름은 월드마다 다른 대상을 가리킬 수 있다.

---

## 5. 입력

입력을 다루는 테스트에만 필요하다. `press()` 는 §4 의 `worlds` 와 `owner` 를 쓴다.

```python
async def press(p, key, v=1.0, d=0.1):
    r = await call_tool('InputToolset.InputToolset.ApplyInput', request={
        'entries': [{'key': {'keyName': key}, 'value': {'x': v, 'y': 0, 'z': 0}}],
        'durationSeconds': d, 'world': worlds[owner[p]]})
    e = r['entries'][0]
    assert e['bHasHandler'] and e['handledTicks'] > 0, e
    return e
```

- 입력 액션 직접 주입보다 **실제 키**를 쓴다. 매핑 컨텍스트까지 함께 검사된다.
- 입력 액션을 `durationSeconds = 0` 으로 주입하면 핸들러가 실행되지 않을 수 있다.

---

## 6. 검사 작성

- 매 단계가 **직전과 다른 상태**를 기대하게 한다. 그러지 않으면 아무 일이 없어도 통과한다.
- 구별할 수 있는 테스트 데이터를 쓴다. 결과가 같아 보이는 값끼리는 변화를 검출할 수 없다.
- 조작한 플레이어뿐 아니라 **모든 월드의 모든 플레이어**를 검사한다.
- 처음 일어나는 변화와 반복되는 변화를 둘 다 넣는다. 복제 경로가 다를 수 있다.
- 복제를 기다린 뒤 읽는다. 일찍 읽으면 정상 동작도 실패로 보인다.
- 지연 · 손실은 월드마다 콘솔 명령 `NetEmulation.PktLag 100`, `NetEmulation.PktLoss 5` 로 걸고 `NetEmulation.Off` 로 푼다.
  로그의 `LogNet: PktLag set to` 로 적용을 확인한다.

---

## 7. 버그인가, 의도인가, 테스트 오류인가

**테스트 오류 → 의도된 동작 → 버그** 순으로 배제한다.

### ① 테스트 오류를 의심할 신호

- 호스트를 포함해 **모든 플레이어가 똑같이** 실패한다.
- 상태가 처음부터 한 번도 바뀌지 않았다.
- `handledTicks` 가 0 이거나, 반환값을 확인하지 않았다.

입력 테스트가 실패하면 입력을 거치지 않고 서버 RPC 를 직접 호출해 범위를 좁힌다. BP 에 노출되지 않은 `UFUNCTION` 도 호출된다.

```python
component.call_method('Server_FunctionName', (arg,))
```

| 입력 | RPC 직접 호출 | 의심할 곳 |
|------|---------------|-----------|
| 바인딩에 닿지 않음 | 성공 | 테스트 스크립트, 입력 매핑 |
| 닿았지만 변화 없음 | 성공 | 입력 방식(누르는 시간), 입력 핸들러 |
| — | 실패 | 서버 로직 |

### ② 의도된 동작일 수 있는 것

| 관찰 | 확인할 것 |
|------|-----------|
| 다른 클라이언트에서 값이 비었거나 기본값이다 | 복제 조건. `COND_OwnerOnly` 면 정상 |
| 클라이언트 반영이 늦다 | 예측 없이 서버를 거치는 기능이면 정상 |
| 클라이언트에서 GA 가 실행되지 않는다 | `NetExecutionPolicy`. `ServerOnly` 면 정상 |
| 요청이 무시된다 | 코드의 조기 반환. 같은 값 재요청이나 무효 인자를 거부하는 경우 |
| 초기화 중 데이터가 없다 | EWE 는 초기화 순서를 가정하지 않는다. 이후 채워지면 정상 |

### ③ 버그로 볼 근거

- 충분히 기다려도 서버와 클라이언트의 **복제 대상 값**이 다르다.
- 조작하지 않은 플레이어의 상태가 바뀐다.
- 반복할수록 GA · GE · 어트리뷰트가 쌓이거나, 해제 후 원래 값으로 돌아오지 않는다.
- 설계 문서나 코드 주석에 적힌 동작과 다르다.

버그로 보고하기 전에 재현되는지 확인한다. 문서와 코드가 서로 다르면 어느 쪽이 맞는지 사용자에게 묻는다.

### 보고

- **확인한 사실과 추정을 구분**하고, 검사하지 않은 범위를 함께 적는다.
- 테스트와 무관한 경고를 발견하면 원인으로 엮지 말고 따로 보고한다.
