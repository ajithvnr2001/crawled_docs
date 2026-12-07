---
url: https://docs.comfy.org/de/built-in-nodes/ImageSharpen/
title: Bild sch\u00e4rfen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:31.231146+00:00
---

# Bild schärfen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageSharpen/

Filters

# Bild schärfen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der ImageSharpen-Node verbessert die Klarheit eines Bildes, indem er dessen Kanten und Details betont.

Seite kopierenSeite kopieren

Der ImageSharpen-Node verbessert die Klarheit eines Bildes, indem er dessen Kanten und Details betont. Er wendet einen Schärfungsfilter auf das Bild an, dessen Intensität und Radius angepasst werden können, wodurch das Bild definierter und schärfer erscheint.

## Eingaben

Feld| Beschreibung| Datentyp  
---|---|---  
`Bild`| Das zu schärfende Eingabebild. Dieser Parameter ist entscheidend, da er das Basisbild bestimmt, auf das der Schärfungseffekt angewendet wird.| `IMAGE`  
`Schärferadius`| Definiert den Radius des Schärfungseffekts. Ein größerer Radius bedeutet, dass mehr Pixel um die Kante herum beeinflusst werden, was zu einem ausgeprägteren Schärfungseffekt führt.| `INT`  
`Sigma`| Steuert die Ausbreitung des Schärfungseffekts. Ein höherer Sigma-Wert führt zu einem weicheren Übergang an den Kanten, während ein niedrigerer Sigma-Wert die Schärfung lokaler macht.| `FLOAT`  
`Alpha`| Passt die Intensität des Schärfungseffekts an. Höhere Alpha-Werte führen zu einem stärkeren Schärfungseffekt.| `FLOAT`  
  
## Ausgaben

Feld| Beschreibung| Datentyp  
---|---|---  
`image`| Das geschärfte Bild mit verbesserten Kanten und Details, bereit für die weitere Verarbeitung oder Anzeige.| `IMAGE`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageSharpen/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageSharpen.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageSharpen)

[Bild quantisieren](https://docs.comfy.org/de/built-in-nodes/ImageQuantize)[Morphologie anwenden](https://docs.comfy.org/de/built-in-nodes/Morphology)
