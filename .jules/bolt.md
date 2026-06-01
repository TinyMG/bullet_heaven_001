## 2026-06-01 - Cached node groups and used squared distances
**Learning:** In Godot, calling get_tree().get_nodes_in_group() every frame causes severe memory allocation overhead, and distance_to computes an expensive square root.
**Action:** Use distance_squared_to against threshold limits squared, and cache target queries with a small timer (e.g. 0.2s) instead of checking every frame.
