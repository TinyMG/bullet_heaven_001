## 2026-06-27 - Optimize Godot Entity Distance Calculations
**Learning:** In Godot, calculating distance_to per frame on many enemies or during tight loops (like projectile physics) requires expensive square root operations. Furthermore, checking get_nodes_in_group() every frame creates heavy array allocation overhead.
**Action:** Replaced distance_to with distance_squared_to and adjusted comparison distances appropriately. Added a timer to cache get_tree().get_nodes_in_group() target queries to reduce per-frame computations.
