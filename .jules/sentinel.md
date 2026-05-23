## 2024-05-15 - Insecure JSON Deserialization Type Confusion
**Vulnerability:** Godot 4 `JSON.new().parse()` can parse arrays or primitives, which causes a runtime crash if directly typed as a `Dictionary`.
**Learning:** Type confusion during JSON deserialization from user-controlled local files (`user://`) leads to unhandled exceptions and client crashes.
**Prevention:** Always strictly type-check parsed JSON data with `typeof(json.data) == TYPE_DICTIONARY` before assignment to statically typed variables.
