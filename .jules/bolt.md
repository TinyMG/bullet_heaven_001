## 2026-05-18 - Target Caching and Distance Squared in Godot
**Learning:** Calling `get_tree().get_nodes_in_group()` every frame in Godot's `_physics_process` is a major bottleneck due to array allocation. Also, `distance_to()` uses an expensive square root calculation.
**Action:** Use a timer interval (e.g. 0.2s) to cache target and use `distance_squared_to()` with squared thresholds for comparisons.
