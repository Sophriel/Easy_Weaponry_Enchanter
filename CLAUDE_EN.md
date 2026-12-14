# CLAUDE_EN.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# EWE — Easy Weaponry Enchanter

Unreal Engine 5 C++ Plugin.
A GAS-based enchant system that assigns **Trigger → Condition → Function** combinations to weapons.
Not a "skill authoring tool" — it is an **event combinator**.

---

## 🛠️ Skill Usage Directive

**Always use the `/unreal-engine` skill when writing, modifying, or reviewing C++ code.**

This project is built on UE5 C++ + GAS. Follow this order for code tasks:

```
1. Load /unreal-engine skill (Pre-Flight Discovery, reference files)
2. Check EWE-specific rules in this CLAUDE.md
3. Read the detailed document for the task from the Document Map
4. Write comments by Documents/MDs/guides/code-comment-guide.md
```

Areas covered by the skill (not repeated in CLAUDE.md):
- UE5 C++ best practices (GC, reflection, performance)
- General GAS patterns (ASC init, AttributeSet creation, GE stacking, GA lifecycle, AbilityTask, networking)
- Enhanced Input binding
- Plugin development (Runtime/Editor module split, Build.cs)
- Epic standard naming conventions (U/A/F/E/I prefixes)

---

## 🌐 Language Setting

Response and document language follow the global config (`~/.claude/settings.json`).
This project does not override the language at the project level.

| Item | Language |
|------|----------|
| Chat responses | Global setting (Korean) |
| Documents (.md) | Korean |
| Code (all areas) | **English only — Korean strictly forbidden** (`@@@` marker comments exempt) |
| Commit messages | **English only — Korean strictly forbidden** |
| Log strings | **English only** |

> See "🔒 EWE Project Rules → No Korean in Code / Commit Messages" below for details.

---

## 📁 Project Structure

```
/Source/EWE/
│   ├── EWE.Build.cs                    ← Main game module dependencies
│   └── Character/
│       └── EWECharacter.h              ← ASC-owning character (core)
│
/Plugins/EasyWeaponryEnchanter/
│   └── Source/EasyWeaponryEnchanter/
│       ├── Ability/                    ← GA implementations (UEWEGA_*)
│       ├── AbilityTask/                ← AT implementations (UEWEAT_*)
│       ├── Attribute/                  ← AttributeSet · Max change policy GE component
│       └── Weapon/                     ← Weapon classes (UEWEWeapon*)
│
/Content/
│   ├── Weapons/                        ← Weapon assets
│   └── Effects/                        ← Effect assets
│
/Documents/MDs/                         ← All project markdown documents
    ├── core/                           ← System structure & design
    ├── functions/                      ← Function catalog
    ├── features/                       ← Auxiliary systems
    └── guides/                         ← Workflow processes
```

---

## 📚 Document Map

**Read the relevant document before reading or modifying code.**

| Task | Reference Document |
|------|--------------------|
| Module structure, GAS components, weapon instance · inventory Model · quick slot, weapon swap flow | `Documents/MDs/core/architecture.md` |
| DataAsset, GA/AT classes, GA lifecycle, execution flow | `Documents/MDs/core/enchant-system.md` |
| Trigger types, Condition evaluation, combination rules | `Documents/MDs/core/trigger-condition.md` |
| RPC, server authority, replication policies | `Documents/MDs/core/network.md` |
| Adding a new Function **(read first)** | `Documents/MDs/functions/overview.md` |
| Creation / Ejection / Rotation / Attach | `Documents/MDs/functions/basic.md` |
| TimeStop / Freeze / Teleport / Possess / Weather / StatusEffect | `Documents/MDs/functions/special.md` |
| Cooldown, Recording system, Scrolls, JSON Import/Export | `Documents/MDs/features/cooldown-recording.md` |
| HUD, Inventory, Enchanter UI | `Documents/MDs/features/ui.md` |
| Code comments **(required when writing or modifying C++)** | `Documents/MDs/guides/code-comment-guide.md` |
| PIE testing **(read before running PIE through Unreal MCP)** | `Documents/MDs/guides/pie-test-guide.md` |
| Committing **(read before any commit attempt)** | `Documents/MDs/guides/commit-guide.md` |

