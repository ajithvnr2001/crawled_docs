---
url: https://docs.comfy.org/de/built-in-nodes/ResizeAndPadImage/
title: Bild skalieren und auff\u00fcllen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:29.893559+00:00
---

# Bild skalieren und auffüllen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ResizeAndPadImage/

Transform

# Bild skalieren und auffüllen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ResizeAndPadImage ändert die Größe eines Bildes, sodass es in vorgegebene Abmessungen passt

Seite kopierenSeite kopieren

Der Node ResizeAndPadImage ändert die Größe eines Bildes, sodass es in vorgegebene Abmessungen passt, während das ursprüngliche Seitenverhältnis erhalten bleibt. Er skaliert das Bild proportional herunter, um in die Zielbreite und -höhe zu passen, und fügt anschließend an den Rändern Padding hinzu, um verbleibenden Platz auszufüllen. Die Padding-Farbe und die Interpolationsmethode können angepasst werden, um das Erscheinungsbild der aufgefüllten Bereiche und die Qualität der Größenänderung zu steuern.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Das Eingabebild, dessen Größe geändert und das aufgefüllt werden soll| IMAGE| Ja| -  
`target_width`| Die gewünschte Breite des Ausgabebilds (Standard: 512)| INT| Ja| 1 bis MAX_RESOLUTION  
`target_height`| Die gewünschte Höhe des Ausgabebilds (Standard: 512)| INT| Ja| 1 bis MAX_RESOLUTION  
`padding_color`| Die Farbe für die Padding-Bereiche um das skalierte Bild (Standard: „white“)| COMBO| Ja| ”white"  
"black”  
`interpolation`| Die Interpolationsmethode, die zum Skalieren des Bildes verwendet wird (Standard: „area“)| COMBO| Ja| ”area"  
"bicubic"  
"nearest-exact"  
"bilinear"  
"lanczos"  
"ravu”  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`image`| Das skalierte und aufgefüllte Ausgabebild| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ResizeAndPadImage/de.md)

* * *

**Source fingerprint (SHA-256):** `527a7260282f5233478e00fb33812c5a179d46f69db5e3c8546b8c2551dac176`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ResizeAndPadImage.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ResizeAndPadImage)

[Bild zuschneiden (zufällig)](https://docs.comfy.org/de/built-in-nodes/RandomCropImages)[Bilder nach längerer Kante skalieren (VERALTET)](https://docs.comfy.org/de/built-in-nodes/ResizeImagesByLongerEdge)
