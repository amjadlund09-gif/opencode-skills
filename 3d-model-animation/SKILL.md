---
name: 3d-model-animation
description: Procedurally generate game-ready low-poly 3D models (.glb, .gltf, .obj), skeletal/keyframe animations, interactive Three.js 3D scenes, and Blender Python (bpy) scripts. Use when the user asks to create 3D models, characters, props, environments, or 3D animations.
---

# 3D Model & Animation Generator

Generate stylized / low-poly 3D models, rigged props, and animations that work directly in Three.js, Godot, and Blender.

## Capabilities
1. **Binary `.glb` / `.gltf` Export:** Build procedural meshes (characters, weapons, vehicles, buildings, trees, islands) with proper node hierarchy and keyframe animations (`AnimationClip` / glTF 2.0 `animations`), exported as `.glb` for Godot/Blender/web.
2. **Interactive 3D Preview & Animation:** Render real-time 3D models and animated scenes using Three.js (OrbitControls, directional + hemisphere lighting, flat-shaded low-poly materials, shadow maps).
3. **Blender `bpy` Scripts:** Write self-contained Python scripts for Blender's Scripting tab when the user wants to generate or animate scenes inside Blender.

## Low-Poly Modeling Guidelines
- **Coordinate System:** Y-up, right-handed, meters (1 unit = 1 meter). Place character/prop base at `y = 0`.
- **Style:** Use `flatShading: true` (or unshared/split vertices) with vibrant, harmonious color palettes and subtle roughness (`0.7–0.9`) for crisp faceted triangles.
- **Hierarchy & Pivots:** Always group limbs/moving parts under parent pivot nodes at the joint (shoulder, hip, wheel axle, door hinge) so animations rotate cleanly without detachment.
- **Animation:** Prefer keyframe rotation/position tracks (`VectorKeyframeTrack`, `QuaternionKeyframeTrack`) for idle breathing, walk/run cycles, weapon swings, and camera pans.

## Output Checklist
- Save `.glb` / `.obj` assets in the project's `assets/` folder (or workspace).
- Keep polygon counts mobile-friendly (typically 200–5,000 triangles per prop/character).
- When generating a `.glb` for Godot, verify node names are clean ASCII (e.g., `Hero`, `ArmL`, `Sword`, `Root`).
