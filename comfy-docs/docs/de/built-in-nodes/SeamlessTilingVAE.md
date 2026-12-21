---
url: https://docs.comfy.org/de/built-in-nodes/SeamlessTilingVAE/
title: Nahtloses Kacheln (VAE) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:28.246026+00:00
---

# Nahtloses Kacheln (VAE) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SeamlessTilingVAE/

Patch

# Nahtloses Kacheln (VAE) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Macht, dass der VAE kodiert und dekodiert, während die Bildränder umgewickelt werden, sodass gekachelte Bilder keine Naht haben.

Seite kopierenSeite kopieren

Macht, dass der VAE kodiert und dekodiert, während die Bildränder umgewickelt werden, sodass gekachelte Bilder keine Naht haben. Verwenden Sie es zusammen mit Seamless Tiling, das das Modell auf die gleiche Weise patcht.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`vae`| VAE, der gepatcht werden soll.| VAE| Ja| -  
`tile_x`| Die linken und rechten Ränder umwickeln (Standard: True).| BOOLEAN| Ja| True / False  
`tile_y`| Die oberen und unteren Ränder umwickeln (Standard: True).| BOOLEAN| Ja| True / False  
  
**Hinweis:** Setzen Sie beide Optionen auf false, wenn das Bild nicht gekachelt werden soll, damit seine gegenüberliegenden Ränder nicht ineinander überblenden.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`vae`| Der gepatchte VAE mit aktivierter Randumwicklung.| VAE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeamlessTilingVAE/de.md)

* * *

**Source fingerprint (SHA-256):** `bfbdf592d3f211b00dbbbef603765e74b158d8a6d4ddfea2137aeb86747fdf8c`

Zuletzt geändert am 21. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SeamlessTilingVAE.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SeamlessTilingVAE)

[Nahtloses Kacheln](https://docs.comfy.org/de/built-in-nodes/SeamlessTiling)[Adaptive projizierte Führung](https://docs.comfy.org/de/built-in-nodes/APG)
