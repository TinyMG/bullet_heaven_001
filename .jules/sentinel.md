
## 2024-05-18 - JSON Parsing Security in Godot 4
**Vulnerability:** Insecure deserialization. Assigning `json.data` to a strongly typed `Dictionary` variable without validation after `JSON.new().parse()` can cause a runtime crash or type mismatch error if the file has been tampered with or is malformed.
**Learning:** In Godot 4, parsed JSON data is dynamic. It must be strictly type-checked using `typeof()` before use, especially when loading data from user-modifiable local files.
**Prevention:** Always verify `typeof(json.data) == TYPE_DICTIONARY` (or the expected type) before assigning it to a typed variable.
