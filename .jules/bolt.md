## 2024-05-24 - Expensive Frame Calculations
**Learning:** Found that `homing_projectile.gd` calculates the nearest target on every frame (`_physics_process`) by iterating all enemies and using `distance_to()`, which has high overhead.
**Action:** Use cached target tracking with a `_target_search_timer` (e.g. 0.2s) instead of running `.get_nodes_in_group("Enemy")` every frame. Use `distance_squared_to()` instead of `distance_to()` to save square-root calculations.
