## 2024-05-23 - Optimize homing projectile targeting
**Learning:** Querying groups every frame in `_physics_process` causes massive array allocations. Uncached `distance_to()` calls also add overhead due to square root operations.
**Action:** Use a timer and cache to fetch group nodes periodically, and use `distance_squared_to` for distance comparisons.
