---
url: https://docs.comfy.org/de/built-in-nodes/Vidu3ImageToVideoNode/
title: Vidu Q3 Bild-zu-Video-Generierung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:27.993012+00:00
---

# Vidu Q3 Bild-zu-Video-Generierung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Vidu3ImageToVideoNode/

Vidu

# Vidu Q3 Bild-zu-Video-Generierung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node „Vidu Q3 Image-to-Video Generation“ erstellt eine Videosequenz ausgehend von einem Eingabebild.

Seite kopierenSeite kopieren

Der Node „Vidu Q3 Image-to-Video Generation“ erstellt eine Videosequenz ausgehend von einem Eingabebild. Er verwendet ein Vidu Q3-Modell, um das Bild zu animieren, optional geleitet durch einen Text-Prompt, und gibt eine Videodatei aus.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Modell zur Videogenerierung.| DYNAMIC_COMBO| Ja| `"viduq3-pro"`  
`"viduq3-turbo"`  
`Bild`| Ein Bild, das als Startframe des generierten Videos verwendet wird.| IMAGE| Ja| -  
`Prompt`| Ein optionaler Text-Prompt für die Videogenerierung (max. 2000 Zeichen) (Standard: leer).| STRING| Ja| -  
`Seed`| Der Seed-Wert, der verwendet wird, um die Zufälligkeit der Generierung zu steuern (Standard: 1).| INT| Ja| 0 bis 2147483647  
  
### viduq3-pro Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`resolution`| Auflösung des Ausgabevideos.| COMBO| Ja| `"720p"`  
`"1080p"`  
`"2K"`  
`duration`| Dauer des Ausgabevideos in Sekunden (Standard: 5).| INT| Ja| 1 bis 16  
`audio`| Wenn aktiviert, wird das Video mit Ton ausgegeben (einschließlich Dialogen und Soundeffekten) (Standard: False).| BOOLEAN| Ja| `True`  
`False`  
  
### viduq3-turbo Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`resolution`| Auflösung des Ausgabevideos.| COMBO| Ja| `"720p"`  
`"1080p"`  
`duration`| Dauer des Ausgabevideos in Sekunden (Standard: 5).| INT| Ja| 1 bis 16  
`audio`| Wenn aktiviert, wird das Video mit Ton ausgegeben (einschließlich Dialogen und Soundeffekten) (Standard: False).| BOOLEAN| Ja| `True`  
`False`  
  
**Hinweis:** Der Parameter `image` muss ein Seitenverhältnis zwischen 1:4 und 4:1 aufweisen (Hochformat bis Querformat). Der Parameter `prompt` ist optional, darf jedoch 2000 Zeichen nicht überschreiten. Die verfügbaren Optionen für `resolution` hängen vom ausgewählten Modell ab: `"viduq3-pro"` unterstützt `"720p"`, `"1080p"` und `"2K"`; `"viduq3-turbo"` unterstützt `"720p"` und `"1080p"`.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`output`| Die generierte Videodatei.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Vidu3ImageToVideoNode/de.md)

* * *

**Source fingerprint (SHA-256):** `77500d1e19928128decc010540670e311cd8ec4fcad913412517f47f0e27e15f`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Vidu3ImageToVideoNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Vidu3ImageToVideoNode)

[Vidu2 Text-zu-Video-Generierung](https://docs.comfy.org/de/built-in-nodes/Vidu2TextToVideoNode)[Vidu Q3 Start-/Endbild-zu-Video-Generierung](https://docs.comfy.org/de/built-in-nodes/Vidu3StartEndToVideoNode)
