## 2024-07-06 - Optimize nearest enemy targeting
**Learning:** Calling `get_tree().get_nodes_in_group("Enemy")` every frame inside `_physics_process` in GDScript causes major performance bottlenecks due to array allocation overhead per entity (like homing projectiles and player sprite flipping).
**Action:** Always cache the target reference and query nodes periodically via a simple timer variable (e.g., updating every 0.2s) instead of querying every frame.
