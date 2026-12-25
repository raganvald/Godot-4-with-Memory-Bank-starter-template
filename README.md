# Godot 4 + Cline Memory Bank Template (MB-OS)

A lightweight, token-optimized **Memory Bank Operating System** for building **Godot 4** games with AI coding agents (**Cline**, **Cursor**, **Roo Code**, etc.) and **Godot MCP**.

## Why Use This?
* **Zero Context Drift:** Every file in `memory-bank/` stays strictly **under 150 lines** with single-responsibility roles.
* **Atomic `TODO` → `Git Commit` Loop:** Every checklist item in `TODO.md` maps 1:1 to a tested, verified Git commit.
* **Safe Design Pivots (`ADR` Amendments):** Change core mechanics mid-project without confusing the AI by documenting **Keep / Remove / Refactor** deltas before overwriting `GDD.md`.
* **Godot Scene-First Guardrails:** Prevents agents from procedurally spawning static UI/nodes via `.new()` and isolates placeholder art inside `Visuals` containers for effortless sprite swaps.

## Quickstart
1. Click **Use this template** on GitHub (or copy `AGENTS.md`, `.gitignore`, and `memory-bank/` into your Godot 4 project root).
2. Fill in `memory-bank/PROJECTBRIEF.md`, `GDD.md`, `TECHCONTEXT.md`, and `TODO.md` with your game's design.
3. *(Optional)* Connect a Godot MCP server (such as `@coding-solo/godot-mcp` or `Godot MCP Toolkit`) in Cline.
4. Kick off every coding session with this single prompt:
   > *"Follow `AGENTS.md`: execute the next unchecked item in `memory-bank/TODO.md`, verify with Godot MCP, commit to Git, and update the Memory Bank."*
