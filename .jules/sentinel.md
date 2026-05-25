## 2024-05-24 - Insecure Deserialization in JSON Parsing
**Vulnerability:** User-modifiable JSON files (`user://save_data.json`, `user://settings.json`) were parsed and directly assigned to `Dictionary` variables without type checking, allowing runtime crashes.
**Learning:** In Godot 4, `JSON.new().parse()` can return any valid JSON type in `json.data`. Implicitly trusting its type is unsafe.
**Prevention:** Always validate the type of `json.data` (e.g., `typeof(json.data) == TYPE_DICTIONARY`) before assignment.
