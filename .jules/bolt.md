## 2024-06-16 - Replace distance_to with distance_squared_to
**Learning:** Using `distance_to` implies an expensive square root operation. In tight `_process` or `_physics_process` loops running per entity, this can significantly drop performance, particularly for homing calculations.
**Action:** Use `distance_squared_to` and compare against squared distance constants or pre-computed thresholds dynamically (e.g. `var radius_sq = radius * radius`) to keep performance high.
