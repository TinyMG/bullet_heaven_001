## 2024-05-24 - Target Caching and Distance Squared Optimization
**Learning:** Querying `get_tree().get_nodes_in_group()` every frame in multiple projectile instances (O(N*M)) creates severe garbage collection spikes due to array allocations. Combining this with `distance_to` adds massive `sqrt` overhead.
**Action:** Use cached targeting with timers (e.g. `0.2s` intervals) for projectiles and swap `distance_to()` for `distance_squared_to()` with pre-squared thresholds to eliminate GC pressure and math overhead.
