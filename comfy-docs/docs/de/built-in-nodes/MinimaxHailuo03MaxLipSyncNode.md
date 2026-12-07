---
url: https://docs.comfy.org/de/built-in-nodes/MinimaxHailuo03MaxLipSyncNode/
title: MiniMax H3 Max Lippensynchronisation - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:49.506431+00:00
---

# MiniMax H3 Max Lippensynchronisation - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/MinimaxHailuo03MaxLipSyncNode/

Video

# MiniMax H3 Max Lippensynchronisation - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node animiert ein Standbild so, dass die Mundbewegungen einer bereitgestellten Audiospur folgen.

Seite kopierenSeite kopieren

Dieser Node animiert ein Standbild so, dass die Mundbewegungen einer bereitgestellten Audiospur folgen. Bild und Audio werden hochgeladen, der Hailuo 03 Max Lip-Sync-Job wird abgefragt, und das sprechende Video kommt in der von Ihnen gewählten Auflösung zurück. Das Ausgabevideo ist so lang wie das Audio.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Modell zur Videogenerierung.| DYNAMIC_COMBO| Ja| ”MiniMax H3 Max”  
  
### MiniMax H3 Max Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Zu animierendes Bild, mindestens 256x256 Pixel. Das Seitenverhältnis muss zwischen 0,4 und 2,5 liegen.| IMAGE| Ja| Einzelnes Bild  
`audio`| Audio für das Lip-Sync, 5 bis 899 Sekunden lang.| AUDIO| Ja| 5 bis 899 Sekunden  
`resolution`| Ausgabeauflösung (Standard: “768P”). Das Seitenverhältnis ist das unterstützte, das dem Bild am nächsten kommt.| COMBO| Ja| ”480P"  
"768P"  
"1080P"  
"2K”  
`transcription`| Das Audio transkribieren, um die Lippensynchronisation zu steuern (Standard: false).| BOOLEAN| Nein| true  
false  
`seed`| Zufälliger Seed. Dieselbe Anfrage mit demselben Seed liefert ähnliche, aber nicht garantiert identische Ergebnisse (Standard: 42).| INT| Ja| 0 bis 2147483647  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`video`| Das sprechende Video, so lang wie das eingegebene Audio.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MinimaxHailuo03MaxLipSyncNode/de.md)

* * *

**Source fingerprint (SHA-256):** `0af4166f9f3237cacc3506d6c6544c0374a330cf998f8bd2ef1f4f7162e2f9ab`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/MinimaxHailuo03MaxLipSyncNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/MinimaxHailuo03MaxLipSyncNode)

[MiniMax H3 Max Video einfügen](https://docs.comfy.org/de/built-in-nodes/MinimaxHailuo03MaxInsertVideoNode)[MiniMax H3 Max Recast](https://docs.comfy.org/de/built-in-nodes/MinimaxHailuo03MaxRecastNode)
