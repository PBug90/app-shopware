---
'@laioutr/app-shopware': patch
---

Cart items now carry their product cover image. The store-api serializes a cart line item's `cover` as the media entity itself, not as the `ProductMedia` wrapper the generated schema claims, so the mapper read one level too deep and always dropped the image.
