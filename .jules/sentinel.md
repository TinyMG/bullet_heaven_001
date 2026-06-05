## 2026-06-05 - Insecure JSON Deserialization in Godot 4
**Vulnerability:** Parsing JSON directly into a typed Dictionary without type checking.
**Learning:** In Godot 4, `JSON.new().parse()` returns `OK` if the file is valid JSON, but the resulting `json.data` might be an Array or basic type instead of a Dictionary, causing a crash when assigning to `var data: Dictionary = json.data` if the file is tampered with.
**Prevention:** Always verify `typeof(json.data) == TYPE_DICTIONARY` before assignment.
