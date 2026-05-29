## 2026-05-29 - Optimize homing projectile targeting
 **Learning:** Calling get_tree().get_nodes_in_group("Enemy") every frame inside _physics_process for homing projectiles causes massive bottlenecks due to continuous array allocations.
 **Action:** Use a timer interval to throttle the targeting logic and cache the target to avoid continuous tree queries.
