## 2024-06-28 - Target caching and distance_squared_to in Godot
**Learning:** Calling get_tree().get_nodes_in_group() every frame per projectile causes major array allocation overhead, and distance_to performs expensive square root calculations. Cached references in pooled nodes persist if not cleared upon activation.
**Action:** Use a timer to cache group queries, check validity with _target != null and not is_instance_valid(_target), clear cached vars in activate(), and use distance_squared_to with squared thresholds.
