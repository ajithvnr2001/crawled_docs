---
url: https://docs.comfy.org/de/built-in-nodes/PrimitiveBoundingBox/
title: Bounding Box - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:59.325896+00:00
---

# Bounding Box - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/PrimitiveBoundingBox/

Primitive

# Bounding Box - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node PrimitiveBoundingBox erstellt einen einfachen rechteckigen Bereich, der durch seine Position und Größe definiert ist.

Seite kopierenSeite kopieren

Der Node PrimitiveBoundingBox erstellt einen einfachen rechteckigen Bereich, der durch seine Position und Größe definiert ist. Er verwendet X- und Y-Koordinaten für die obere linke Ecke sowie Werte für Breite und Höhe und gibt eine Bounding-Box-Datenstruktur aus, die von anderen Nodes in einem Workflow verwendet werden kann.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`x`| Die X-Koordinate für die obere linke Ecke der Bounding-Box (Standard: 0).| INT| Ja| 0 bis 16384  
`y`| Die Y-Koordinate für die obere linke Ecke der Bounding-Box (Standard: 0).| INT| Ja| 0 bis 16384  
`Breite`| Die Breite der Bounding-Box (Standard: 512).| INT| Ja| 1 bis 16384  
`Höhe`| Die Höhe der Bounding-Box (Standard: 512).| INT| Ja| 1 bis 16384  
  
Hinweis: Alle Maximalwerte folgen der MAX_RESOLUTION-Konstante von ComfyUI, welche die größte Bildabmessung definiert, die der Node akzeptiert.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`bounding_box`| Eine Datenstruktur, die die Eigenschaften `x`, `y`, `width` und `height` des definierten Rechtecks enthält.| BOUNDING_BOX  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PrimitiveBoundingBox/de.md)

* * *

**Source fingerprint (SHA-256):** `dc50286b09b8aaf7ff21eb699b9a04317f099b3deedb6cb7d4a1ec7668edeb97`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/PrimitiveBoundingBox.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/PrimitiveBoundingBox)

[Boolean](https://docs.comfy.org/de/built-in-nodes/PrimitiveBoolean)[Float](https://docs.comfy.org/de/built-in-nodes/PrimitiveFloat)
