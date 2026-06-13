## 2026-06-13 - Optimize homing_projectile performance
**Learning:** Calling get_tree().get_nodes_in_group() and distance_to() inside _physics_process runs every frame, causing massive array allocation overhead and expensive square root math.
**Action:** Use a timer interval (e.g. 0.2s) to cache target nodes and prefer distance_squared_to() for comparison logic to avoid square roots.
