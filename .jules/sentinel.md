## 2024-05-15 - Insecure Local File Deserialization
**Vulnerability:** Settings and Save files loaded via `JSON.new().parse()` did not check the type of `json.data` before casting it to a Dictionary. This could crash the game if the file was modified to contain a valid JSON array or string instead of an object.
**Learning:** In Godot 4, `json.data` is a Variant and its type depends entirely on the file contents. Strongly typed variables (`var data: Dictionary`) will cause a hard crash if assigned a mismatched variant type.
**Prevention:** Always verify the type of `json.data` using `typeof(json.data) == TYPE_DICTIONARY` (or the expected type) before casting and using the loaded user data.
