
## 2024-05-28 - Godot JSON Deserialization Type Validation
**Vulnerability:** Untyped JSON deserialization via `JSON.new().parse()` can crash the Godot application when a tampered user file (e.g., array instead of dictionary) is strictly cast to `Dictionary` upon assignment.
**Learning:** Local files in `user://` can be modified by the user or malicious actors. Reading them directly into strict types without type checking enables local denial of service and crashes.
**Prevention:** Always check `typeof(json.data) == TYPE_DICTIONARY` before using the deserialized output of `JSON.new().parse()` in Godot 4.
