## 2024-05-15 - Insecure JSON Deserialization
**Vulnerability:** The application parses JSON from `user://` files using `JSON.new().parse()` and assigns `json.data` directly to a dictionary without validating its type.
**Learning:** In Godot 4, parsed JSON could be any type (Array, int, float, etc.), not just a Dictionary. If the user tampers with the file, casting `json.data` to a `Dictionary` could crash or cause issues.
**Prevention:** Always verify `typeof(json.data) == TYPE_DICTIONARY` before using the parsed data.
