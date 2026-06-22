## 2024-06-22 - Missing JSON Type Validation in Godot 4
**Vulnerability:** Insecure deserialization. Parsing JSON without validating the root type (e.g. `typeof(json.data) == TYPE_DICTIONARY`) causes process crashes if tampered user files contain invalid structures like arrays or strings.
**Learning:** Godot 4 `JSON.new().parse()` produces `Variant` types. Relying on implicit casts when assigning `Variant` to strictly-typed variables like `Dictionary` creates runtime instability.
**Prevention:** Always strictly validate `typeof(json.data) == TYPE_DICTIONARY` (or expected type) before assigning or accessing parsed data.
