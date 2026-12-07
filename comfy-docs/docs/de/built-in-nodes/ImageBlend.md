---
url: https://docs.comfy.org/de/built-in-nodes/ImageBlend/
title: Bilder \u00fcberblenden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:29.219296+00:00
---

# Bilder überblenden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageBlend/

Filters

# Bilder überblenden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ImageBlend dient dazu, zwei Bilder basierend auf einem angegebenen Mischmodus und Mischfaktor miteinander zu mischen.

Seite kopierenSeite kopieren

Der Node `ImageBlend` dient dazu, zwei Bilder basierend auf einem angegebenen Mischmodus und Mischfaktor miteinander zu mischen. Er unterstützt verschiedene Mischmodi wie normal, multiply, screen, overlay, soft light und difference und ermöglicht so vielseitige Bildmanipulations- und Compositing-Techniken. Dieser Node ist unerlässlich, um zusammengesetzte Bilder zu erstellen, indem die visuelle Interaktion zwischen zwei Bildebenen angepasst wird.

## Eingaben

Feld| Beschreibung| Datentyp  
---|---|---  
`Bild 1`| Das erste zu mischende Bild. Es dient als Basisebene für den Mischvorgang.| `IMAGE`  
`Bild 2`| Das zweite zu mischende Bild. Abhängig vom Mischmodus verändert es das Erscheinungsbild des ersten Bildes.| `IMAGE`  
`Überblendfaktor`| Bestimmt die Gewichtung des zweiten Bildes in der Mischung. Ein höherer Mischfaktor verleiht dem zweiten Bild im resultierenden Mischergebnis mehr Gewicht.| `FLOAT`  
`Überblendmodus`| Gibt die Methode zum Mischen der beiden Bilder an. Unterstützt Modi wie normal, multiply, screen, overlay, soft light und difference, die jeweils einen eigenen visuellen Effekt erzeugen.| COMBO[STRING]  
  
## Ausgaben

Feld| Beschreibung| Datentyp  
---|---|---  
`image`| Das resultierende Bild nach dem Mischen der beiden Eingabebilder gemäß dem angegebenen Mischmodus und Faktor.| `IMAGE`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageBlend/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageBlend.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageBlend)

[Rauschen zum Bild hinzufügen](https://docs.comfy.org/de/built-in-nodes/ImageAddNoise)[Bild weichzeichnen](https://docs.comfy.org/de/built-in-nodes/ImageBlur)
