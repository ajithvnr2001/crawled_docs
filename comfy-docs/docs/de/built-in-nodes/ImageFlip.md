---
url: https://docs.comfy.org/de/built-in-nodes/ImageFlip/
title: Bild spiegeln - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:30.002840+00:00
---

# Bild spiegeln - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageFlip/

Transform

# Bild spiegeln - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der ImageFlip-Node spiegelt Bilder entlang verschiedener Achsen.

Seite kopierenSeite kopieren

Der ImageFlip-Node spiegelt Bilder entlang verschiedener Achsen. Er kann Bilder vertikal entlang der x-Achse oder horizontal entlang der y-Achse spiegeln. Der Node verwendet torch.flip-Operationen, um die Spiegelung basierend auf der ausgewählten Methode durchzuführen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Das Eingabebild, das gespiegelt werden soll| IMAGE| Ja| -  
`flip_method`| Die anzuwendende Spiegelungsrichtung (Standard: “x-axis: vertically”)| STRING| Ja| ”x-axis: vertically"  
"y-axis: horizontally”  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`image`| Das gespiegelte Ausgabebild| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageFlip/de.md)

* * *

**Source fingerprint (SHA-256):** `481cd167d57746f242fcc4b5f2e3bb0bff0184b5870626d5f24a34422464ddd6`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageFlip.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageFlip)

[Bild zuschneiden](https://docs.comfy.org/de/built-in-nodes/ImageCropV2)[Bild für Outpainting auffüllen](https://docs.comfy.org/de/built-in-nodes/ImagePadForOutpaint)
