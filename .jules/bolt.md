## 2024-07-02 - Array Allocation in Group Queries
**Learning:** In Godot, calling `get_tree().get_nodes_in_group("Enemy")` every frame allocates a new Array each time, causing GC spikes.
**Action:** Instead of calling it every frame, cache nearest enemy on a timer (e.g. 0.1s - 0.2s) to avoid huge performance overhead.
