---
url: https://docs.comfy.org/de/built-in-nodes/ViduTextToVideoNode/
title: Vidu Text-zu-Video-Generierung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:28.144994+00:00
---

# Vidu Text-zu-Video-Generierung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ViduTextToVideoNode/

Vidu

# Vidu Text-zu-Video-Generierung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node „Vidu Text To Video Generation“ erstellt Videos aus Textbeschreibungen.

Seite kopierenSeite kopieren

Der Node „Vidu Text To Video Generation“ erstellt Videos aus Textbeschreibungen. Er verwendet das Vidu-Videogenerierungsmodell, um Ihre Text-Prompts in Videoinhalte mit anpassbaren Einstellungen für Dauer, Seitenverhältnis und visuellen Stil umzuwandeln.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Modellname| COMBO| Ja| `viduq1`  
`prompt`| Eine textuelle Beschreibung für die Videogenerierung| STRING| Ja| -  
`Dauer`| Dauer des Ausgabevideos in Sekunden (Standard: 5)| INT| Nein| 5-5  
`Seed`| Seed für die Videogenerierung (0 für zufällig) (Standard: 0)| INT| Nein| 0-2147483647  
`Seitenverhältnis`| Das Seitenverhältnis des Ausgabevideos| COMBO| Nein| `16:9`  
`9:16`  
`1:1`  
`Auflösung`| Unterstützte Werte können je nach Modell und Dauer variieren| COMBO| Nein| `1080p`  
`Bewegungsamplitude`| Die Bewegungsamplitude von Objekten im Frame| COMBO| Nein| `auto`  
`small`  
`medium`  
`large`  
  
**Hinweis:** Das Feld `prompt` ist erforderlich und darf nicht leer sein. Der Parameter `duration` ist derzeit auf 5 Sekunden festgelegt.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`output`| Das generierte Video basierend auf dem Text-Prompt| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViduTextToVideoNode/de.md)

* * *

**Source fingerprint (SHA-256):** `913efbb516c40e03ced1fef59905c7efa7737f0506368c9afcacb3b65aa4af66`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ViduTextToVideoNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ViduTextToVideoNode)

[Vidu Start- und Endbild-zu-Video-Generierung](https://docs.comfy.org/de/built-in-nodes/ViduStartEndToVideoNode)[HappyHorse Bild zu Video](https://docs.comfy.org/de/built-in-nodes/HappyHorseImageToVideoApi)
