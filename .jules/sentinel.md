## 2026-07-06 - Secure JSON Parsing
**Vulnerability:** Godot 4 JSON.parse() does not guarantee the returned data type, leading to potential runtime crashes when strict typing (like `var data: Dictionary = json.data`) is applied to maliciously modified save or settings files.
**Learning:** Parsing JSON from local user files (like `user://save_data.json`) is a vector for input manipulation, which can cause unhandled runtime type errors if the expected structure is assumed without verification.
**Prevention:** Always validate the type of `json.data` using `typeof()` (e.g., `typeof(json.data) == TYPE_DICTIONARY`) immediately after parsing and before assigning it to strictly typed variables or accessing its elements.
