# Android 17 QPR2 tombstone schema review

Reviewed 2026-10-21.

## Finding

`android17-qpr2-release` (`f27a8b52f9bf2b6c185c244ea0d7373df6ecfd8a`) differs
from `android17-release` (`545d2487e38192a2ce25040897ced877cf6b4f53`) by a
single enum symbol rename in `debuggerd/proto/tombstone.proto`:

```diff
   enum Type {
-    UNKNOWN = 0;
+    NONE = 0;
     USE_AFTER_FREE = 1;
```

No fields, field numbers, wire types, enums values, or imports changed.

## Decision

- Keep `MemoryError.Type.UNKNOWN(0)` unchanged to preserve Java source and
  binary compatibility across Android 16, Android 17, and Android 17 QPR2.
- Document the upstream rename in `MemoryError.Type.UNKNOWN` Javadoc.
- Add `android17-qpr2-release` to `upstream.json` with SHA-256
  `03e4edd3f306cf01c3ff0ff976703de11596ba70f1fd9ac9e14b25e572ebb6bb`.
