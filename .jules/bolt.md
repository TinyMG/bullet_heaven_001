## 2024-07-04 - Homing Projectile Target Caching Overhead
**Learning:** In Godot, querying get_tree().get_nodes_in_group() and calculating distance_to() every frame for many entities causes massive array allocation and CPU overhead.
**Action:** Cache the nearest target reference and update via a timer interval. Use distance_squared_to() to avoid square roots.
