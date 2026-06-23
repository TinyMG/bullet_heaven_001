## 2026-06-23 - Cached Queries and distance_squared_to
**Learning:** Querying nodes per frame using get_nodes_in_group and using distance_to are significant bottlenecks.
**Action:** Cache the target node with a timer, reset state on pooled objects, and always use distance_squared_to for distance checks.
