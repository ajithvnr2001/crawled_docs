---
url: https://docs.comfy.org/de/built-in-nodes/ImageHistogram/
title: Bildhistogramm - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:30.064877+00:00
---

# Bildhistogramm - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageHistogram/

Utilities

# Bildhistogramm - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ImageHistogram analysiert die Farbverteilung eines Eingabebilds.

Seite kopierenSeite kopieren

Der Node ImageHistogram analysiert die Farbverteilung eines Eingabebilds. Er berechnet und gibt mehrere Histogramme aus, also Diagramme, die zeigen, wie viele Pixel im Bild jeden möglichen Intensitätswert haben. Er erzeugt separate Histogramme für die roten, grünen und blauen Farbkanäle, ein zusammengesetztes RGB-Histogramm und ein Luminanzhistogramm, das auf einer Standard-Helligkeitsformel basiert. Jedes Histogramm enthält 256 Bins und deckt Intensitätsstufen von 0 bis 255 ab.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Das zu analysierende Eingabebild. Der Node verarbeitet das erste Bild im Batch.| IMAGE| Ja| N/A  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`rgb`| Ein zusammengesetztes Histogramm, das die durchschnittliche Pixelintensität über die roten, grünen und blauen Kanäle darstellt.| HISTOGRAM  
`luminance`| Ein Histogramm der wahrgenommenen Helligkeit des Bildes, berechnet mit der Standard-Luminanzformel ITU-R BT.709.| HISTOGRAM  
`red`| Ein Histogramm, das die Verteilung der Pixelintensitäten im roten Farbkanal zeigt.| HISTOGRAM  
`green`| Ein Histogramm, das die Verteilung der Pixelintensitäten im grünen Farbkanal zeigt.| HISTOGRAM  
`blue`| Ein Histogramm, das die Verteilung der Pixelintensitäten im blauen Farbkanal zeigt.| HISTOGRAM  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageHistogram/de.md)

* * *

**Source fingerprint (SHA-256):** `5020f5cedd325250a207a00950011f4b6dc19ddfe4d172665ffca4982731dd5e`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageHistogram.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageHistogram)

[Element aus Liste abrufen](https://docs.comfy.org/de/built-in-nodes/GetItemFromList)[Vorschau als Text](https://docs.comfy.org/de/built-in-nodes/PreviewAny)
