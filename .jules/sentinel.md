## 2026-07-08 - Insecure JSON Deserialization Type Check
**Vulnerability:** Loading JSON from tampered local files and directly casting to a Dictionary causes a runtime crash.
**Learning:** JSON parsing from external files does not guarantee the root object is a Dictionary, but Godot strictly checks types upon variable assignment.
**Prevention:** Always check `typeof(json.data) == TYPE_DICTIONARY` (or the expected type) before assigning the parsed data to a strictly typed variable.
