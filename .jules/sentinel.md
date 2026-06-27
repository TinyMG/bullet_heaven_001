## 2024-05-24 - Insecure JSON Deserialization in Godot
**Vulnerability:** Parsing JSON files (e.g., save_data.json) without verifying the root data type.
**Learning:** Godot json.parse() can return OK for valid JSON arrays or primitives, which causes a runtime crash when directly cast to a Dictionary.
**Prevention:** Always verify typeof(json.data) == TYPE_DICTIONARY before assigning to a Dictionary variable.
