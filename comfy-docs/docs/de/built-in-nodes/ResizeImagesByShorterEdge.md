---
url: https://docs.comfy.org/de/built-in-nodes/ResizeImagesByShorterEdge/
title: Bilder nach k\u00fcrzerer Kante skalieren (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:05.685014+00:00
---

# Bilder nach kürzerer Kante skalieren (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ResizeImagesByShorterEdge/

Transform

# Bilder nach kürzerer Kante skalieren (VERALTET) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node skaliert Bilder so, dass die kürzere Kante einer angegebenen Länge entspricht, wobei das ursprüngliche Seitenverhältnis beibehalten wird.

Seite kopierenSeite kopieren

Dieser Node skaliert Bilder so, dass die kürzere Kante einer angegebenen Länge entspricht, wobei das ursprüngliche Seitenverhältnis beibehalten wird. Er berechnet neue Abmessungen basierend auf der Ziellänge für die kürzere Seite und gibt das skalierte Bild zurück.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Das zu skalierende Eingabebild.| IMAGE| Ja| -  
`shorter_edge`| Zieldimension für die kürzere Kante. (Standard: 512)| INT| Ja| 1 bis 8192  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`image`| Das skalierte Bild, bei dem die kürzere Kante der angegebenen Ziellänge entspricht.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ResizeImagesByShorterEdge/de.md)

* * *

**Source fingerprint (SHA-256):** `6bb3e1c974108ee7b75b47406ea02b3f47ca14305f9ee54d3d379eefbb7f26cd`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ResizeImagesByShorterEdge.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ResizeImagesByShorterEdge)

[Bilder nach längerer Kante skalieren (VERALTET)](https://docs.comfy.org/de/built-in-nodes/ResizeImagesByLongerEdge)[Bild auffüllen](https://docs.comfy.org/de/built-in-nodes/PadImageNode)
