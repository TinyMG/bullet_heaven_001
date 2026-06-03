## 2024-05-18 - Missing Type Check in JSON Deserialization
**Vulnerability:** Missing type check for JSON.new().parse() before casting to Dictionary.
**Learning:** In Godot 4, data parsed from local files via JSON.new().parse() must be strictly type-checked before variable assignment to prevent runtime crashes from tampered or malformed user files.
**Prevention:** Always check typeof(json.data) == TYPE_DICTIONARY before using it.
