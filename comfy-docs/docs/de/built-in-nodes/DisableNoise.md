---
url: https://docs.comfy.org/de/built-in-nodes/DisableNoise/
title: Rauschen deaktivieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:13.774150+00:00
---

# Rauschen deaktivieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/DisableNoise/

Noise

# Rauschen deaktivieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node stellt eine leere Rauschkonfiguration bereit, die die Rauschgenerierung während des Samplings deaktiviert.

Seite kopierenSeite kopieren

Dieser Node stellt eine leere Rauschkonfiguration bereit, die die Rauschgenerierung während des Samplings deaktiviert. Er gibt ein spezielles Noise-Objekt aus, das keine Rauschdaten enthält, sodass jeder damit verbundene Node rauschbezogene Operationen überspringt. Er ist außerdem unter dem Alias „zero noise“ auffindbar.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
 _Keine Eingabeparameter_|  Dieser Node benötigt keine Eingabeparameter.| -| -| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`NOISE`| Gibt eine leere Rauschkonfiguration zurück, die verwendet werden kann, um die Rauschgenerierung in Sampling-Prozessen zu deaktivieren.| NOISE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DisableNoise/de.md)

* * *

**Source fingerprint (SHA-256):** `b9edcda655dab3196233b6c66fdb41eb0585b153616b793016d532992b922934`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/DisableNoise.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/DisableNoise)

[AddNoise](https://docs.comfy.org/de/built-in-nodes/AddNoise)[RandomNoise](https://docs.comfy.org/de/built-in-nodes/RandomNoise)
