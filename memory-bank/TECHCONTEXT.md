# Technical Context & Architecture

## Engine & Runtime Configuration
* **Engine:** Godot 4.3+ (GDScript)
* **Renderer:** [Compatibility (best for HTML5/WebGL) / Forward+]
* **Autoloads:**
  * `GameManager` (`res://scripts/autoload/GameManager.gd`) — [List global state vars]

## Signal & Data Contracts
*(Document exact signal signatures here so scripts stay synchronized)*
* `GameManager.stats_updated()`
* `GameManager.game_over(won: bool)`

## Directory Structure
```text
res://
├── AGENTS.md
├── memory-bank/
├── scenes/
│   ├── main/
│   ├── prefabs/
│   └── ui/
├── scripts/
│   ├── autoload/
│   └── [domain subfolders]/
└── assets/
    ├── placeholders/
    └── final_art/
```

## Prefab Art-Swap Convention
* Never attach scripts or `CollisionShape2D` nodes directly to `Polygon2D` or `Sprite2D`.
* Nest all Day 1 placeholder visuals inside a dedicated `Visuals (Node2D)` child container.
