---
url: https://docs.comfy.org/de/built-in-nodes/LtxApiVideoUpscale/
title: LTX Video Upscale - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:43.751009+00:00
---

# LTX Video Upscale - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LtxApiVideoUpscale/

Video

# LTX Video Upscale - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Skaliert ein Video auf 1080p, 4K oder 8K hoch, wobei Seitenverhältnis, Bildrate und Audio beibehalten werden.

Seite kopierenSeite kopieren

Skaliert ein Video auf 1080p, 4K oder 8K hoch, wobei Seitenverhältnis, Bildrate und Audio beibehalten werden.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Wertebereich  
---|---|---|---|---  
`Video`| Hochzuskalierendes Video mit einer kurzen Seite von mindestens 480 Pixeln und maximal 7680x4320 in jeder Ausrichtung. Bis zu 2401 Frames für 1080p, 601 Frames für 4K und 241 Frames für 8K.| VIDEO| Ja| -  
`Auflösung`| Ausgabegröße, so groß wie in 1920x1080, 3840x2160 oder 7680x4320 passend und für Hochformatvideos gedreht. Standard: `"4k"`.| COMBO| Ja| `"1080p"`  
`"4k"`  
`"8k"`  
`Seed`| Steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch. Standard: 42.| INT| Nein| 0 bis 4294967295  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`video`| Das hochskalierte Video, dessen Audio beibehalten wird.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LtxApiVideoUpscale/de.md)

* * *

**Source fingerprint (SHA-256):** `e9b3b760365568ab2f6572c5f4f28758d67c4f5795fc39716ed4f648aafef80e`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LtxApiVideoUpscale.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LtxApiVideoUpscale)

[LTX Video SDR zu HDR](https://docs.comfy.org/de/built-in-nodes/LtxApiVideoSdrToHdr)[VEED Audio bereinigen (im Video)](https://docs.comfy.org/de/built-in-nodes/VeedCleanVideoAudioNode)
