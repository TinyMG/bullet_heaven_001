## 2024-06-21 - Caching Target Queries & Optimizing Distance Checks
**Learning:** Querying `get_nodes_in_group` every frame and calculating distance via square root is a huge performance bottleneck for 100s of entities.
**Action:** Use `distance_squared_to` and cache target queries with a timer interval (0.2s).
