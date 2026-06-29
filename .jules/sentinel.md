## 2024-06-29 - Missing JSON Type Validation
**Vulnerability:** Parsed JSON data from user files is assigned to a Dictionary without type checking, which could crash the game if the file is tampered to contain an Array or primitive type.
**Learning:** Godot 4 JSON.parse() returns a Variant, and strict typing requires checking typeof() == TYPE_DICTIONARY before assignment.
**Prevention:** Always validate the type of json.data using typeof() before assigning it to strictly typed variables.
