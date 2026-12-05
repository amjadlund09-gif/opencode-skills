# OpenCode Skills

A personal collection of [OpenCode](https://opencode.ai) / AntiGem skills. Each folder
contains a `SKILL.md` with YAML frontmatter (`name`, `description`) and the instructions
the agent loads automatically when a matching task comes up.

## Included skills

| Skill | What it does |
|---|---|
| `3d-model-animation` | Procedurally generate game-ready low-poly 3D models (`.glb`, `.gltf`, `.obj`), skeletal/keyframe animations, Three.js scenes and Blender Python scripts. |
| `android-project-scaffolder` | Scaffold Android/Flutter/Kotlin projects from the IDE templates: Native C++, Compose, Library AAR/JVM, Empty/Basic Activity, Flutter Activity and more. |
| `dex2rs` | Convert selected Android APK/DEX methods into Rust/JNI native code with the dex2rs CLI. |
| `godot-3d-game` | Build complete Godot 4.x 2D/3D games, animated cutscenes and mobile-ready projects. |
| `il2cppdumper` | Extract classes, methods, fields and metadata from Unity IL2CPP binaries. |

## Install in OpenCode / AntiGem

1. Open **Skills**.
2. Under **Add skills from GitHub**, enter `amjadlund09-gif/opencode-skills` and tap **Find**.
3. Pick the skills you want and add them.

Or install manually:

```sh
git clone https://github.com/amjadlund09-gif/opencode-skills.git
cp -r opencode-skills/* ~/.config/opencode/skills/
```

## Notes

- Skills are plain Markdown and need no build step.
- To update a skill later, edit its `SKILL.md` and push.
