---
name: godot-3d-game
description: Create complete Godot 4.x 2D/3D games, animated movie cutscenes, GDScript 2.0 logic, .tscn scenes, and mobile-ready projects. Use when the user wants to build a Godot game, 3D world, character controller, or animated cutscene.
---

# Godot 4.x 3D Game & Cutscene Builder

Build valid, ready-to-open **Godot 4.x** projects (`project.godot`, `.tscn`, `.gd`, `.glb` assets) compatible with Godot Editor on Android and desktop.

## Project Structure
```text
my_game/
├── project.godot          # config_version=5, mobile renderer, input actions
├── icon.svg
├── scenes/
│   ├── main.tscn          # [gd_scene format=3] root world / cutscene
│   └── player.tscn
├── scripts/
│   ├── player.gd          # GDScript 2.0 (extends CharacterBody3D)
│   └── cutscene.gd
└── assets/
    └── *.glb              # Low-poly 3D models
```

## Godot 4 Format Rules
- **`project.godot`:** Use `config_version=5`, `config/features=PackedStringArray("4.3", "Mobile")` (or `"4.2"`), and `renderer/rendering_method="mobile"` for smooth Android performance.
- **`.tscn` files:** Use `[gd_scene load_steps=N format=3]`. Keep `ext_resource` and `sub_resource` IDs consistent and valid.
- **GDScript 2.0:**
  - Use typed syntax (`var speed: float = 6.0`, `func _physics_process(delta: float) -> void:`).
  - Use `@export` and `@onready` (not Godot 3's `export`/`onready`).
  - Use `ProjectSettings.get_setting("physics/3d/default_gravity")` for 3D gravity.
- **3D Scene Essentials:**
  - Include `DirectionalLight3D` (with shadows enabled) + `WorldEnvironment` with `ProceduralSkyMaterial` so scenes never render pitch black.
  - Include `CollisionShape3D` on `StaticBody3D` / `CharacterBody3D` / `CSGBox3D` floors.
- **Cutscenes & Movie Scenes:**
  - Use `AnimationPlayer` with keyframe tracks for `Camera3D` transforms, character/prop motion, and light/environment transitions.
  - Use `Path3D` + `PathFollow3D` for smooth cinematic camera flythroughs.
- **Mobile Controls:**
  - Include on-screen touch buttons (`CanvasLayer` + `TouchScreenButton` or virtual joystick) alongside keyboard/gamepad inputs so the user can play immediately on Android.
