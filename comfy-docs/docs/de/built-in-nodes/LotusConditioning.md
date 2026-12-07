---
url: https://docs.comfy.org/de/built-in-nodes/LotusConditioning/
title: LotusConditioning - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:43.288135+00:00
---

# LotusConditioning - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LotusConditioning/

Lotus

# LotusConditioning - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node LotusConditioning stellt feste, vorab berechnete Conditioning-Embeddings für das Lotus-Modell bereit.

Seite kopierenSeite kopieren

Der Node LotusConditioning stellt feste, vorab berechnete Conditioning-Embeddings für das Lotus-Modell bereit. Da Lotus einen eingefrorenen Encoder mit Null-Conditioning verwendet, fügt der Node die resultierenden Prompt-Embeddings direkt ein, anstatt Inferenz auszuführen oder große Tensor-Dateien zu laden, sodass sich seine Ausgabe nie ändert. Das zurückgegebene Conditioning kann direkt in eine Generierungspipeline eingesetzt werden, die Lotus-kompatibles Conditioning erwartet.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
 _Keine Eingaben_|  Dieser Node akzeptiert keine Eingabeparameter.| -| -| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`conditioning`| Die vorab berechneten Conditioning-Embeddings für das Lotus-Modell. Zurückgegeben als Conditioning-Liste, die die festen Prompt-Embeddings zusammen mit einem leeren Dictionary enthält.| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LotusConditioning/de.md)

* * *

**Source fingerprint (SHA-256):** `1fcb6530850341253c8acb47b2f26ee79d93f51eca84bef03a1fa5de33d6bc8d`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LotusConditioning.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LotusConditioning)

[Kandinsky5ImageToVideo](https://docs.comfy.org/de/built-in-nodes/Kandinsky5ImageToVideo)[IC-LoRA-Parameter abrufen](https://docs.comfy.org/de/built-in-nodes/GetICLoRAParameters)
