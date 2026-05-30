## 2024-05-24 - Homing Projectiles Query Array Bottleneck
**Learning:** In Godot, calling `get_tree().get_nodes_in_group()` in `_physics_process()` for every active homing projectile allocates a new array each frame, causing a massive bottleneck. `distance_to()` also performs expensive sqrt operations.
**Action:** Cache targets and search on an interval (e.g. 0.2s). Use `distance_squared_to()` and square distance thresholds to skip sqrt operations.
