## 2024-05-30 - Insecure JSON Deserialization in Godot 4
**Vulnerability:** Loading `json.data` into a `Dictionary` typed variable without validating its type can cause a runtime crash if the parsed file contains an array or primitive value.
**Learning:** Godot 4's `JSON.new().parse()` can return any variant type in `json.data`. Strongly typing it to `Dictionary` without type checking is unsafe.
**Prevention:** Always check `typeof(json.data) == TYPE_DICTIONARY` before assigning to a Dictionary variable when reading user files.
