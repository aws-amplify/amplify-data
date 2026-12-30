---
'@aws-amplify/data-schema': patch
---

Fix model field types collapsing under TypeScript 7.1. `ModelField` now references its value type directly, so `identifier`, `secondaryIndexes` and `ClientSchema` resolve field types again.
