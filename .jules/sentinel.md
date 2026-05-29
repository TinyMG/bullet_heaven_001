## 2024-05-29 - Type confusion in JSON deserialization
**Vulnerability:** Loading `json.data` into a statically typed `Dictionary` variable without checking `typeof(json.data) == TYPE_DICTIONARY` can crash the Godot application if a user tampers with their local save or settings files to make the root element an Array or primitive type instead of an Object/Dictionary.
**Learning:** Parsing JSON successfully (`err == OK`) only ensures the format is valid JSON, but not that it represents the expected data structure.
**Prevention:** Always validate the `typeof(json.data)` against expected structure constants (e.g. `TYPE_DICTIONARY` or `TYPE_ARRAY`) before casting or extracting data from parsed JSON files in Godot.
