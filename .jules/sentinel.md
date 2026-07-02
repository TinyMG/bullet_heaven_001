## 2026-07-02 - Fix Insecure Deserialization in Godot JSON Parsing
**Vulnerability:** Calling JSON.new().parse() without checking the type of json.data allows malicious user save or config files to crash the game (e.g. if an Array is provided but a Dictionary is expected).
**Learning:** In Godot 4, parsed JSON data defaults to Variant, meaning it could be an Array, Dictionary, String, float, etc. If the code strictly assigns json.data to a Dictionary variable without type checking, malformed input causes a fatal runtime crash.
**Prevention:** Always strictly type-check json.data (e.g. typeof(json.data) == TYPE_DICTIONARY) before variable assignment or usage when parsing user-provided files like settings.json or save_data.json.
