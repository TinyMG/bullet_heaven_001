## 2024-06-07 - Optimize Homing Projectile Targeting

**Learning:** Homing projectiles querying `get_tree().get_nodes_in_group("Enemy")` every single frame in `_physics_process` is a major performance bottleneck due to array allocation, and using `distance_to` performs expensive square root calculations repeatedly.
**Action:** Use a target caching mechanism with a short timer (e.g., 0.2s) instead of querying every frame, and replace `distance_to` with `distance_squared_to` when comparing against constants or variables by squaring them first.
