## 2026-06-03 - Optimize Node Group Queries and Distance Calculations
**Learning:** In Godot, frequent calls to get_tree().get_nodes_in_group() allocate new arrays, which becomes a severe bottleneck when performed every frame by multiple instances like projectiles. Also, using distance_squared_to instead of distance_to avoids expensive square root calculations.
**Action:** Use a timer interval (e.g., 0.2s) to cache targets and minimize group query frequency, and always use distance_squared_to for comparing distances in hot loops.
