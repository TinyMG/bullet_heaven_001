## 2024-05-20 - [Optimizing Target Queries in Hot Loops]
 **Learning:** Querying nodes with `get_tree().get_nodes_in_group()` inside `_physics_process` causes massive array allocation overhead per frame. Using `distance_to` adds expensive square root computations in hot loops.
 **Action:** Introduce cached targeting with a fixed interval (e.g., 0.2s) instead of querying every frame. Use `distance_squared_to` paired with squared constants to avoid square root calculations completely.