---

## 📄 Document Placement Rules

### Markdown file locations

**Only the four files below belong at the repository root. Every other markdown file goes under `Documents/MDs/` (exception: work plans go in `.claude/plans/`).**

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Project guide for Claude (Korean, primary) |
| `CLAUDE_EN.md` | English version of the same content |
| `AGENTS.md` | Guide for Codex |
| `README.md` | Repository overview |

Never create a new markdown file at the repository root or directly under `Documents/`.
The top level of `Documents/` is reserved for non-markdown deliverables (docx / pdf).

### MDs subfolders

| Folder | Contents |
|--------|----------|
| `core/` | System structure & design — architecture, enchant system, Trigger/Condition, network |
| `functions/` | Function catalog |
| `features/` | Auxiliary systems — cooldown/recording, UI |
| `guides/` | Workflow processes — commit guide, etc. |

- If nothing fits, **do not invent a new folder — ask the user first**
- When adding or moving a document, update the **Document Map** above along with `CLAUDE.md` / `AGENTS.md`

### Work plans — `.claude/plans/` only

Any markdown describing **work to be done** — code application plans, refactoring plans,
bug fix plans — goes in `.claude/plans/<YYMMDD>-<work-slug>/` without exception.

```
❌ Documents/plan.md
❌ Documents/MDs/quickslot-plan.md
❌ Documents/MDs/core/quickslot-viewmodel.md
❌ .claude/plans/quickslot-viewmodel.md                      ← never directly in the plans/ root
❌ .claude/plans/quickslot-viewmodel/quickslot-viewmodel.md  ← folder name missing the date prefix
✅ .claude/plans/261031-quickslot-viewmodel/quickslot-viewmodel.md
✅ .claude/plans/261031-quickslot-viewmodel/quickslot-viewmodel-v2.md
```

- **One folder per work item**: **a plan for new work gets a new subfolder.**
  Never put markdown directly in the `.claude/plans/` root
- **Folder name = `YYMMDD-work-slug`**: the folder's creation date (local time, 2-digit year) + the work slug (`261031-fix-inventory-load-race/`)
  - The work slug is the first plan's filename without `.md` and `-vN`. **Filenames do not get the date**
  - The date is fixed when the folder is created and does not change when revisions are added
- **Same folder**: revisions (`-v2`, `-v3`), verification appendices, and plans split off from the same work
  (`-docs`, `-todo`, etc.). A split-off plan does not get its own folder
- **New folder**: a follow-up plan that is **separate work**, even if it came out of an earlier plan.
  Link it by listing the earlier plan's path in its related-documents section
- Before creating a plan, check the existing folders in `.claude/plans/` for one belonging to the same work.
  Match by slug, ignoring the date prefix

- **Filename**: kebab-case English, naming the target of the work (`fix-inventory-load-race.md`)
- **Revisions**: keep prior versions with `-v2`, `-v3` suffixes instead of deleting them
- **`.claude/plans/` is gitignored — local only, never committed.**
  To preserve a plan's content, fold it into the relevant design document (`core/`, etc.) once done
- Plans are markdown, so write them in Korean. The "no Korean in code" rule does not apply

---

## 🔧 Development Environment

| Item | Detail |
|------|--------|
| Engine version | Unreal Engine 5.9 |
| Required plugins | `GameplayAbilities`, `EnhancedInput` |
| Build target | `Win64`, `Editor`, `Development` |

### Build Verification

After modifying a C++ file (.h or .cpp), run the build command below and
confirm it succeeds before moving on to the next task.

