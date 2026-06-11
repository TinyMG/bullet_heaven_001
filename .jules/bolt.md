## 2026-06-11 - Optimize distance calculations
**Learning:** In Godot, distance_squared_to is significantly faster than distance_to in hot loops because it avoids calculating a square root.
**Action:** Use distance_squared_to for comparing distances against thresholds, remembering to square the threshold.
