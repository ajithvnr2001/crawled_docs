---
url: https://docs.comfy.org/de/built-in-nodes/SelectCLIPDevice/
title: CLIP-Ger\u00e4t ausw\u00e4hlen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:12.025668+00:00
---

# CLIP-Gerät auswählen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SelectCLIPDevice/

Multigpu

# CLIP-Gerät auswählen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Mit dem Node Select CLIP Device können Sie auswählen, auf welchem Gerät (CPU oder einer bestimmten GPU) der CLIP-Textencoder ausgeführt wird.

Seite kopierenSeite kopieren

## Überblick

Mit dem Node Select CLIP Device können Sie auswählen, auf welchem Gerät (CPU oder einer bestimmten GPU) der CLIP-Textencoder ausgeführt wird. Standardmäßig wird das Gerät vom Modell-Loader zugewiesen, Sie können diese Zuweisung jedoch überschreiben, um die CPU oder eine bestimmte GPU zu verwenden. Wenn das angeforderte Gerät auf Ihrem Rechner nicht vorhanden ist, reicht der Node den CLIP einfach unverändert durch und protokolliert eine Meldung, anstatt einen Fehler zu verursachen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`clip`| Der CLIP-Textencoder, der einem bestimmten Gerät zugewiesen werden soll.| CLIP| Ja|   
`device`| Das Gerät, auf dem der CLIP-Textencoder platziert werden soll. `"default"` stellt das vom Loader zugewiesene Gerät wieder her. `"cpu"` fixiert sowohl das Load- als auch das Offload-Gerät auf CPU. `"gpu:N"` fixiert das Load-Gerät auf die N-te verfügbare GPU (Standard: `"default"`).| COMBO| Ja| `"default"`  
`"cpu"`  
`"gpu:0"`  
`"gpu:1"`  
`"gpu:2"`  
`"gpu:3"`  
`"gpu:4"`  
`"gpu:5"`  
`"gpu:6"`  
`"gpu:7"`  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`clip`| Der CLIP-Textencoder, der dem ausgewählten Gerät zugewiesen wurde, oder das ursprüngliche CLIP, das unverändert durchgereicht wird, wenn das angeforderte Gerät nicht verfügbar ist.| CLIP  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SelectCLIPDevice/de.md)

* * *

**Source fingerprint (SHA-256):** `92af94d9f5eea27095cc008debdf7339d26888a0e2cc8bd71ae9c9ba8718eb01`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SelectCLIPDevice.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SelectCLIPDevice)

[MultiGPU cfg-Aufteilung](https://docs.comfy.org/de/built-in-nodes/MultiGPU_WorkUnits)[Modellgerät auswählen](https://docs.comfy.org/de/built-in-nodes/SelectModelDevice)
