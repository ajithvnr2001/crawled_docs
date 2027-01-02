---
url: https://docs.comfy.org/de/built-in-nodes/PrunaLipsyncNode/
title: PrunaLipsyncNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:18.786343+00:00
---

# PrunaLipsyncNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/PrunaLipsyncNode/

Pruna

# PrunaLipsyncNode - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Synchronisieren Sie die Lippen einer Person in einem Video mit neuer Sprache mithilfe von Pruna P-Video-2 Pro Lipsync.

Seite kopierenSeite kopieren

Synchronisieren Sie die Lippen einer Person in einem Video mit neuer Sprache mithilfe von Pruna P-Video-2 Pro Lipsync. Die Sprache wird zum Soundtrack, und die Ausgabe wird mit 24 fps gerendert.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`video`| Video mit einem sichtbaren Gesicht, mindestens 1 Sekunde lang und bis zu 200 MB als H.264 MP4. Bei mehreren Gesichtern wird nur eines synchronisiert. Die Ausgabe hat höchstens 1080p.| VIDEO| Ja| Mindestens 1 Sekunde; bis zu 200 MB als H.264 MP4  
`audio`| Neue Sprachaufnahme, mindestens 1 Sekunde lang. Die Ausgabe ist so lang wie das kürzere von Video und Audio; mindestens eines von beiden muss 60 Sekunden oder kürzer sein.| AUDIO| Ja| Mindestens 1 Sekunde  
`seed`| Seed für die Generierung (Standard: 42). Derselbe Seed wiederholt das Ergebnis.| INT| Ja| 0 bis 2147483647  
Schritt: 1  
  
**Hinweise:**

  * Das Video benötigt ein sichtbares Gesicht und muss mindestens 1 Sekunde lang sein; das Audio muss mindestens 1 Sekunde lang sein.
  * Die Ausgabe ist so lang wie das kürzere von Video und Audio. Daher muss mindestens eines von beiden 60 Sekunden oder kürzer sein, sonst gibt der Node einen Fehler aus.
  * Das Video darf höchstens 200 MB als H.264 MP4 groß sein, und die Ausgabe hat höchstens 1080p.



## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`video`| Das Video mit der lippensynchronisierten neuen Sprache.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PrunaLipsyncNode/de.md)

* * *

**Source fingerprint (SHA-256):** `1869a471b1e7bff76e47850f73831b6e14c1f08c4ddcac5665d834d381040734`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/PrunaLipsyncNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/PrunaLipsyncNode)

[Pruna P-Video-2 Bild zu Video](https://docs.comfy.org/de/built-in-nodes/PrunaImageToVideoNode)[PrunaReplaceNode](https://docs.comfy.org/de/built-in-nodes/PrunaReplaceNode)
