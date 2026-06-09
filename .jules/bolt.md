## 2026-06-09 - Target Query Optimization
**Learning:** In Godot, querying nodes with get_tree().get_nodes_in_group() every frame is a major bottleneck due to array allocation. Additionally, distance_to is expensive.
**Action:** Use target caching with a search timer interval (e.g., 0.2s) and replace distance_to with distance_squared_to to avoid square root calculations in physics processing.
