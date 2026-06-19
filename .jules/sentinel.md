## 2024-06-20 - Insecure Deserialization in JSON parsing
**Vulnerability:** JSON parsed from user files is cast to Dictionary without type checking.
**Learning:** `JSON.new().parse()` can return any type. A strict type check is required before casting.
**Prevention:** Always verify `typeof(json.data) == TYPE_DICTIONARY` before processing user-supplied JSON files.
