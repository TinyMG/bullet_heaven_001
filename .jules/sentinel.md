## 2024-05-24 - [Preventing Runtime Crashes from Malformed JSON Deserialization]
**Vulnerability:** Insecure deserialization. `JSON.new().parse()` implicitly assumed the root JSON element was an object (Dictionary). If a tampered user file contained an array or primitive type, assigning it to a Dictionary variable would cause a runtime crash.
**Learning:** Godot 4's `JSON.parse` does not guarantee the returned data type. When parsing local files, the `typeof(json.data)` must be strictly validated before usage to prevent crashes.
**Prevention:** Always strictly type-check `typeof(json.data) == TYPE_DICTIONARY` (or the expected type) immediately after parsing JSON from untrusted or user-modifiable sources before variable assignment.
