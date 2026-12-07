---
url: https://docs.comfy.org/de/built-in-nodes/CenterCropImages/
title: Bild zuschneiden (zentriert) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:06.548223+00:00
---

# Bild zuschneiden (zentriert) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/CenterCropImages/

Transform

# Bild zuschneiden (zentriert) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node „Center Crop Images“ schneidet ein Bild von der Mitte auf eine angegebene Breite und Höhe zu.

Seite kopierenSeite kopieren

Der Node „Center Crop Images“ schneidet ein Bild von der Mitte auf eine angegebene Breite und Höhe zu. Er berechnet den zentralen Bereich des Eingabebilds und extrahiert einen rechteckigen Bereich mit den definierten Abmessungen. Ist die angeforderte Zuschnittgröße größer als das Bild, wird der Zuschnitt auf die Grenzen des Bildes beschränkt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Das Eingabebild, das zugeschnitten werden soll.| IMAGE| Ja| -  
`Breite`| Die Breite des Zuschnittbereichs (Standard: 512).| INT| Ja| 1 bis 8192  
`Höhe`| Die Höhe des Zuschnittbereichs (Standard: 512).| INT| Ja| 1 bis 8192  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`image`| Das resultierende Bild nach dem mittigen Zuschnitt.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CenterCropImages/de.md)

* * *

**Source fingerprint (SHA-256):** `1b22529602e3aca816b583158c4bb5aa51de3478ac8068c2a69a3392fb12746f`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/CenterCropImages.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/CenterCropImages)

[GLSL Shader](https://docs.comfy.org/de/built-in-nodes/GLSLShader)[Nach Bounding Boxes zuschneiden](https://docs.comfy.org/de/built-in-nodes/CropByBBoxes)
