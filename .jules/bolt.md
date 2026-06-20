## 2024-06-20 - Target Queries and Distance Checks
**Learning:** Querying nodes via get_tree().get_nodes_in_group() inside _physics_process every frame causes high allocation overhead. Using distance_to() performs costly square roots per enemy.
**Action:** Cache the nearest enemy and use timer intervals (0.2s) instead of checking every frame. Replace distance_to() with distance_squared_to() and pre-compute squared thresholds (e.g. 400.0 -> 160000.0).
