# godot-box3d-timewarp

Companion repository for Godot/Box3D recording, replay, frame seek, and time-scrub tooling.

This repo is intentionally separate from [`godot-box3d`](https://github.com/waskosky/godot-box3d). The core project should stay focused on being a drop-in `PhysicsServer3D` backend for Godot's regular physics nodes. Time/replay work needs different API decisions around deterministic state ownership, body identity, replay lifecycle, and debug/editor workflows, so it should evolve here until its contracts are clear.

## Status

Design scaffold. No runtime extension is committed yet.

The local `temp/box3d_timewarp_extension` prototype is useful reference material, but it has not been copied into this repository wholesale. Its explicit `Box3DWorld3D` / `Box3DBody3D` node layer is a good experiment, not yet the API contract.

## Initial Scope

- Box3D recording lifecycle controls.
- Replay validation and divergence reporting.
- Frame seek and frame-step controls.
- Keyframe and memory-budget policy.
- Mapping strategy between Box3D replay bodies and Godot RIDs/object IDs.
- Event replay design for contacts, areas, queries, and state-sync callbacks.
- Optional editor/debug visualization once the runtime contract is stable.

## Out Of Scope

- Replacing `godot-box3d` as the main `PhysicsServer3D` backend.
- Adding a parallel Godot physics node model to the main backend before the mapping and replay contracts are stable.
- Making `godot-box3d` depend on this repo.

## Repository Plan

1. Lock down the API sketch and deterministic replay contracts.
2. Add small native tests around Box3D recording, validation, seek, and divergence behavior.
3. Prototype a companion GDExtension using explicit adapter boundaries.
4. Decide whether `godot-box3d` needs narrow optional hooks for active-space recording.

See [docs/API_SKETCH.md](docs/API_SKETCH.md) and [docs/ROADMAP.md](docs/ROADMAP.md).
