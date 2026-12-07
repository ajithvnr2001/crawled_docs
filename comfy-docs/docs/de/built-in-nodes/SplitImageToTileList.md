---
url: https://docs.comfy.org/de/built-in-nodes/SplitImageToTileList/
title: Bild in Liste von Kacheln aufteilen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:13.952282+00:00
---

# Bild in Liste von Kacheln aufteilen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SplitImageToTileList/

Batch

# Bild in Liste von Kacheln aufteilen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node „Split Image into List of Tiles“ unterteilt ein einzelnes Eingabebild in eine Reihe kleinerer, überlappender rechteckiger Bereiche, sogenannte Kacheln.

Seite kopierenSeite kopieren

Der Node „Split Image into List of Tiles“ unterteilt ein einzelnes Eingabebild in eine Reihe kleinerer, überlappender rechteckiger Bereiche, sogenannte Kacheln. Er erzeugt eine Batch-Liste dieser Kacheln, die von anderen Nodes einzeln verarbeitet werden können. Die Größe jeder Kachel und der Überlappungsgrad zwischen ihnen können angegeben werden.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Das Eingabebild, das in Kacheln aufgeteilt werden soll.| IMAGE| Ja| -  
`tile_width`| Die Breite jeder Ausgabekachel in Pixeln (Standard: 1024).| INT| Ja| 64 bis 1048576  
`tile_height`| Die Höhe jeder Ausgabekachel in Pixeln (Standard: 1024).| INT| Ja| 64 bis 1048576  
`overlap`| Die Anzahl der Pixel, um die sich benachbarte Kacheln überlappen (Standard: 128).| INT| Ja| 0 bis 4096  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`image`| Eine Batch-Liste, die alle einzelnen Bildkacheln enthält.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SplitImageToTileList/de.md)

* * *

**Source fingerprint (SHA-256):** `4a04e7042446c2368091ffd051c781f9f0ec8496ab681ee9e0741bb269bb54af`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SplitImageToTileList.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SplitImageToTileList)

[Bild-Text-Paare mischen](https://docs.comfy.org/de/built-in-nodes/ShuffleImageTextDataset)[Bildfarbraum konvertieren](https://docs.comfy.org/de/built-in-nodes/ImageColorSpace)
