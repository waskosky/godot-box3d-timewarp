# API Sketch

This document defines the direction before runtime code lands. Names are provisional.

## Goals

- Keep recording/replay policy outside the core `PhysicsServer3D` backend.
- Support deterministic validation before gameplay-facing rewind APIs.
- Make identity mapping explicit enough to handle node creation, deletion, and scene reloads.
- Keep any eventual `godot-box3d` integration narrow and optional.

## Core Concepts

### Replay Source

Owns raw Box3D recording bytes and metadata.

Expected responsibilities:

- Start and stop recording.
- Store recording bytes.
- Save and load recordings.
- Validate a recording against Box3D state hashes.
- Expose frame count, keyframe policy, and divergence metadata.

### Replay Session

Owns an opened replay player.

Expected responsibilities:

- Open from recording bytes.
- Step one frame.
- Seek to a frame.
- Report current frame, frame count, and divergence state.
- Close and release native replay resources.

### Body Mapping

Maps Box3D body creation indices from replay data to Godot-visible identities.

Required inputs:

- Stable Godot RID or object instance id when using `godot-box3d`.
- Stable explicit node path or entity id when using a standalone prototype world.
- Body creation/destruction events while recording is active.

Open question: the first implementation may require callers to provide a stable entity id for each body instead of inferring identity from node paths.

### Event Mapping

Replay needs a deliberate answer for callbacks that are normally produced during live simulation.

Events to model:

- Body contact reports.
- `RigidBody3D` contact monitor transitions.
- `Area3D` body/area enter and exit.
- Direct-space query results made during replay.
- Body state-sync callbacks.
- Force integration callbacks.

Open question: replay may initially expose state-only scrubbing and deterministic validation, leaving event replay disabled until the ordering contract is proven.

## Integration Shapes

### Standalone Adapter

An explicit `Box3DReplayWorld3D` node can be useful for prototypes and demos. It should remain a companion tool, not a replacement for Godot's physics nodes.

### `godot-box3d` Adapter

If needed later, the main backend can expose a narrow optional bridge such as:

- Begin recording for a space.
- End recording and return bytes.
- Export body identity table for a space.
- Open replay against a frozen identity table.

This should not require the main backend to link against editor tooling or gameplay rewind policy.

## Determinism Policy

Initial deterministic mode should use:

- Fixed time step.
- Explicit sub-step count.
- `worker_count = 1`.
- Documented SIMD policy.
- Recording validation before frame seek is exposed as a gameplay feature.

Multi-worker and SIMD variation can be tested later as divergence scenarios.
