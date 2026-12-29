---
'@backstage/frontend-plugin-api': minor
---

Added the public `TitleTranslation` type for `coreExtensionData.titleTranslation`. Custom title renderers can now read the optional `configuredTitle` override to honor the extension's configured title when English (`en`) is selected.
