## 2026-06-12 - Insecure JSON Deserialization in Godot User Files
**Vulnerability:** Parsed JSON data from local user files (e.g., `user://save_data.json`) was being directly cast to a Dictionary without type checking.
**Learning:** In Godot 4, `JSON.new().parse()` can return various data types. If a user tampers with the save file and replaces the dictionary with an array or primitive type, the subsequent direct cast to `Dictionary` will cause a runtime crash.
**Prevention:** Always strictly type-check parsed JSON data (e.g., `typeof(json.data) == TYPE_DICTIONARY`) before assigning it to a typed variable, especially when the source file is user-modifiable.
