---
"@radix-ui/react-dismissable-layer": patch
"radix-ui": patch
---

Fixed bugs where `Dialog` and other dismissable content closed on a press inside it if a capture listener had prevented the `pointerdown` event, and ignored the first outside press after an inside press that stopped propagation.
