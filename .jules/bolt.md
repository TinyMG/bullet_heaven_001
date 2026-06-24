## 2026-06-24 - Optimize Node Finding and Distance Calculations in Godot
**Learning:** Querying the scene tree (e.g., `get_tree().get_nodes_in_group() `) and calculating square root (e.g., `distance_to()`) every frame can be significant performance bottlenecks, especially for entities spawned frequently like projectiles.
**Action:** Cache the queried nodes/target and update it on a timer (e.g., 0.2 seconds). Use `distance_squared_to()` compared against a squared distance threshold to avoid expensive square root calculations.
