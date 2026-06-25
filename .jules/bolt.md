## 2024-06-25 - Caching Godot Group Queries
**Learning:** Querying get_tree().get_nodes_in_group() every frame in _physics_process per entity is a major performance bottleneck due to array allocation overhead. distance_to() also does square roots, which can be optimized.
**Action:** Use a timer to throttle node queries and cache the target reference. Clear the cached target inside activate() for object pooling. Use distance_squared_to() instead of distance_to().
