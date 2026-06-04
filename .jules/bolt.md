## 2026-06-04 - Godot O(N*M) Targeting Bottleneck
**Learning:** Querying get_tree().get_nodes_in_group("Enemy") every frame for multiple projectiles causes massive array allocation overhead.
**Action:** Cache the target node and only re-query when target is null or not is_instance_valid(). Also use distance_squared_to().
