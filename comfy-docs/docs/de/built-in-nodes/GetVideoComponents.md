---
url: https://docs.comfy.org/de/built-in-nodes/GetVideoComponents/
title: Videokomponenten abrufen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:23.801667+00:00
---

# Videokomponenten abrufen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/GetVideoComponents/

Video

# Videokomponenten abrufen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node „Get Video Components“ extrahiert alle wesentlichen Elemente aus einer Videodatei.

Seite kopierenSeite kopieren

Der Node „Get Video Components“ extrahiert alle wesentlichen Elemente aus einer Videodatei. Er trennt das Video in einzelne Frames auf, extrahiert die Audiospur und liefert die Bildrate, Bittiefe und den Farbraum des Videos. Dadurch können Sie jede Komponente unabhängig für die weitere Verarbeitung oder Analyse nutzen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`video`| Das Video, aus dem die Komponenten extrahiert werden sollen.| VIDEO| Ja| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`images`| Die einzelnen Frames, die als separate Bilder aus dem Video extrahiert wurden.| IMAGE  
`audio`| Die aus dem Video extrahierte Audiospur.| AUDIO  
`fps`| Die Bildrate des Videos in Bildern pro Sekunde.| FLOAT  
`bit_depth`| Die Bittiefe des Videos.| COMBO  
`color_space`| Der Farbraum des Videos.| COMBO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetVideoComponents/de.md)

* * *

**Source fingerprint (SHA-256):** `b57dbf1120105885d17361f07ec96c078aac9ae9a84beb63319885df679e4f81`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/GetVideoComponents.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/GetVideoComponents)

[Frame-Interpolationsmodell ausführen](https://docs.comfy.org/de/built-in-nodes/FrameInterpolate)[Video laden](https://docs.comfy.org/de/built-in-nodes/LoadVideo)
