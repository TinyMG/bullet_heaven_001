## 2026-05-21 - Insecure JSON Deserialization Type Casting
**Vulnerability:** Parsing user-provided JSON files without validating the data type before assigning to typed Dictionary variables.
**Learning:** In Godot 4, `JSON.new().parse()` can return arrays, strings, or nulls. Tampered user files (e.g., `[]` instead of `{}`) cause fatal runtime type casting errors when assigned to `Dictionary` variables.
**Prevention:** Always validate `typeof(json.data) == TYPE_DICTIONARY` before treating parsed user files as dictionaries.