```
"`"C:\Program Files\Epic Games\UE_5.9\Engine\Build\BatchFiles\Build.bat`" EWEEditor Win64 Development `"c:\Users\nsa24\Desktop\Projects\Unreal Projects\EWE\EWE.uproject`" -WaitMutex"
```

On build failure:
1. Read the error output
2. Fix the problem in the affected file
3. Rebuild until it succeeds
4. Only proceed to the next task after a successful build

Do not modify many files at once — build once per logical unit of change.

### Document Relationship

- `CLAUDE.md`: Korean guide (primary)
- `CLAUDE_EN.md`: English guide (update together when syncing)

---

## ⚙️ Architecture Decisions (Do Not Change)

- **ASC and AttributeSet are owned by `AEWECharacter`.** Weapons only hold GA class lists. → `architecture.md`
- **GA NetExecutionPolicy is chosen per GA. EWE does not enforce one.** LocalPredicted is recommended for frequently used GAs and ServerInitiated for infrequent ones; the GA author decides. Exception: the equip GA (`UEWEGA_DefaultOnEquip`) is forced to ServerOnly. → `network.md`
- **Module split:** `EWERuntime` / `EWEEditor` (strict `WITH_EDITOR` separation)
  (current runtime module = `EasyWeaponryEnchanter`. No Editor module yet)
- **The HUD is MVVM.** Widgets never own data. → `architecture.md` "UI 계층"
- **Never assume initialization order.** Inventory Model replication arrival, pawn possession and widget
  attachment are independent axes. Each announces when ready; the receiver decides.

---

## 🔒 EWE Project Rules

> For general UE5/GAS code patterns, refer to the `/unreal-engine` skill references first.
> Below are **constraints specific to this project only**. These take priority over general GAS conventions when they conflict.

### UI Layer Rules — MVVM

```
Widgets never own data. They only bind.
ViewModels never reference Views. View -> ViewModel -> Model is the only direction.

Create the ViewModel once, in the widget-creation function (Create<X>Widget()).
  BAD  creating inside Bind*() -- it has many early returns, so you get 0 or 2
  GOOD NewObject + pull current source + bind in Create<X>Widget()

Injection passes only the VM object. Each widget binds its own UMVVMView by its own name (FName), or by class when no name can be given.

Bind*() must be safe to call repeatedly. Never overwrite what is already filled.

"No data yet" is an expected state, not an error.
  -> Log at Verbose, not Warning, and move on.

Blueprint property binding is disabled (DefaultEditor.ini: PropertyBindingRule=Prevent).
Always use ViewModel bindings.
```

### Attribute Modification — GE Only
```
Direct attribute setters are strictly forbidden in this project.
While allowed in general GAS, EWE enforces all modifications through GE.

// ❌ AttributeSet->SetHealth(100.f);
// ✅ ASC->ApplyGameplayEffectToSelf(DamageGE, ...);
```

> Exception: correcting the **base** value of a dependent attribute when its Max attribute changes is allowed via `ApplyModToAttribute`, only inside `UEWEAttributeBase::PostAttributeChange` and only on the authority. No GE side effects are triggered. The policy (Clamp/KeepRatio) is set by `UEWEMaxChangePolicyComponent` on an Instant GE.

### GE Stacking — Aggregate Only
```
This project uses Aggregate stacking exclusively.
Override / Additive forbidden. Duplicate GE applications must operate as fully independent instances.
```

### GA / AbilityTask Role Separation
```
UEWEGA_* (GA) → High-level flow orchestration only
UEWEAT_* (AT) → Actual execution steps

Direct Actor spawning in GA is forbidden.
Always go through a dedicated AbilityTask.
```

### GA Termination — PrecedingEnchantEnd Integration
```
Only EndAbility(bWasCancelled=false) is recognized as a PrecedingEnchantEnd condition trigger.
CancelAbility is NOT recognized as a proper end.
Mixing these two paths breaks the enchant chain.
```

### Function Extension — IEnchantFunction Required
```
New Functions must implement the IEnchantFunction interface.
Integration into the pipeline via ExecuteFunction() override.
→ Read functions/overview.md first.
```

### Attribute Reference Failure Handling
```
When referencing an Attribute not present in the AttributeSet:
  → Log UE_LOG(LogEWE, Warning, ...) and ignore. Never crash.
```

### No Korean in Code
```
Code files (.cpp / .h / .cs / .ini, etc.) must NEVER contain Korean characters.
All code areas — comments, log strings, identifiers, macros — must be written in English.

// ❌ 체력을 감소시킨다
// ✅ Reduces the character's health by the given amount

// ❌ UE_LOG(LogEWE, Warning, TEXT("어트리뷰트를 찾을 수 없음"));
// ✅ UE_LOG(LogEWE, Warning, TEXT("Attribute not found"));

