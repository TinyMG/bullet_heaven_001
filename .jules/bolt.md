## 2024-05-18 - Optimized Homing Projectile Targeting
**Learning:** Querying the scene tree with get_nodes_in_group every physics frame per entity scales poorly and creates performance bottlenecks.
**Action:** Use a caching timer (e.g., 0.2s) instead of per-frame querying, and clear the cached target explicitly when re-activating pooled objects.
