---
url: https://docs.comfy.org/de/built-in-nodes/FluxProFillNode/
title: Flux.1 Bild f\u00fcllen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:20.032963+00:00
---

# Flux.1 Bild füllen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/FluxProFillNode/

BFL

# Flux.1 Bild füllen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Führt Inpainting an einem Bild basierend auf Maske und Prompt durch.

Seite kopierenSeite kopieren

Führt Inpainting an einem Bild basierend auf Maske und Prompt durch. Dieser Node verwendet das Flux.1-Modell, um maskierte Bereiche eines Bildes gemäß der bereitgestellten Textbeschreibung zu füllen und neuen Inhalt zu erzeugen, der zum umgebenden Bild passt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Das Eingabebild, für das Inpainting durchgeführt werden soll| IMAGE| Ja| -  
`Maske`| Die Maske, die definiert, welche Bereiche des Bildes gefüllt werden sollen| MASK| Ja| -  
`Prompt`| Prompt für die Bilderzeugung (Standard: leerer String)| STRING| Nein| -  
`prompt_upsampling`| Ob ein Upsampling für den Prompt durchgeführt werden soll. Wenn aktiv, wird der Prompt automatisch für eine kreativere Generierung verändert, aber die Ergebnisse sind nicht deterministisch (derselbe Seed erzeugt nicht exakt dasselbe Ergebnis). (Standard: false)| BOOLEAN| Nein| -  
`Guidance`| Guidance-Stärke für den Bilderzeugungsprozess (Standard: 60)| FLOAT| Nein| 1.5-100  
`Schritte`| Anzahl der Schritte für den Bilderzeugungsprozess (Standard: 50)| INT| Nein| 15-50  
`Seed`| Der Zufalls-Seed, der zum Erzeugen des Rauschens verwendet wird. (Standard: 0)| INT| Nein| 0-18446744073709551615  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`output_image`| Das erzeugte Bild mit den gemäß dem Prompt gefüllten maskierten Bereichen| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FluxProFillNode/de.md)

* * *

**Source fingerprint (SHA-256):** `11aa071c52897788d9d7dae4105ffdf747d3cb91d75a0ad7cfacd7ca1ddd2ac1`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/FluxProFillNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/FluxProFillNode)

[Flux.1 Bild erweitern](https://docs.comfy.org/de/built-in-nodes/FluxProExpandNode)[Flux 1.1 [pro] Ultra Image](https://docs.comfy.org/de/built-in-nodes/FluxProUltraImageNode)
