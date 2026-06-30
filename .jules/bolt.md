## 2025-06-30 - Cache scene tree group queries
**Learning:** In Godot, querying get_tree().get_nodes_in_group() every frame inside _physics_process or _process allocates a new array each time, creating unnecessary garbage/overhead.
**Action:** Use a timer variable to poll the group query (e.g., every 0.2s or 0.5s) instead of running it every frame.
