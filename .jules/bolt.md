## 2026-06-05 - Optimize distance_to to distance_squared_to
**Learning:** Godot's `distance_to` function calculates the square root to find the exact distance, which is mathematically expensive, especially when iterating over many objects (like enemies) each frame.
**Action:** Use `distance_squared_to` and square the comparison threshold when checking if a node is within a radius. This bypasses the square root calculation and achieves the same boolean result much faster.
