## 2024-05-27 - Insecure JSON Deserialization in Godot
**Vulnerability:** Parsing user-controlled JSON files directly into a typed `Dictionary` variable without validation.
**Learning:** Godot's `JSON.new().parse()` can return Arrays or primitive values depending on the file's content. Assigning non-dictionary data to `var data: Dictionary = json.data` causes a runtime crash, potentially enabling DoS via malformed save files.
**Prevention:** Always verify `typeof(json.data) == TYPE_DICTIONARY` before using parsed JSON data in Godot applications.
