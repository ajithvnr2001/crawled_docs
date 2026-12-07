---
url: https://docs.comfy.org/de/built-in-nodes/RelayVSRConditioning/
title: RelayVSRConditioning - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:03.700022+00:00
---

# RelayVSRConditioning - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RelayVSRConditioning/

Conditioning

# RelayVSRConditioning - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

RelayVSR Conditioning bereitet das Conditioning und das leere Latent für ein RelayVSR-Video-Upscale vor.

Seite kopierenSeite kopieren

RelayVSR Conditioning bereitet das Conditioning und das leere Latent für ein RelayVSR-Video-Upscale vor. RelayVSR führt sein Ein-Schritt-Wan-2.2-Modell nur auf jedem 15. Frame des Clips sowie auf dem letzten aus, sodass das ausgegebene Latent nur diese Keyframes enthält. VSR Decode füllt anschließend die Frames dazwischen auf.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Das RelayVSR-Diffusionsmodell, geladen mit Load Model: `relayvsr_x2_lightx2v_int8_convrot.safetensors` oder `relayvsr_x4_int8_convrot.safetensors`.| MODEL| Ja| N/A  
`Bilder`| Das Video mit niedriger Qualität in seiner nativen Auflösung. Der Upscale-Faktor des Modells bestimmt, wie groß das Ergebnis wird.| IMAGE| Ja| N/A  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`positive`| Conditioning, das die ausgewählten Keyframes als Orientierungshilfe in niedriger Qualität enthält.| CONDITIONING  
`latent`| Leeres Latent mit einem Frame pro Keyframe, bereit für den Sampler.| LATENT  
  
## Verwendung

Verbinden Sie `positive` mit dem positiven Eingang des Samplers und samplen Sie dann das `latent` mit einem Schritt bei CFG 1: Es gibt weder einen Prompt noch einen Textencoder im Graphen. Führen Sie die Ausgabe des Samplers, dieselben `images` und eine RelayVSR Flash VAE in VSR Decode ein und achten Sie auf die passende Paarung: das x2-Modell mit dem x2-Decoder, das x4-Modell mit dem x4-Decoder. Es werden nur Keyframes gesampelt, daher wird aus einem Clip mit 150 Frames ein Latent mit 11 Frames. Der Sampler arbeitet nur an einem kleinen Bruchteil des Videos, und VSR Decode stellt den Rest wieder her.

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RelayVSRConditioning/de.md)

* * *

**Source fingerprint (SHA-256):** `fd1a86262240430e4f2a811c2c9d8d62f0b6cdfccb26d5285e36d0d6de3b186f`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RelayVSRConditioning.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RelayVSRConditioning)

[p-h3-image Conditioning](https://docs.comfy.org/de/built-in-nodes/PH3ImageConditioning)[EmptyAceStep1.5LatentAudio](https://docs.comfy.org/de/built-in-nodes/EmptyAceStep1.5LatentAudio)
