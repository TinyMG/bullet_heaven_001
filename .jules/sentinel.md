
## 2024-07-05 - Insecure JSON Deserialization Type Checking
**Vulnerability:** Parsing JSON without validating its type structure.
**Learning:** In Godot 4, `json.data` after `json.parse()` could be an Array, String, int, or float. Directly assigning it to a Dictionary variable like `var data: Dictionary = json.data` can crash the game if the parsed JSON structure is not as expected, especially from a user-modifiable local file.
**Prevention:** Always type-check parsed JSON (e.g., `typeof(json.data) == TYPE_DICTIONARY`) before variable assignment.
