## 2026-06-10 - [Missing Type Checking on Parsed User JSON]
**Vulnerability:** User JSON files (saves, settings) were parsed with JSON.new().parse() and assigned directly to a typed Dictionary variable without checking their actual type.
**Learning:** In Godot 4, parsed JSON is dynamically typed based on contents. Assigning to a statically typed Dictionary causes a runtime crash if the file is tampered to contain an array or other non-dictionary value.
**Prevention:** Always use 'typeof(json.data) == TYPE_DICTIONARY' to validate parsed file contents before variable assignment.
