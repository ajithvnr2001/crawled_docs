---
url: https://docs.comfy.org/de/built-in-nodes/MinimaxImageToVideoNode/
title: MiniMax Bild zu Video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:50.603191+00:00
---

# MiniMax Bild zu Video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/MinimaxImageToVideoNode/

Minimax

# MiniMax Bild zu Video - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Erzeugt synchron Videos auf Basis eines Bildes und eines Prompts sowie optionaler Parameter unter Verwendung der MiniMax-API.

Seite kopierenSeite kopieren

Erzeugt synchron Videos auf Basis eines Bildes und eines Prompts sowie optionaler Parameter unter Verwendung der MiniMax-API. Dieser Node nimmt ein Eingabebild und eine Textbeschreibung entgegen, um eine Videosequenz zu erstellen; dabei stehen verschiedene Modelloptionen und Konfigurationseinstellungen zur Verfügung.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Bild, das als erstes Frame der Videogenerierung verwendet wird| IMAGE| Ja| -  
`prompt_text`| Text-Prompt zur Steuerung der Videogenerierung (Standard: leerer String)| STRING| Ja| -  
`model`| Modell, das für die Videogenerierung verwendet wird (Standard: “I2V-01”)| COMBO| Ja| ”I2V-01-Director"  
"I2V-01"  
"I2V-01-live”  
`seed`| Der Zufallsseed, der zum Erzeugen des Rauschens verwendet wird (Standard: 0)| INT| Nein| 0 bis 18446744073709551615  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`output`| Die generierte Videoausgabe| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MinimaxImageToVideoNode/de.md)

* * *

**Source fingerprint (SHA-256):** `90eef1d58fa0ae4897ab19d702ecad707948eb79181ac4927dba650056e954c8`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/MinimaxImageToVideoNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/MinimaxImageToVideoNode)

[MiniMax Hailuo 02 Video](https://docs.comfy.org/de/built-in-nodes/MinimaxHailuoVideoNode)[MiniMax Text to Video](https://docs.comfy.org/de/built-in-nodes/MinimaxTextToVideoNode)
