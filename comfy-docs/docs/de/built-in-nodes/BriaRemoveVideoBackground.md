---
url: https://docs.comfy.org/de/built-in-nodes/BriaRemoveVideoBackground/
title: Bria Videohintergrund entfernen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:01.328329+00:00
---

# Bria Videohintergrund entfernen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/BriaRemoveVideoBackground/

Bria

# Bria Videohintergrund entfernen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node entfernt den Hintergrund aus einem Video mithilfe des Bria AI-Dienstes.

Seite kopierenSeite kopieren

Dieser Node entfernt den Hintergrund aus einem Video mithilfe des Bria AI-Dienstes. Er verarbeitet das Eingabevideo und ersetzt den ursprünglichen Hintergrund durch eine Volltonfarbe Ihrer Wahl. Der Vorgang wird über eine externe API ausgeführt, und das Ergebnis wird als neue Videodatei zurückgegeben.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Video`| Die Eingabevideodatei, aus der der Hintergrund entfernt wird.| VIDEO| Ja| N/A  
`background_color`| Hintergrundfarbe für das Ausgabevideo.| COMBO| Ja| `"Black"`  
`"White"`  
`"Gray"`  
`"Red"`  
`"Green"`  
`"Blue"`  
`"Yellow"`  
`"Cyan"`  
`"Magenta"`  
`"Orange"`  
`Seed`| Der Seed steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. (Standard: 0)| INT| Ja| 0 bis 2147483647  
  
**Hinweis:** Das Eingabevideo darf eine Dauer von höchstens 60 Sekunden haben. Die Ergebnisse sind auch dann nicht deterministisch, wenn der Seed-Wert unverändert bleibt.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`output`| Die verarbeitete Videodatei, bei der der Hintergrund entfernt und durch die ausgewählte Farbe ersetzt wurde, codiert als MP4 mit H.264-Codec.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/BriaRemoveVideoBackground/de.md)

* * *

**Source fingerprint (SHA-256):** `dbd6b7393f893be5a40322fc96b90bb3d5f1818bdda7b8109b28f48baac44d59`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/BriaRemoveVideoBackground.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/BriaRemoveVideoBackground)

[Flux Video Upscale (Legacy)](https://docs.comfy.org/de/built-in-nodes/FluxVideoUpscaleNode)[Bria Videohintergrund entfernen (transparent)](https://docs.comfy.org/de/built-in-nodes/BriaTransparentVideoBackground)
