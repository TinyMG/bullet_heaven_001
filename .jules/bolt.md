## 2024-06-26 - Optimized Homing Projectiles
**Learning:** Querying nodes and computing distance_to (square root) every frame per object pool entity causes severe performance bottleneck.
**Action:** Use distance_squared_to for comparisons and cache target searches with a timer while correctly clearing references on pool activation.
