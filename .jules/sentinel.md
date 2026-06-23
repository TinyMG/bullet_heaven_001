## 2026-06-23 - Prevent Type Crash from Insecure Deserialization
**Vulnerability:** Loading json.data into strongly typed variables directly after JSON.new().parse() can crash if the file is tampered with and contains an array or primitive.
**Learning:** Godot json parser does not guarantee the root object is a dictionary.
**Prevention:** Always check typeof(json.data) == TYPE_DICTIONARY before casting or using the parsed data.
