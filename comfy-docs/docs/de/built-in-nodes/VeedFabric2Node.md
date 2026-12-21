---
url: https://docs.comfy.org/de/built-in-nodes/VeedFabric2Node/
title: VEED Fabric 2.0 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:28.018053+00:00
---

# VEED Fabric 2.0 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/VeedFabric2Node/

Video

# VEED Fabric 2.0 - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Verwandelt ein Standbild und eine Sprachspur mit VEED Fabric 2.0 in ein sprechendes Video mit Lippensynchronisation.

Seite kopierenSeite kopieren

Verwandelt ein Standbild und eine Sprachspur mit VEED Fabric 2.0 in ein sprechendes Video mit Lippensynchronisation. Ausgelegt auf lange Takes von bis zu 5 Minuten; das Video ist so lang wie die Audiodatei.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Bild mit einem deutlich sichtbaren Gesicht. Das Video hat das Seitenverhältnis 16:9, 9:16, 1:1 oder liegt nahe an 3:2 bzw. 2:3; das Bild wird auf das nächstgelegene dieser Seitenverhältnisse zugeschnitten.| IMAGE| Ja| -  
`audio`| Sprache für die Lippensynchronisation, 1 bis 300 Sekunden. Legt die Videolänge fest.| AUDIO| Ja| 1 bis 300 Sekunden  
`resolution`| Ausgabauflösung. Standard: `"1080p"`.| COMBO| Ja| `"720p"`  
`"1080p"`  
`"2k"`  
`seed`| Der Seed steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nichtdeterministisch. Standard: 42.| INT| Ja| 0 bis 2147483647  
  
**Einschränkungen und Verhalten:**

  * Die Sprachspur muss zwischen 1 und 300 Sekunden lang sein; das Video ist so lang wie die Audiodatei.
  * Das Bild wird auf das nächstgelegene unterstützte Seitenverhältnis zugeschnitten: 16:9, 9:16, 1:1, 3:2 oder 2:3.



## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`VIDEO`| Das sprechende Video: Das Eingabebild wird animiert, um zur Sprachspur zu passen.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VeedFabric2Node/de.md)

* * *

**Source fingerprint (SHA-256):** `47a63f668e3a532db689874bd6e6b60c8ce62043cafdc5c77dff67d83faf509c`

Zuletzt geändert am 21. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/VeedFabric2Node.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/VeedFabric2Node)

[Recast Pro](https://docs.comfy.org/de/built-in-nodes/RecastProNode)[Viggle Remake](https://docs.comfy.org/de/built-in-nodes/ViggleRemakeNode)
