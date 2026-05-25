## 2024-05-15 - Target finding optimization
 **Learning:** Calling `get_nodes_in_group` and calculating distance for every enemy every frame is extremely expensive. `distance_to` has a hidden square root cost.
 **Action:** For homing projectiles, cache the target and only re-query `get_nodes_in_group` periodically (e.g. 0.2s). Use `distance_squared_to` instead of `distance_to` and compare against squared distances to avoid the square root math entirely.
