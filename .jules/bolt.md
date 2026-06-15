## 2024-06-15 - Target Query Caching & Distance Squared
**Learning:** Querying get_tree().get_nodes_in_group() every frame in _physics_process for homing projectiles is a massive bottleneck. Square root calculations in distance_to also add overhead.
**Action:** Cache the target node with a timer interval (0.2s) and check validity using `_target != null and not is_instance_valid(_target)`. Optimize spatial thresholds with distance_squared_to.
