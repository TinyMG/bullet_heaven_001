## 2024-06-19 - Caching Group Queries and Avoiding Distance Square Roots
**Learning:** Calling get_tree().get_nodes_in_group() every frame creates severe array allocation overhead, and distance_to() uses expensive square roots. Both ruin performance when run per-entity per-frame.
**Action:** Cache group queries with a timer interval (e.g. 0.2s) and use distance_squared_to() to skip the square root calculations.
