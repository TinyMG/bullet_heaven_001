## 2026-06-15 - Insecure JSON Deserialization in Godot 4
**Vulnerability:** Parsed local file JSON data was directly assigned to a strongly-typed Dictionary variable without verifying its underlying type.
**Learning:** In Godot 4, `JSON.new().parse()` populates `json.data` with the Godot equivalent of the JSON root element. If a malicious or malformed local user file (like `save_data.json` or `settings.json`) defines a root Array instead of an Object, Godot throws a fatal runtime type mismatch error when assigning to a `Dictionary`, potentially crashing the game.
**Prevention:** Always validate `typeof(json.data) == TYPE_DICTIONARY` before assignment.
