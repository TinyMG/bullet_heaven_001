## 2026-06-09 - Insecure JSON Deserialization
**Vulnerability:** Parsing JSON files (settings, save data) without checking the root data type, which can crash the application if tampered data is an array or literal.
**Learning:** In Godot 4, JSON.new().parse() can return valid types that are not dictionaries, causing type cast errors.
**Prevention:** Always verify typeof(json.data) == TYPE_DICTIONARY before assigning to a Dictionary variable.
