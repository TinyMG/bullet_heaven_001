## 2024-05-20 - Insecure JSON Deserialization Crash
**Vulnerability:** Parsing user-provided JSON files (like save data) and directly assigning to typed Dictionaries without type checking causes runtime crashes in Godot 4 if the root object is an array or primitive.
**Learning:** Malformed or tampered local user files can break the game runtime via type coercion failures.
**Prevention:** Always check `typeof(json.data) == TYPE_DICTIONARY` before assignment.
