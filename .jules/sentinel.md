## 2024-05-24 - Strict Type Checking for Local JSON File Parsing
 **Vulnerability:** Parsing user-modifiable JSON files (like saves and settings) without type-checking json.data can crash the game if the data type mismatches expected typed variables.
 **Learning:** Local files in user:// are untrusted input. Deserialization must ensure the parsed output matches expected data structures.
 **Prevention:** Always check typeof(json.data) == TYPE_DICTIONARY before assigning it to typed variables or processing it.
