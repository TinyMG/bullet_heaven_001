## 2026-05-27 - Optimize nearest enemy target caching and distance squared
**Learning:** Querying get_tree().get_nodes_in_group("Enemy") every frame for every projectile causes significant performance issues due to array allocation and O(N*M) calculation complexity.
**Action:** Always cache targeting for a set duration (e.g. 0.2s) and use distance_squared_to instead of distance_to.
