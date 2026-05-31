## 2026-05-31 - Optimize Godot Distance Comparisons
**Learning:** Godot's length() and distance_to() perform expensive square root math which is a major bottleneck when looping over hundreds of entities every frame in _draw.
**Action:** Use length_squared() and distance_squared_to() combined with squared thresholds to maintain exact functionality while significantly reducing CPU load.
