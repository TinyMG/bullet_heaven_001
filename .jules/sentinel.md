## 2026-06-02 - Prevent Insecure JSON Deserialization Crashes
**Vulnerability:** Untyped JSON data from local files assigned directly to strongly-typed Dictionary.
**Learning:** In Godot 4, parsed JSON data must be strictly type-checked (e.g. typeof(json.data) == TYPE_DICTIONARY) before variable assignment to prevent runtime crashes from tampered user files.
**Prevention:** Always validate the type of json.data immediately after parsing before using or assigning it.
