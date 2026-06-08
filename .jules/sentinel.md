## 2026-06-08 - Godot JSON Deserialization Type Mismatch
**Vulnerability:** Untyped JSON data implicitly cast to typed Dictionary.
**Learning:** Godot 4 JSON parser returns Variant. If it returns an Array or other non-dictionary type but is assigned to a `Dictionary` variable, it will crash.
**Prevention:** Always check `typeof(json.data) == TYPE_DICTIONARY` before assignment.
