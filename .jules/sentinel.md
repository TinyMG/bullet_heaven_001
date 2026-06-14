## 2026-06-14 - Insecure JSON Deserialization
**Vulnerability:** Missing type validation on parsed user JSON data (save data, settings) could cause runtime crashes when cast strictly to Dictionary.
**Learning:** Parsed JSON in Godot is dynamically typed and must be explicitly validated before use, as user-controlled files can be tampered with.
**Prevention:** Always verify typeof(json.data) matches the expected type (e.g., TYPE_DICTIONARY) before accessing its contents or assigning it to strictly typed variables.
