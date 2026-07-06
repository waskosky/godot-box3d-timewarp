# References

The local `godot-box3d` workspace contains `temp/box3d_timewarp_extension`, an experimental source-based prototype with:

- `Box3DWorld3D`
- `Box3DBody3D`
- recording controls
- replay/frame-scrub controls
- a small Godot demo scene

That prototype is reference material only. This repository starts with the API and determinism contracts first so the eventual implementation does not accidentally commit to a parallel node model or a brittle body-index mapping.
