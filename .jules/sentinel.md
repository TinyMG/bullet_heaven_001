## 2026-06-01 - JSON Type Validation Missing
**Vulnerability:** Untrusted local files parsed with JSON.new() lack type verification before assignment to static types.
**Learning:** Malformed or tampered local user data can cause fatal runtime crashes in Godot 4 if assigned to a strict type like Dictionary without checking.
**Prevention:** Always verify typeof(json.data) == TYPE_DICTIONARY after parsing JSON before casting or assigning.
