---
url: https://docs.comfy.org/de/built-in-nodes/KlingLipSyncAudioToVideoNode/
title: Kling Lip-Sync-Video mit Audio - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:34.495969+00:00
---

# Kling Lip-Sync-Video mit Audio - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/KlingLipSyncAudioToVideoNode/

Kling

# Kling Lip-Sync-Video mit Audio - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Kling Lip Sync Audio to Video Node synchronisiert Mundbewegungen in einer Videodatei, damit sie zum Audioinhalt einer Audiodatei passen.

Seite kopierenSeite kopieren

Kling Lip Sync Audio to Video Node synchronisiert Mundbewegungen in einer Videodatei, damit sie zum Audioinhalt einer Audiodatei passen. Dieser Node analysiert die Stimm-/Sprachmuster im Audio und passt die Gesichtsbewegungen im Video an, um eine realistische Lippensynchronisation zu erzeugen. Der Prozess erfordert sowohl ein Video, das ein deutlich erkennbares Gesicht enthält, als auch eine Audiodatei mit klar unterscheidbaren Stimmen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`video`| Die Videodatei, die ein Gesicht enthält, das lippensynchronisiert werden soll| VIDEO| Ja| -  
`audio`| Die Audiodatei, die Stimmen enthält, die mit dem Video synchronisiert werden sollen| AUDIO| Ja| -  
`voice_language`| Die Sprache der Stimme in der Audiodatei (Standard: “en”)| COMBO| Ja| `"en"`  
`"zh"`  
`"es"`  
`"fr"`  
`"de"`  
`"it"`  
`"pt"`  
`"pl"`  
`"tr"`  
`"ru"`  
`"nl"`  
`"cs"`  
`"ar"`  
`"ja"`  
`"hu"`  
`"ko"`  
  
**Wichtige Einschränkungen:**

  * Die Audiodatei sollte nicht größer als 5 MB sein
  * Die Videodatei sollte nicht größer als 100 MB sein
  * Die Videoabmessungen sollten in Höhe/Breite zwischen 720 px und 1920 px liegen
  * Die Videodauer sollte zwischen 2 Sekunden und 10 Sekunden liegen
  * Das Audio muss klar unterscheidbare Stimmen enthalten
  * Das Video muss ein deutlich erkennbares Gesicht enthalten



## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`output`| Das verarbeitete Video mit lippensynchronisierten Mundbewegungen| VIDEO  
`video_id`| Der eindeutige Bezeichner für das verarbeitete Video| STRING  
`duration`| Die Dauer des verarbeiteten Videos| STRING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/KlingLipSyncAudioToVideoNode/de.md)

* * *

**Source fingerprint (SHA-256):** `2f88af3191ac4f9c5c9fa1aaa5b744a12620b66e55a1fe0ab16b8b3b61110128`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/KlingLipSyncAudioToVideoNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/KlingLipSyncAudioToVideoNode)

[Kling 2.6 Bild (erstes Frame) zu Video mit Audio](https://docs.comfy.org/de/built-in-nodes/KlingImageToVideoWithAudio)[Kling Lip-Sync-Video mit Text](https://docs.comfy.org/de/built-in-nodes/KlingLipSyncTextToVideoNode)
