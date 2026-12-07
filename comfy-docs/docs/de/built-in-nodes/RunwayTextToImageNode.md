---
url: https://docs.comfy.org/de/built-in-nodes/RunwayTextToImageNode/
title: Runway Text zu Bild - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:06.463426+00:00
---

# Runway Text zu Bild - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RunwayTextToImageNode/

Runway

# Runway Text zu Bild - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Runway Text to Image-Node erzeugt Bilder aus Text-Prompts mithilfe von Runways Gen-4-Modell.

Seite kopierenSeite kopieren

Der Runway Text to Image-Node erzeugt Bilder aus Text-Prompts mithilfe von Runways Gen-4-Modell. Sie können eine Textbeschreibung angeben und optional ein Referenzbild einbeziehen, um den Bildgenerierungsprozess zu steuern. Der Node übernimmt die API-Kommunikation und gibt das generierte Bild zurück.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`prompt`| Text-Prompt für die Generierung (Standard: "")| STRING| Ja| -  
`ratio`| Seitenverhältnis für das generierte Bild| COMBO| Ja| ”16:9"  
"1:1"  
"21:9"  
"2:3"  
"3:2"  
"4:5"  
"5:4"  
"9:16"  
"9:21”  
`reference_image`| Optionales Referenzbild zur Steuerung der Generierung| IMAGE| Nein| -  
  
**Hinweis:** Das Referenzbild darf die Abmessungen 7999x7999 Pixel nicht überschreiten und muss ein Seitenverhältnis zwischen 0,5 und 2,0 aufweisen. Wenn ein Referenzbild bereitgestellt wird, steuert es den Bildgenerierungsprozess.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`output`| Das generierte Bild basierend auf dem Text-Prompt und dem optionalen Referenzbild| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RunwayTextToImageNode/de.md)

* * *

**Source fingerprint (SHA-256):** `c9403da2e9ad8f663d3eea32eb549843696262e4472fc8d58c1f56ef9cc5aa7d`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RunwayTextToImageNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RunwayTextToImageNode)

[Reve-Bildremix](https://docs.comfy.org/de/built-in-nodes/ReveImageRemixNode)[Tencent HY Image: Bearbeiten](https://docs.comfy.org/de/built-in-nodes/HunyuanImageEditApi)
