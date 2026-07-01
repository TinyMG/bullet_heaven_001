## 2024-05-24 - Missing Type Validation in JSON Deserialization
**Vulnerability:** Missing type check on parsed JSON from user-controlled files.
**Learning:** In Godot 4, JSON.new().parse() can return any type. Assigning it directly to a Dictionary without validation causes a crash if the file is tampered with.
**Prevention:** Always use typeof(json.data) == TYPE_DICTIONARY before assignment.
