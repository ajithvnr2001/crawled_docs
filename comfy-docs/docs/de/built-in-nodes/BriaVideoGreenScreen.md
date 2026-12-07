---
url: https://docs.comfy.org/de/built-in-nodes/BriaVideoGreenScreen/
title: Bria Video Greenscreen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:02.199695+00:00
---

# Bria Video Greenscreen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/BriaVideoGreenScreen/

Bria

# Bria Video Greenscreen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ersetzt den Hintergrund eines Videos durch einen einfarbigen Chroma-Key-Hintergrund mithilfe der Bria API.

Seite kopierenSeite kopieren

Dieser Node ersetzt den Hintergrund eines Videos durch einen einfarbigen Chroma-Key-Hintergrund mithilfe der Bria API. Er verarbeitet das eingegebene Video und gibt ein neues Video zurück, bei dem der ursprüngliche Hintergrund entfernt und durch eine einheitliche grüne oder blaue Bildschirmfarbe ersetzt wurde.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Video`| Das zu verarbeitende Eingabevideo| VIDEO| Ja| Videodatei  
`green_shade`| Einfarbiger Chroma-Key-Farbton, der hinter dem Vordergrund angewendet wird: `broadcast_green` (#00B140), `chroma_green` (#00FF00) oder `blue_screen` (#0000FF).| COMBO| Ja| `"broadcast_green"`  
`"chroma_green"`  
`"blue_screen"`  
`Seed`| Der Seed steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 0).| INT| Ja| 0 bis 2147483647  
  
**Hinweis:** Das Eingabevideo darf eine Dauer von 60 Sekunden nicht überschreiten.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`video`| Das verarbeitete Video (MP4, H.264), bei dem der ursprüngliche Hintergrund durch den ausgewählten Chroma-Key-Farbton ersetzt wurde| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaVideoGreenScreen/de.md)

* * *

**Source fingerprint (SHA-256):** `70d2951d0adbbe7492b2bc97d04be6591b65f040ca4b414754ad6365c5db45cf`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/BriaVideoGreenScreen.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/BriaVideoGreenScreen)

[Bria Video Eraser](https://docs.comfy.org/de/built-in-nodes/BriaVideoEraser)[Bria Videohintergrund ersetzen](https://docs.comfy.org/de/built-in-nodes/BriaVideoReplaceBackground)
