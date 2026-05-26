## 2024-05-24 - Optimize Homing Projectile Targeting
**Learning:** Querying `get_tree().get_nodes_in_group("Enemy")` every frame is a major bottleneck due to array allocation. Also, `distance_to` requires expensive square root operations compared to `distance_squared_to`.
**Action:** Cache the target using a timer interval (e.g., 0.2s) instead of re-evaluating every frame, and use `distance_squared_to()` for performance comparisons.
