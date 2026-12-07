---
url: https://docs.comfy.org/de/built-in-nodes/ImageCrop/
title: Bild zuschneiden (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:29.598510+00:00
---

# Bild zuschneiden (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageCrop/

Transform

# Bild zuschneiden (VERALTET) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der ImageCrop-Node ist darauf ausgelegt, Bilder auf eine angegebene Breite und Höhe zuzuschneiden, beginnend bei einer gegebenen x- und y-Koordinate.

Seite kopierenSeite kopieren

Der `ImageCrop`-Node ist darauf ausgelegt, Bilder auf eine angegebene Breite und Höhe zuzuschneiden, beginnend bei einer gegebenen x- und y-Koordinate. Diese Funktionalität ist wichtig, um sich auf bestimmte Bereiche eines Bildes zu konzentrieren oder die Bildgröße an bestimmte Anforderungen anzupassen.

## Eingaben

Feld| Beschreibung| Datentyp  
---|---|---  
`image`| Das Eingabebild, das zugeschnitten werden soll. Dieser Parameter ist entscheidend, da er das Quellbild definiert, aus dem anhand der angegebenen Abmessungen und Koordinaten ein Bereich extrahiert wird.| `IMAGE`  
`width`| Gibt die Breite des zugeschnittenen Bildes an. Dieser Parameter bestimmt, wie breit das resultierende zugeschnittene Bild sein wird.| `INT`  
`height`| Gibt die Höhe des zugeschnittenen Bildes an. Dieser Parameter bestimmt die Höhe des resultierenden zugeschnittenen Bildes.| `INT`  
`x`| Die x-Koordinate der oberen linken Ecke des Zuschneidebereichs. Dieser Parameter legt den Startpunkt für die Breitendimension des Zuschnitts fest.| `INT`  
`y`| Die y-Koordinate der oberen linken Ecke des Zuschneidebereichs. Dieser Parameter legt den Startpunkt für die Höhendimension des Zuschnitts fest.| `INT`  
  
## Ausgaben

Feld| Beschreibung| Datentyp  
---|---|---  
`image`| Das zugeschnittene Bild als Ergebnis des Zuschneidevorgangs. Diese Ausgabe ist wichtig für die weitere Verarbeitung oder Analyse des angegebenen Bildbereichs.| `IMAGE`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageCrop/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageCrop.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageCrop)

[Nach Bounding Boxes zuschneiden](https://docs.comfy.org/de/built-in-nodes/CropByBBoxes)[Bild auf Maske zuschneiden](https://docs.comfy.org/de/built-in-nodes/ImageCropToMask)
