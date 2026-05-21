## 2024-05-24 - Cache Homing Targets to avoid constant Array Allocation
**Learning:** Calling `get_tree().get_nodes_in_group()` every frame in a `_physics_process` loop for numerous active projectiles allocates memory heavily and degrades performance.
**Action:** Always cache the initial target using an instance variable, and only run the group query if the target becomes invalid (e.g. `is_instance_valid(target)`).
