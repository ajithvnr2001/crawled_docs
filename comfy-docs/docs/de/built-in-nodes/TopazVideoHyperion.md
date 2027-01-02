---
url: https://docs.comfy.org/de/built-in-nodes/TopazVideoHyperion/
title: TopazVideoHyperion - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:18.956932+00:00
---

# TopazVideoHyperion - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/TopazVideoHyperion/

Topaz

# TopazVideoHyperion - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Topaz Hyperion Video HDR & Bit Depth konvertiert ein SDR-Video mit Topaz Hyperion in 10-Bit-HDR oder ein 8-Bit-Video in 10-Bit.

Seite kopierenSeite kopieren

Der Node Topaz Hyperion Video HDR & Bit Depth konvertiert ein SDR-Video mit Topaz Hyperion in 10-Bit-HDR oder ein 8-Bit-Video in 10-Bit. Auflösung und Bildrate bleiben unverändert.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`video`| Das zu konvertierende Eingabevideo. Bis zu 9000 Frames.| VIDEO| Ja| -  
`model`| Der Hyperion-Konvertierungsmodus. `"Hyperion 3 HDR"` konvertiert SDR-Video in 10-Bit-HDR (PQ, BT.2020); `"Hyperion 3 Bit-Depth"` konvertiert 8-Bit-Video in 10-Bit und belässt es als SDR.| DYNAMIC_COMBO| Ja| `"Hyperion 3 HDR"`  
`"Hyperion 3 Bit-Depth"`  
  
### Hyperion 3 Bit-Depth Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`banding_removal`| Stärke der Banding-Entfernung (Standard: 0.5).| FLOAT| Ja| 0.0 bis 1.0 (Schritt: 0.01)  
`noise_removal`| Stärke der Rauschunterdrückung (Standard: 0.0).| FLOAT| Ja| 0.0 bis 1.0 (Schritt: 0.01)  
`compression_removal`| Stärke der Entfernung von Kompressionsartefakten (Standard: 0.5).| FLOAT| Ja| 0.0 bis 1.0 (Schritt: 0.01)  
  
**Wichtige Einschränkungen:**

  * `"Hyperion 3 HDR"` benötigt eine SDR-Eingabe: Ein HDR- oder HDR-PQ-Video führt zu einem Fehler. Außerdem sind mindestens 10 Frames erforderlich.
  * Das Eingabevideo darf höchstens 9000 Frames haben.



## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`video`| Das konvertierte Video.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TopazVideoHyperion/de.md)

* * *

**Source fingerprint (SHA-256):** `463929747a4821c1f120181949abba798d03c9fdffeb2c3b5b310f9831a7dd29`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/TopazVideoHyperion.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/TopazVideoHyperion)

[TopazVideoEnhanceV3](https://docs.comfy.org/de/built-in-nodes/TopazVideoEnhanceV3)[Google Veo 3 Erstes und letztes Frame zu Video](https://docs.comfy.org/de/built-in-nodes/Veo3FirstLastFrameNode)
