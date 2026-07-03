## 2026-07-03 - Insecure JSON Deserialization
**Vulnerability:** Loading local files (`user://`) using `JSON.new().parse()` without type checking `json.data` before casting to Dictionary.
**Learning:** Godot 4 JSON parser returns a Variant in `json.data` which could be an Array or basic type, causing a runtime crash if directly typed as a Dictionary.
**Prevention:** Always verify parsed data with `typeof(json.data) == TYPE_DICTIONARY` before casting or accessing dictionary keys.
