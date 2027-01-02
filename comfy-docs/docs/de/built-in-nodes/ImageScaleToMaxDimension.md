---
url: https://docs.comfy.org/de/built-in-nodes/ImageScaleToMaxDimension/
title: Bild auf maximale Abmessung skalieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:29.648238+00:00
---

# Bild auf maximale Abmessung skalieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageScaleToMaxDimension/

Upscaling

# Bild auf maximale Abmessung skalieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ImageScaleToMaxDimension ändert die Größe von Bildern, sodass sie in eine angegebene maximale Dimension passen

Seite kopierenSeite kopieren

Der Node ImageScaleToMaxDimension ändert die Größe von Bildern, sodass sie in eine angegebene maximale Dimension passen, während das ursprüngliche Seitenverhältnis beibehalten wird. Er ermittelt, ob das Bild im Hoch- oder Querformat vorliegt, und skaliert dann die größere Dimension auf die Zielgröße, während die kleinere Dimension proportional angepasst wird. Der Node unterstützt mehrere Hochskalierungsmethoden für unterschiedliche Anforderungen an Qualität und Leistung.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Das Eingabebild, dessen Größe geändert werden soll| IMAGE| Ja| -  
`Upscale-Methode`| Die Interpolationsmethode, die für die Skalierung des Bildes verwendet wird (Standard: “area”)| STRING| Ja| ”area"  
"lanczos"  
"bilinear"  
"nearest-exact"  
"bilinear"  
"bicubic"  
"ravu”  
`Maximale Größe`| Die maximale Dimension für das skalierte Bild (Standard: 512)| INT| Ja| 0 bis 16384  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`image`| Das skalierte Bild, dessen größte Dimension der angegebenen Größe entspricht| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageScaleToMaxDimension/de.md)

* * *

**Source fingerprint (SHA-256):** `ce90c5107466927cb0e17c16e37e47ef939273253497acd4a23c4a73608e4f22`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageScaleToMaxDimension.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageScaleToMaxDimension)

[Bild um Faktor hochskalieren](https://docs.comfy.org/de/built-in-nodes/ImageScaleBy)[Bild auf Gesamtpixelzahl skalieren](https://docs.comfy.org/de/built-in-nodes/ImageScaleToTotalPixels)
