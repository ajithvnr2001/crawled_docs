---
url: https://docs.comfy.org/de/built-in-nodes/ImageQuantize/
title: Bild quantisieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:30.823496+00:00
---

# Bild quantisieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageQuantize/

Filters

# Bild quantisieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ImageQuantize dient dazu, die Anzahl der Farben in einem Bild auf einen angegebenen Wert zu reduzieren

Seite kopierenSeite kopieren

Der Node ImageQuantize dient dazu, die Anzahl der Farben in einem Bild auf einen angegebenen Wert zu reduzieren, wobei optional Dithering-Techniken angewendet werden, um die visuelle Qualität zu erhalten. Dieser Prozess ist nützlich, um palettenbasierte Bilder zu erstellen oder die Farbkomplexität für bestimmte Anwendungen zu verringern.

## Eingaben

Feld| Beschreibung| Datentyp  
---|---|---  
`image`| Der Eingabe-Bildtensor, der quantisiert werden soll. Er beeinflusst die Ausführung des Nodes, da er die primären Daten darstellt, auf denen die Farbreduktion durchgeführt wird.| `IMAGE`  
`colors`| Gibt die Anzahl der Farben an, auf die das Bild reduziert werden soll. Beeinflusst direkt den Quantisierungsprozess, indem die Größe der Farbpalette bestimmt wird.| `INT`  
`dither`| Bestimmt die Dithering-Technik, die während der Quantisierung angewendet werden soll, und beeinflusst die visuelle Qualität und das Erscheinungsbild des Ausgabebilds.| COMBO[STRING]  
  
## Ausgaben

Feld| Beschreibung| Datentyp  
---|---|---  
`image`| Die quantisierte Version des Eingabebilds mit reduzierter Farbkomplexität und optional gedithert, um die visuelle Qualität zu erhalten.| `IMAGE`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageQuantize/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageQuantize.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageQuantize)

[Bild weichzeichnen](https://docs.comfy.org/de/built-in-nodes/ImageBlur)[Bild schärfen](https://docs.comfy.org/de/built-in-nodes/ImageSharpen)
