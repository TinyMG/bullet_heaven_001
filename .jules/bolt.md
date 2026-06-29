## 2024-05-24 - Optimize Homing Projectile Targeting
**Learning:** Querying nodes in group every frame and computing distances with square roots is a major performance bottleneck for entities.
**Action:** Cache targets with a timer interval and use distance_squared_to() for comparison checks.
