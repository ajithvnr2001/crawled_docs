---
url: https://docs.comfy.org/de/built-in-nodes/unCLIPConditioning/
title: unCLIPConditioning - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:32.540725+00:00
---

# unCLIPConditioning - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/unCLIPConditioning/

Conditioning

# unCLIPConditioning - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ist darauf ausgelegt, CLIP-Vision-Ausgaben in den Konditionierungsprozess zu integrieren und den Einfluss dieser Ausgaben anhand angegebener

Seite kopierenSeite kopieren

Dieser Node ist darauf ausgelegt, CLIP-Vision-Ausgaben in den Konditionierungsprozess zu integrieren und den Einfluss dieser Ausgaben anhand angegebener Stärke- und Rausch-Augmentierungsparameter anzupassen. Er reichert die Konditionierung mit visuellem Kontext an und verbessert so den Generierungsprozess.

## Eingaben

Parameter| Beschreibung| Comfy dtype  
---|---|---  
`Konditionierung`| Die Basiskonditionierungsdaten, zu denen die CLIP-Vision-Ausgaben hinzugefügt werden und die als Grundlage für weitere Änderungen dienen.| `CONDITIONING`  
`clip-Vision-Ausgabe`| Die Ausgabe eines CLIP-Vision-Modells, die visuellen Kontext bereitstellt, der in die Konditionierung integriert wird.| `CLIP_VISION_OUTPUT`  
`Stärke`| Bestimmt die Intensität des Einflusses der CLIP-Vision-Ausgabe auf die Konditionierung.| `FLOAT`  
`Rauscherweiterung`| Gibt den Grad der Rausch-Augmentierung an, der auf die CLIP-Vision-Ausgabe angewendet wird, bevor sie in die Konditionierung integriert wird.| `FLOAT`  
  
## Ausgaben

Parameter| Beschreibung| Comfy dtype  
---|---|---  
`conditioning`| Die angereicherten Konditionierungsdaten, die nun integrierte CLIP-Vision-Ausgaben mit angewendeter Stärke und Rausch-Augmentierung enthalten.| `CONDITIONING`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/unCLIPConditioning/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/unCLIPConditioning.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/unCLIPConditioning)

[T5-Tokenizer-Optionen](https://docs.comfy.org/de/built-in-nodes/T5TokenizerOptions)[MOSS-Image Farb-/Tiefenkontrolle](https://docs.comfy.org/de/built-in-nodes/MOSSImageControl)
