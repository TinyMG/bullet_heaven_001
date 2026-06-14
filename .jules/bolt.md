## 2024-06-14 - Godot Node Groups in Physics Loop
**Learning:** Querying `get_tree().get_nodes_in_group()` every frame per entity is a major bottleneck due to array allocation.
**Action:** Cache node query results and use timer intervals (e.g., 0.2s) instead of per-frame polling. Use `distance_squared_to()` for comparisons.
