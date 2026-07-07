## 2026-07-07 - Insecure JSON Deserialization Crash
**Vulnerability:** Parsing local user JSON files via `JSON.new().parse()` and immediately casting the resulting `json.data` to a specific type without checking its actual type. This can lead to runtime crashes if a user tampers with the file and changes the root JSON type.
**Learning:** The Godot JSON parser does not enforce the root object type. Tampered files can cause type casting errors that crash the application.
**Prevention:** Always verify the type of `json.data` using `typeof(json.data) == TYPE_DICTIONARY` before variable assignment.
