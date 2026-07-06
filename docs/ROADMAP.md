# Roadmap

## P0 - Design Contract

- Define recording byte ownership and lifetime.
- Define replay session lifetime and error handling.
- Define body identity mapping for static and dynamic scenes.
- Define whether the first release supports event replay or state-only replay.
- Add notes for deterministic worker and SIMD policy.

## P1 - Native Validation Harness

- Add a minimal CMake project that fetches Box3D.
- Add tests for recording start/stop, validation, frame stepping, frame seeking, and divergence detection.
- Keep tests independent of Godot until the Box3D contracts are understood.

## P2 - Companion GDExtension Prototype

- Add a small Godot 4 GDExtension with explicit replay source/session classes.
- Add a demo scene only after the native validation harness is stable.
- Keep the prototype adapter-based so it can target either standalone nodes or `godot-box3d` spaces later.

## P3 - `godot-box3d` Bridge Decision

- Decide whether `godot-box3d` needs optional recording hooks.
- If yes, propose a narrow bridge PR to `godot-box3d`.
- Keep editor visualization and gameplay rewind policy in this repo.

## P4 - Debug Tools

- Add replay timeline controls.
- Add divergence frame inspection.
- Add contact, island, sleeping-state, and broadphase visualizations.
