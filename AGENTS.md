# Agent Operating Framework (MB-OS v1.0 — Godot 4)

## 1. Memory Bank Architecture & Budget
* **Hard Line Limit:** Every file in `memory-bank/` MUST remain **under 150 lines**. Split overflowing docs into sub-files inside `memory-bank/` and register them in Section 5.
* **Start-of-Task Read Loop:** Before writing code or editing scenes, ALWAYS read:
  1. `memory-bank/ACTIVECONTEXT.md`
  2. `memory-bank/TECHCONTEXT.md`
  3. Any active amendment referenced in `ACTIVECONTEXT.md`.
* **End-of-Task Write Loop:** Before finishing a task, ALWAYS:
  1. Check off the completed item in `memory-bank/TODO.md`.
  2. Log the commit hash/message and any new Godot learnings in `memory-bank/PROGRESS.md`.
  3. Overwrite `memory-bank/ACTIVECONTEXT.md` with what changed and the exact next `TODO.md` ID.

## 2. Design Revision & Amendment Protocol
* **Never Silently Overwrite Active Specs:** When gameplay mechanics pivot while existing code is on an older design:
  1. Create `memory-bank/amendments/ADR-NNN-<slug>.md` detailing **Keep / Remove / Refactor** targets.
  2. Add corresponding migration steps to `memory-bank/TODO.md`.
  3. Once all migration tasks are completed and committed, merge the changes into `memory-bank/GDD.md` and remove the `ADR` file from active rotation.

## 3. Atomic TODO-to-Git Commit Standard
* Execute **one `TODO.md` item per task cycle**. Verify the project runs without parser/runtime errors before marking it complete.
* Create a Git commit for every completed `TODO.md` item using this exact format:
  `feat(<todo-id>): <short summary> — <key files changed>`
  *(Example: `feat(1.2): add player movement & visual placeholder — Player.tscn, Player.gd`)*

## 4. Godot 4 Engineering Standards
* **Scene & Node First:** Build objects using reusable `.tscn` prefabs and Inspector `@export` vars. Never procedurally spawn static UI, colliders, or world geometry via `.new()` in `_ready()`.
* **Art-Swap Isolation:** Never attach scripts or `CollisionShape2D` nodes to `Polygon2D` or `Sprite2D`. Nest all placeholder shapes inside a `Visuals (Node2D)` child container.
* **MCP & Scene Safety:** Prefer `godot` MCP tools (`create_scene`, `add_node`, `save_scene`, `run_project`, `get_debug_output`) over raw `.tscn` text edits. Use strict Godot 4.3+ typed GDScript and Compatibility renderer shaders for HTML5 builds.

## 5. Memory Bank Registry
* `memory-bank/PROJECTBRIEF.md` — Core pitch, win/loss rules, and project constraints.
* `memory-bank/GDD.md` — Active Game Design Document (mechanics, controls, progression, prefabs).
* `memory-bank/TECHCONTEXT.md` — Godot 4 setup, signal contracts, folder structure, and prefab conventions.
* `memory-bank/ACTIVECONTEXT.md` — Current state handoff and immediate next `TODO` ID.
* `memory-bank/TODO.md` — Prioritized task checklist mapped 1:1 to Git commits.
* `memory-bank/PROGRESS.md` — Chronological log of completed commits, known bugs, and engine gotchas.
* `memory-bank/amendments/ADR-000-template.md` — Template for documenting mid-project gameplay pivots.
