## 2026-06-20 - Insecure JSON Deserialization in Godot 4
**Vulnerability:** Parsing JSON from local files (e.g., save data, settings) via `JSON.new().parse()` without validating the resulting data type before assigning it to a strictly typed `Dictionary` variable.
**Learning:** Malformed or maliciously tampered JSON files (e.g., containing an array or simple value instead of an object) bypass syntax checks but cause runtime crashes when assigned to a `Dictionary`, potentially leading to denial of service or unexpected states.
**Prevention:** Always validate the parsed data type (e.g., `typeof(json.data) == TYPE_DICTIONARY`) before assigning it to typed variables or accessing its keys.
