## 2024-06-18 - Optimized Homing Projectile Target Acquisition
**Learning:** Querying `get_nodes_in_group` and computing `distance_to` every frame inside `_physics_process` causes immense CPU overhead when there are many instances.
**Action:** Cache the target node, refresh it periodically (e.g., every 0.2s), check validity via `is_instance_valid`, and use `distance_squared_to` for spatial comparisons.
