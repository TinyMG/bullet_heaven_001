## 2026-07-04 - Insecure JSON Deserialization Type Casting
**Vulnerability:** Parsed JSON data from user files was directly assigned to typed Dictionary variables without validation.
**Learning:** In Godot 4, assigning an unexpected type (like Array) to a strictly typed variable causes a runtime crash, which can be exploited via tampered local save/settings files.
**Prevention:** Always verify the type of parsed JSON data (e.g., `typeof(json.data) == TYPE_DICTIONARY`) before using or assigning it.
