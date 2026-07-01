## 2024-07-01 - Homing Projectile Target Caching
**Learning:** Querying get_nodes_in_group every frame per projectile causes significant array allocation overhead. In Godot object pooling, cached target variables must be reset when nodes are returned to the pool, and checked with is_instance_valid to avoid accessing freed nodes.
**Action:** Use a timer to throttle node queries and always explicitly clear state in activate().
