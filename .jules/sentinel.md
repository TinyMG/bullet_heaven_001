## 2024-06-04 - Insecure JSON Deserialization Type Casting
**Vulnerability:** Parsing JSON directly into a Dictionary without validating that the root element is indeed a Dictionary.
**Learning:** Godot's JSON.parse() can return valid types like arrays, strings, or numbers as root elements. If cast directly to Dictionary, it can crash the game if tampered.
**Prevention:** Always check typeof(json.data) == TYPE_DICTIONARY before using the parsed data.