Korean is allowed in explanations and documentation (.md). Forbidden only inside code.

Exception: `@@@` marker comments (see "`@@@` Marker Comments" below)
```

### `@@@` Marker Comments — Rule Exempt / Never Commit
```
Comments starting with `@@@` (any count: @@@, @@@@, @@@@@, ...) are personal
markers the user intentionally left for themselves to review and resolve.

  // @@@ Will be moved later
  // @@@@@ TODO: 무기에 의한 GE 제거

Properties:
  - Korean is permitted — the sole exception to "No Korean in Code"
  - Not required to follow sentence, tone, or formatting conventions
  - The user is the author

Claude's handling policy:
  1. Never edit, delete, translate, or rewrite them unprompted
  2. Never flag them for being Korean or suggest converting to English
  3. Remove a marker only after completing the work it points to
  4. Always check for leftovers before committing

Commit block:
  Never commit a file that still contains an `@@@` marker.
  If a marker appears in staged changes, stop the commit and report to the user.

  Check command (added lines only) — match it to the commit method:
    git diff --cached | grep -n "^+.*@@@"        # commit without pathspec
    git diff HEAD -- <paths> | grep -n "^+.*@@@" # pathspec commit

  A pathspec commit commits the working tree, not the index.
  If the check and the method disagree, the check passes and the
  marker is committed. See commit-guide.md sections 1-0 and 4-3.
```

### Code Comments — `code-comment-guide.md` Is Required Reading
```
Follow this whenever you write or modify C++ code:
  → Documents/MDs/guides/code-comment-guide.md

Comment only what the code cannot say (reasons, constraints, intentional oddities, pitfalls).
  // ❌ Clamp Health into the valid range.                      <- narrates the code
  // ✅ The upper bound is the Max's Current value, not its Base,
  //    so a MaxHealth equip buff raises the recovery cap immediately.

Exception: /** */ tooltips on editor- or BP-exposed declarations — encouraged.
Write an explanation once, at the declaration (the gate). Do not repeat it at definitions or call sites.
Leave `@@@` regions alone unless asked to add a TODO.
```

### `.ignore` — Do Not Modify Without Approval
```
Do not modify .ignore without the user's approval. If a change looks necessary,
propose it and stop.
To narrow a single search, use rg -g / --glob.
```

### Committing — `commit-guide.md` Is Required Reading
```
When asked to commit, read this before doing any work:
  → Documents/MDs/guides/commit-guide.md

Commit messages must be written in English. Korean is strictly forbidden.

// ❌ "체력 회복 GE 추가"
// ✅ "Add health recovery GE"

