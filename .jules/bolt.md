## 2024-06-06 - Use distance_squared_to for performance optimizations in Godot
**Learning:** `distance_to` calculates the square root of the distance, which is an expensive mathematical operation when done constantly (e.g. inside a `_physics_process` loop or over a large number of nodes like enemies).
**Action:** Replace `distance_to` with `distance_squared_to` for comparing distances to thresholds in performance-critical areas, and make sure to square the corresponding distance threshold variable.
