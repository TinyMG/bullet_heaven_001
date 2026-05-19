## 2024-05-24 - Homing Projectiles Bottleneck
**Learning:** `get_nodes_in_group("Enemy")` inside `_physics_process` in `homing_projectile.gd` allocates arrays every frame per projectile, causing severe GC and iteration overhead. `distance_to` exacerbates this with `sqrt` calculations.
**Action:** Cache the acquired target using `_target != null and is_instance_valid(_target)` to skip per-frame grouping. Replace `distance_to` with `distance_squared_to` and compare against squared distance constants.