Key rules (see commit-guide.md for details):
  - author/committer = <model name of the session making the commit> <noreply@anthropic.com> (e.g. Claude Opus 5.5)
  - Co-Authored-By: Lee Jae Hyeong <nsa24604@naver.com>
  - One logical change = one commit. Never mix normalization with features
  - Never run git push — the user does it manually
  - In Cowork, clear stale .git/*.lock files by rename before committing
```

---

## 📐 Core Classes

```
UEWEWeaponData          Immutable definition (soft refs: WeaponIcon · WeaponMeshAsset · Hold / Hit / OnEquip GA arrays)
UEWEWeaponInstance      One weapon's state · self-loading
UEWEInventoryComponent  Model — Items (slot-type) · QuickSlots · selected index. Server gate
UEWEWeaponMeshComponent Hand visual
AEWECharacter           Character owning ASC / AttributeSet. Grants weapon GAs via EquipWeapon_ServerOnly, replicates EquippedWeaponInstance
UEWEAttributeBase       AttributeSet (Health / MaxHealth / Mana / MaxMana, clamping, Max change policy)
UEWEMaxChangePolicyComponent  GE component registering Max change policies (Clamp / KeepRatio), Instant GE only
UEWEAbilityBase         Base class for all weapon GAs
UEWEGA_DefaultOnEquip   GA applying GEs while equipped (ServerOnly enforced)

(Not implemented — target design)
UEnchantDataAsset       Defines one enchant (Trigger + Conditions + Functions + CooldownGE)
UEWEAT_Base             Base class for all ATs (IEnchantFunction implementor)
IEnchantFunction        Function extension interface
FEnchantContext         Execution context (caster, parent weapon reference)
```

### UI Layer

```
UEWELocalUIManageSubsystem      Creates/injects VMs, Model binding (PC relay), UI command relay (inventory toggle · target info)
UEWEStatusViewModel             Subscribes to the ASC -> HP / MP
UEWETargetInfoViewModel         Subscribes to the target's ASC
UEWEQuickSlotViewModel          Observes the inventory Model (BindModel)
UEWEInventoryViewModel          Observes the inventory Model (BindModel), owns selection state
UEWESlotItemViewModel           One slot (Instance / bSelected / SlotIndex). Shared by quick slot · inventory
UEWESlotContainerViewModelBase  Common parent of the quick slot · inventory VMs (slot item array · BindModel flow · content mirroring · GetSlotCount broadcast)
UEWEUserWidgetBase              Common widget parent (BindViewModel helper)
UEWEQuickSlot / UEWEStatus / UEWETargetInfo / UEWEInventory / UEWESlotItem   Views. They own no data
```

Full class map and file locations → `architecture.md`

---

## 🏷️ Naming Conventions

> Epic standard prefixes (U/A/F/E/I) — see `/unreal-engine` skill.
> Below are **EWE project-specific prefixes**.

| Category | Prefix | Example | Filename |
|----------|--------|---------|----------|
| GameplayAbility | `UEWEGA_` | `UEWEGA_Creation` | `EWEGA_Creation.h` |
| AbilityTask | `UEWEAT_` | `UEWEAT_SpawnActor` | `EWEAT_SpawnActor.h` |
| Weapon-related | `UEWEWeapon*` | `UEWEWeaponData` | `EWEWeaponData.h` |
| ViewModel | `UEWE*ViewModel` | `UEWEQuickSlotViewModel` | `EWEQuickSlotViewModel.h` |
| UI widget (View) | `UEWE*` | `UEWEQuickSlot` | `EWEQuickSlot.h` |
| General UObject | `UEWE` | `UEWEAttributeBase` | `EWEAttributeBase.h` |
| AActor-derived | `AEWE` | `AEWECharacter` | `EWECharacter.h` |
| Structs | `FEWE` / `FEnchant*` | `FEnchantContext` | - |
| Log category | `LogEWE` | - | - |

**Execution-location suffixes** — indicate where a regular function must run.

| Suffix | Meaning |
|--------|---------|
| `_ServerOnly` | Regular function that must only be called on the server (authority side) |
| `_LocalOnly` | Regular function that must only be called on the local client (`IsLocallyControlled` side) |

- Distinct from the RPC prefixes `Server_` / `Client_` / `Multicast_`. RPCs do not take a suffix. e.g. `Server_AssignToQuickSlot()` → internally calls `AssignToQuickSlot_ServerOnly()`
- Do not attach: engine / parent virtual function overrides (`PossessedBy`, `BeginPlay`, `GetLifetimeReplicatedProps`, etc.), `OnRep_` functions, functions that run on both server and client (e.g. `UEWEWeaponMeshComponent::SetInstance`, the Instance load procedure), functions of local-only classes (widgets · ViewModels · LocalPlayer subsystems)
- Do not collide with UHT reserved suffixes (`_Implementation`, `_Validate`)

**Filename rule**: Drop the `U` / `A` prefix from the class name. e.g. `UEWEGA_Creation` → `EWEGA_Creation.h`

---

## ⚠️ Open Items

```
[ ] Editor tool direction undecided
    → Details panel customization vs standalone Graph/Tree editor window
    → Focus on runtime features until decided

[ ] Object natural destruction edge cases
    → Without DestroyConditions, no destruction other than Lifetime (current policy)
    → Update functions/basic.md if new edge cases arise

[ ] Inventory grid slot widgets not implemented
    → UEWEInventory receives the UEWEInventoryViewModel and subscribes to GetSlotCount, but slot widget (UEWESlotItem) creation for the inventory grid is not implemented

[ ] Per-GA NetExecutionPolicy migration
    → All GAs are currently developed with the engine default LocalPredicted
    → Switch GAs that need ServerOnly one at a time
    → Policy criteria: network.md "GA Execution Policy"
```
