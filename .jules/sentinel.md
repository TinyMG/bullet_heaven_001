## 2026-06-16 - Missing Type Check in JSON Deserialization
**Vulnerability:** Insecure deserialization. `JSON.new().parse()` results are assigned directly to dictionaries without type checking (`typeof(json.data) == TYPE_DICTIONARY`).
**Learning:** If a local save or settings file is tampered with and contains an array or primitive type instead of an object/dictionary, `json.data` is not a Dictionary. Assigning it directly to `var data: Dictionary` causes a runtime crash.
**Prevention:** Always check `typeof(json.data) == TYPE_DICTIONARY` before using the parsed JSON data, particularly from user-modifiable files.
