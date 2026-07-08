## 2024-07-08 - Caching Target and Node Lookups in Process
**Learning:** In Godot, calling `get_tree().get_nodes_in_group()` every frame in `_physics_process` per entity causes a major performance bottleneck due to array allocation overhead. Object pooling requires clearing cached state on `activate()`.
**Action:** Cache node queries with a timer interval (e.g. 0.2s) and clear cached states like `_target` in the pool reset function. Use `is_instance_valid(node)` before accessing cached targets to prevent crashes.
