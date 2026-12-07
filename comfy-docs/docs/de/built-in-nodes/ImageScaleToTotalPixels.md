---
url: https://docs.comfy.org/de/built-in-nodes/ImageScaleToTotalPixels/
title: Bild auf Gesamtpixelzahl skalieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:31.157996+00:00
---

# Bild auf Gesamtpixelzahl skalieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageScaleToTotalPixels/

Upscaling

# Bild auf Gesamtpixelzahl skalieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ImageScaleToTotalPixels dient dazu, Bilder auf eine angegebene Gesamtzahl von Pixeln zu skalieren, während das Seitenverhältnis beibehalten wird.

Seite kopierenSeite kopieren

Der Node ImageScaleToTotalPixels dient dazu, Bilder auf eine angegebene Gesamtzahl von Pixeln zu skalieren, während das Seitenverhältnis beibehalten wird. Er bietet verschiedene Methoden zum Hochskalieren des Bildes, um die gewünschte Pixelanzahl zu erreichen.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Bild`| Das Eingabebild, das auf die angegebene Gesamtzahl von Pixeln hochskaliert werden soll.| `IMAGE`  
`Upscale-Methode`| Die Methode, die zum Hochskalieren des Bildes verwendet wird. Sie beeinflusst die Qualität und die Eigenschaften des hochskalierten Bildes.| COMBO[STRING]  
`Megapixel`| Die Zielgröße des Bildes in Megapixeln. Diese bestimmt die Gesamtzahl der Pixel im hochskalierten Bild.| `FLOAT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`image`| Das hochskalierte Bild mit der angegebenen Gesamtzahl von Pixeln unter Beibehaltung des ursprünglichen Seitenverhältnisses.| `IMAGE`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageScaleToTotalPixels/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageScaleToTotalPixels.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageScaleToTotalPixels)

[Bild auf maximale Abmessung skalieren](https://docs.comfy.org/de/built-in-nodes/ImageScaleToMaxDimension)[Bild hochskalieren (mit Modell)](https://docs.comfy.org/de/built-in-nodes/ImageUpscaleWithModel)
