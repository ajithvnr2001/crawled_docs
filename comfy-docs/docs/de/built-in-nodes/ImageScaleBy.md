---
url: https://docs.comfy.org/de/built-in-nodes/ImageScaleBy/
title: Bild um Faktor hochskalieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:31.018433+00:00
---

# Bild um Faktor hochskalieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageScaleBy/

Upscaling

# Bild um Faktor hochskalieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ImageScaleBy dient zum Hochskalieren von Bildern um einen angegebenen Skalierungsfaktor unter Verwendung verschiedener Interpolationsmethoden.

Seite kopierenSeite kopieren

Der Node ImageScaleBy dient zum Hochskalieren von Bildern um einen angegebenen Skalierungsfaktor unter Verwendung verschiedener Interpolationsmethoden. Er ermöglicht eine flexible Anpassung der Bildgröße und deckt unterschiedliche Anforderungen beim Hochskalieren ab.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`image`| Das Eingabebild, das hochskaliert werden soll. Dieser Parameter ist entscheidend, da er das Basisbild bereitstellt, das dem Hochskalierungsprozess unterzogen wird.| `IMAGE`  
`upscale_method`| Gibt die Interpolationsmethode an, die für das Hochskalieren verwendet werden soll. Die Wahl der Methode kann die Qualität und die Eigenschaften des hochskalierten Bildes beeinflussen.| COMBO[STRING]  
`Skalierungsfaktor`| Der Faktor, um den das Bild hochskaliert wird. Dies bestimmt die Größenänderung des Ausgabebilds im Verhältnis zum Eingabebild.| `FLOAT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`image`| Das hochskalierte Bild, das gemäß dem angegebenen Skalierungsfaktor und der Interpolationsmethode größer als das Eingabebild ist.| `IMAGE`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageScaleBy/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageScaleBy.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageScaleBy)

[Bild hochskalieren](https://docs.comfy.org/de/built-in-nodes/ImageScale)[Bild auf maximale Abmessung skalieren](https://docs.comfy.org/de/built-in-nodes/ImageScaleToMaxDimension)
