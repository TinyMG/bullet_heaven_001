## 2024-05-18 - Insecure JSON Deserialization Type Casting
**Vulnerability:** User-controlled JSON files were parsed and directly cast to `Dictionary` without type validation. If a user provided a JSON array or other type, it would cause a runtime crash.
**Learning:** Godot 4 `JSON.parse()` requires explicit type checking of the `json.data` property before variable assignment because user files can be tampered with or malformed.
**Prevention:** Always validate parsed JSON data types (e.g., `typeof(json.data) == TYPE_DICTIONARY`) before trusting and processing it.
