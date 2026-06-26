## 2024-06-26 - Missing Type Validation on JSON Deserialization
**Vulnerability:** Unsafe deserialization of user-provided save files directly into strongly-typed Dictionary variables without type checking can crash the game if the file is tampered with (e.g., modified to contain an array or primitive).
**Learning:** In Godot 4, `JSON.new().parse()` can return any valid JSON type in `json.data`. Strict GDScript assignments (`var data: Dictionary = json.data`) will throw a runtime error if types mismatch.
**Prevention:** Always validate `typeof(json.data) == TYPE_DICTIONARY` before using the parsed output.
