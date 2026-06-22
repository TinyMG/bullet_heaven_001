## 2024-06-22 - Optimize Entity Targeting Queries
**Learning:** Querying get_tree().get_nodes_in_group() every frame per projectile causes a major performance bottleneck due to array allocation overhead. Additionally, distance_to() is expensive due to square roots.
**Action:** Cache node queries using timer intervals (e.g., 0.2s) and use distance_squared_to() with squared thresholds instead.
