## 2024-06-13 - Insecure JSON Deserialization in Godot
**Vulnerability:** User files were loaded via JSON.new().parse() without validating if json.data was actually a Dictionary before assignment, which could crash the game if the user file was malformed or modified.
**Learning:** In Godot 4, JSON.parse() returns an Error code, but json.data can be any valid JSON type (Array, int, string), not just Dictionary. Strict type-checking is required before casting.
**Prevention:** Always check typeof(json.data) == TYPE_DICTIONARY before assigning to a Dictionary variable when reading from user files.
