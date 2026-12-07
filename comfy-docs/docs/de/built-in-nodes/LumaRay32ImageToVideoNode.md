---
url: https://docs.comfy.org/de/built-in-nodes/LumaRay32ImageToVideoNode/
title: Luma Ray 3.2 Bild zu Video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:44.758978+00:00
---

# Luma Ray 3.2 Bild zu Video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LumaRay32ImageToVideoNode/

Luma

# Luma Ray 3.2 Bild zu Video - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Erzeugen Sie ein Video aus einem Start- und/oder Endframe mit dem Ray 3.2-Modell von Luma.

Seite kopierenSeite kopieren

Erzeugen Sie ein Video aus einem Start- und/oder Endframe mit dem Ray 3.2-Modell von Luma. Bildverankerte Generierungen haben immer eine Dauer von 5 Sekunden.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Prompt`| Text-Prompt für die Videogenerierung.| STRING| Ja| 1 bis 6000 Zeichen  
`Auflösung`| Die Ausgabeauflösung des generierten Videos (Standard: “720p”).| COMBO| Ja| ”360p"  
"540p"  
"720p"  
"1080p”  
`Schleife`| Lässt das Video nahtlos in einer Schleife laufen. Nicht verfügbar, wenn ein `end_frame` festgelegt ist.| BOOLEAN| Ja| True  
False  
`Seed`| Seed-Wert für reproduzierbare Generierung.| INT| Ja| 0 bis 2147483647  
`start_frame`| Erstes Frame des generierten Videos.| IMAGE| Nein| -  
`end_frame`| Letztes Frame des generierten Videos.| IMAGE| Nein| -  
  
**Hinweis:** Mindestens eines von `start_frame` oder `end_frame` muss angegeben werden. Wenn beide angegeben werden, geht das generierte Video vom Startframe zum Endframe über. Die Option `loop` kann nicht aktiviert werden, wenn ein `end_frame` festgelegt ist.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`video`| Die generierte Videoausgabe.| VIDEO  
`generation_id`| Die eindeutige Kennung für die Generierungsanfrage.| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LumaRay32ImageToVideoNode/de.md)

* * *

**Source fingerprint (SHA-256):** `ff479c196f10153ffa09af6acfb4e286d1934aa28a5e9b413613097a2cfb5f2a`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LumaRay32ImageToVideoNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LumaRay32ImageToVideoNode)

[Luma Ray 3.2 Video erweitern](https://docs.comfy.org/de/built-in-nodes/LumaRay32ExtendVideoNode)[Luma Ray 3.2 Keyframe](https://docs.comfy.org/de/built-in-nodes/LumaRay32KeyframeNode)
