---
url: https://docs.comfy.org/de/tutorials/video/ltx/ltx-2-5-dfr/
title: LTX-2.5 DFR in ComfyUI: Bild zu Video mit Audio - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:55.515636+00:00
---

# LTX-2.5 DFR in ComfyUI: Bild zu Video mit Audio - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/ltx/ltx-2-5-dfr/

## Auf dieser Seite

Nach oben

  * Die drei Stufen
    * Rauschen im Refine-Durchlauf
    * Dunkle oder kontrastarme Clips
  * Modelle herunterladen
  * Speicherort der Modelle
  * Workflow-Steuerung
  * Prompting-Tipps



LTX

# LTX-2.5 DFR in ComfyUI: Bild zu Video mit Audio

Seite kopierenSeite kopieren

Der LTX-2.5-DFR-Workflow in ComfyUI: eine dreistufige Diffusion-Fidelity-Rendering-Pipeline, die aus einem Bild Video mit synchronem Audio erzeugt.

Seite kopierenSeite kopieren

Generieren Sie ein Video mit synchronisiertem Audio aus einem einzigen Bild über den Diffusion-Fidelity-Rendering-Pfad von LTX-2.5. DFR ist das Rezept für Produktionsqualität: ein destillierter Transformer, kombiniert mit einem detaillierenden IC-LoRA, wobei die Keyframes innerhalb des Clips generiert und von den späteren Durchläufen als Orientierung wiederverwendet werden. Aktivieren Sie `Switch to T2V`, um dieselbe Pipeline allein aus Text auszuführen. Die anderen LTX-2.5-Workflows finden Sie in der [LTX-2.5-Übersicht](https://docs.comfy.org/de/tutorials/video/ltx/ltx-2-5).

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „LTX-2.5 DFR“ suchen

## Eingabebild: office_garden_169_outpaint.png

Laden Sie das Standard-Eingabebild herunter oder verwenden Sie Ihr eigenes Bild.

## Die drei Stufen

Stufe| Läuft bei| Schritte| Was sie macht  
---|---|---|---  
1\. Generieren| halber Ausgabegröße| 8| Entrauscht das Video mit einem Detailing-Keyframe pro Sekunde und das Audio gemeinsam in einem Durchgang  
2\. Räumlich x2| der Ausgabegröße| 3| Führt ein Upsampling des Latents aus Stufe 1 durch und sampelt es mit dem pixel-spatial Detailing-IC-LoRA erneut, wobei das Latent mit halber Auflösung als Referenz dient  
3\. Zeitlich x2| 241 Frames bei 48 fps| 4| Verdoppelt die Bildrate über dieselbe Dauer, wobei die Keyframes aus Stufe 2 als Leitlinien angeheftet sind  
  
Jede Stufe sampelt mit dem Sampler `euler`, `cfg` 1.0 und einem festen `ManualSigmas`-Zeitplan. Der Checkpoint ist destilliert, daher sind die Schrittzahlen und die Zeitpläne Teil des Rezepts: Wenn Sie sie ändern, ändert sich das Aussehen des Ergebnisses. Die dritte Stufe ist optional und die langsamste der drei: Sie sampelt 241 Frames in 4 Schritten, verglichen mit 121 Frames in 3 Schritten in Stufe 2. Lassen Sie `Run 3rd stage - Temporal Upscale` ausgeschaltet, während Sie an Prompt und Seed arbeiten, und schalten Sie sie für den finalen Render ein; wenn Sie sie überspringen, erhalten Sie einen Clip mit der Bildrate aus Stufe 2. Audio wird von Stufe 1 durch die gesamte Pipeline mitgeführt, sodass sich der Ton nicht ändert, wenn der zeitliche Durchlauf läuft.

### Rauschen im Refine-Durchlauf

Die Stufen 2 und 3 sampeln ein Latent erneut, das die Aufnahme bereits enthält, daher benötigen sie nur wenig zusätzliches Rauschen. Wenn Sie den ersten Wert in der `ManualSigmas`-Liste eines Durchlaufs erhöhen, wird mehr Rauschen in das Latent zurückgeführt, und dieses Rauschen zeigt sich als Ghosting und duplizierte Objekte statt als Detail. Wenn Sie ihn verringern, bleibt mehr von der Bewegung aus Stufe 1 erhalten.

### Dunkle oder kontrastarme Clips

Stufe 3 ruckelt und erzeugt Ghosting bei dunklem, kontrastarmem Filmmaterial. Der Durchlauf wird mit der doppelten Bildrate des Clips konditioniert, damit seine verdoppelten Frames weiterhin die tatsächliche Dauer des Clips abdecken; wenn Sie diese Rate verringern, um das Ruckeln zu stoppen, gerät die zeitliche Abstimmung des Videos gegenüber dem Audio aus dem Takt. Überspringen Sie den Durchlauf bei solchen Clips stattdessen.

## Modelle herunterladen

Der DFR-Workflow lädt den Textencoder in voller Präzision und ergänzt das Detailing-IC-LoRA sowie den temporalen Upscaler. Sein Modellset unterscheidet sich daher von dem der anderen LTX-2.5-Workflows.

## Diffusion Model: ltx-2.5-22b-distilled-transformer-comfy-int8-convrot

In `ComfyUI/models/diffusion_models/` ablegen

## Text Encoder: gemma4-12b-with-proj-ltx-2.5-bf16

In `ComfyUI/models/text_encoders/` ablegen

## Text Encoder: gemma4_e2b_it_bf16

Optional: wird nur benötigt, wenn der Prompt-Enhancer aktiviert ist. In `ComfyUI/models/text_encoders/` ablegen

## LoRA: ltx-2.5-22b-ic-lora-pixel-spatial-upscaler-x2-1.0

In `ComfyUI/models/loras/` ablegen

## Upscaler: ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0

In `ComfyUI/models/latent_upscale_models/` ablegen

## Upscaler: ltx-2.5-latent-temporal-upscaler-x2-bf16-1.0

In `ComfyUI/models/latent_upscale_models/` ablegen

## VAE: ltx-2.5-video-vae-bf16

In `ComfyUI/models/vae/` ablegen

## VAE: ltx-2.5-audio-vae-bf16

In `ComfyUI/models/vae/` ablegen

## Speicherort der Modelle
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   ├── gemma4-12b-with-proj-ltx-2.5-bf16.safetensors
    │   │   └── gemma4_e2b_it_bf16.safetensors (optional)
    │   ├── 📂 loras/
    │   │   └── ltx-2.5-22b-ic-lora-pixel-spatial-upscaler-x2-1.0.safetensors
    │   ├── 📂 vae/
    │   │   ├── ltx-2.5-video-vae-bf16.safetensors
    │   │   └── ltx-2.5-audio-vae-bf16.safetensors
    │   └── 📂 latent_upscale_models/
    │       ├── ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors
    │       └── ltx-2.5-latent-temporal-upscaler-x2-bf16-1.0.safetensors
    

## Workflow-Steuerung

  * `Start image (I2V)`: das erste Einzelbild. Es wird ignoriert, solange `Switch to T2V` aktiviert ist
  * `Output size (aspect / megapixels)`: das Ziel-Seitenverhältnis und das Pixelbudget, gerundet auf Vielfache von 32. Stufe 1 läuft mit der Hälfte dieser Größe
  * `Switch to T2V`: die Pipeline nur aus Text ausführen, ohne Startbild
  * `Float (fps)` und `Float (Duration)`: standardmäßig 24 fps für 5 Sekunden, das entspricht 121 Frames
  * `noise_seed`: der Seed des Samplers. Ändern Sie ihn, um eine andere Variante desselben Prompts zu erhalten
  * `Enable Prompt Enhancer`: den Prompt vor dem Sampling mit dem kleinen Gemma 4 Encoder umschreiben und erweitern
  * `Enable Tiled Decode`: das VAE gekachelt dekodieren, um den VRAM-Verbrauch zu senken, bei einem kleinen Verlust an Feindetails



## Prompting-Tipps

  1. **Für eine durchgehende Einstellung schreiben** : DFR baut den Clip um generierte Keyframes herum auf. Beschreiben Sie deshalb eine Szene, die sich in einem einzigen Take entfaltet, und keine Abfolge von Schnitten.
  2. **Audio im selben Durchlauf** : Setzen Sie gesprochene Zeilen in Anführungszeichen und beschreiben Sie Atmosphäre und Effekte; das Modell erzeugt das Audio zusammen mit dem Video.
  3. **Kamerabewegungen ruhig halten** : Schnelle Bewegungen über verrauschte Texturen und glatte Verläufe sind die Stellen, an denen die Pipeline am ehesten Boiling oder Banding zeigt.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/ltx/ltx-2-5-dfr.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/ltx/ltx-2-5-dfr)

[Pika H3 Flex](https://docs.comfy.org/de/tutorials/video/pika/pika-h3-flex)[LTX-2.5](https://docs.comfy.org/de/tutorials/video/ltx/ltx-2-5)
