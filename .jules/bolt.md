## 2024-07-07 - Caching Node Queries
**Learning:** Calling get_nodes_in_group every frame per entity causes array allocation overhead.
**Action:** Cache the target node with a timer and use is_instance_valid() instead.
