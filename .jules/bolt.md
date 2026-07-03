## 2026-07-03 - Cache Expensive Group Queries in Godot
**Learning:** Querying get_tree().get_nodes_in_group() every frame per projectile causes severe allocation overhead.
**Action:** Cache target references using timer intervals and use is_instance_valid(), ensuring to clear state during pool reactivation.
