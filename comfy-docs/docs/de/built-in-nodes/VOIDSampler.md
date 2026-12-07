---
url: https://docs.comfy.org/de/built-in-nodes/VOIDSampler/
title: VOIDSampler - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:24.958775+00:00
---

# VOIDSampler - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/VOIDSampler/

Samplers

# VOIDSampler - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

VOIDSampler ist ein spezialisierter DDIM-Sampler, der für VOID-Inpainting-Modelle entwickelt wurde.

Seite kopierenSeite kopieren

VOIDSampler ist ein spezialisierter DDIM-Sampler, der für VOID-Inpainting-Modelle entwickelt wurde. Er reproduziert den exakten Denoising-Prozess, mit dem VOID trainiert wurde, und überspringt die Rauschskalierung, die standardmäßige KSampler anwenden. Verwenden Sie diesen Node zusammen mit SamplerCustom oder SamplerCustomAdvanced, kombiniert mit RandomNoise oder VOIDWarpedNoiseSource.

## Eingaben

Dieser Node hat keine konfigurierbaren Eingabeparameter. Er ist ein eigenständiger Sampler, der einen festen DDIM-Sampling-Algorithmus anwendet.

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
 _Keine Eingaben_|  Dieser Node akzeptiert keine Eingabeparameter.| -| -| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`SAMPLER`| Ein Sampler-Objekt, das den VOID-DDIM-Algorithmus implementiert und bereit ist, mit SamplerCustom- oder SamplerCustomAdvanced-Nodes verbunden zu werden.| SAMPLER  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VOIDSampler/de.md)

* * *

**Source fingerprint (SHA-256):** `b8bb6d3d7220cca4a6dd252efe9c92953b1c5c67c14365e5e0583bc9bdb133be`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/VOIDSampler.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/VOIDSampler)

[SamplerSEEDS2](https://docs.comfy.org/de/built-in-nodes/SamplerSEEDS2)[AlignYourStepsScheduler](https://docs.comfy.org/de/built-in-nodes/AlignYourStepsScheduler)
