## 2024-05-24 - Missing Type Check on Local JSON Parsing
**Vulnerability:** Insecure deserialization of user files (`save_data.json` and `settings.json`) without type checking `json.data` before casting to Dictionary, which can cause runtime crashes if files are tampered with.
**Learning:** In Godot 4, data parsed from local files via `JSON.new().parse()` must be strictly type-checked using `typeof()` before variable assignment.
**Prevention:** Always validate the type of `json.data` (e.g., `typeof(json.data) == TYPE_DICTIONARY`) before assuming its structure or passing it to typed variables.
