## 2024-06-30 - Insecure JSON Deserialization Type Casting
**Vulnerability:** Parsing JSON from local files (e.g., settings, saves) and casting it directly to a Dictionary without type checking could cause runtime crashes if the data is tampered with and replaced with primitives or arrays.
**Learning:** Godot 4 JSON.parse() returns a Variant in json.data, which can be any type. Implicit or explicit casting to Dictionary without verification is unsafe.
**Prevention:** Always verify the type of parsed JSON data using `typeof(json.data) == TYPE_DICTIONARY` before assignment.
