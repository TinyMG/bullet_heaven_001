## 2024-06-07 - Insecure JSON Deserialization Type Casting
**Vulnerability:** Parsing JSON directly into a typed Dictionary variable (`var data: Dictionary = json.data`) without first verifying the parsed data type.
**Learning:** Godot 4's `JSON.new().parse()` succeeds as long as the file contains valid JSON, but `json.data` is a `Variant`. Assigning it directly to a strictly typed variable like `Dictionary` without checking leads to a critical error if the types mismatch.
**Prevention:** Always verify the type of `json.data` using `typeof(json.data) == TYPE_DICTIONARY` before assignment.
