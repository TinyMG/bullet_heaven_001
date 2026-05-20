## 2024-05-24 - Missing Dictionary Type Validation on JSON.parse()
**Vulnerability:** Godot `JSON.parse()` can return arrays or primitive types when it successfully parses valid JSON data that is not a dictionary. If the game code implicitly casts `json.data` to a `Dictionary` (e.g. `var data: Dictionary = json.data`), it causes a hard runtime crash when reading malformed/tampered save/settings files containing a valid JSON array or string.
**Learning:** Type-safety is necessary even when dealing with valid JSON files because the parsed data structure may not match the expected structure.
**Prevention:** Always validate the structure of parsed JSON data using `typeof(json.data) == TYPE_DICTIONARY` before interacting with the loaded object or casting it to a Dictionary.
