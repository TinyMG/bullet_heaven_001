
## 2024-05-26 - Insecure Deserialization in Godot 4
**Vulnerability:** Missing strict type checking on data loaded from user-controlled files (`user://save_data.json` / settings) after parsing with `JSON.new().parse()`.
**Learning:** In Godot 4, `.data` from `JSON.parse()` can be of any basic type. Directly casting it to a Dictionary without a `typeof() == TYPE_DICTIONARY` check can cause a runtime crash if the file is tampered with.
**Prevention:** Always use `typeof()` to ensure the deserialized `json.data` is of the expected type before processing it.
