## 2024-05-24 - Godot Object Target Caching & Per-Frame Allocations
**Learning:** In Godot, querying `get_tree().get_nodes_in_group()` every frame allocates a new array, causing severe GC pressure and frame drops. When caching node references, `not is_instance_valid(_target)` evaluates to true if the target is `null`. If left unchecked, this causes constant re-queries when no targets exist.
**Action:** Use a caching timer (e.g., 0.2s) for targeting logic. To correctly re-query only when a valid target dies, use `_target != null and not is_instance_valid(_target)`.
