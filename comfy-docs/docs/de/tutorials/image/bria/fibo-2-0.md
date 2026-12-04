---
url: https://docs.comfy.org/de/tutorials/image/bria/fibo-2-0/
title: Bria FIBO 2.0 Open Weights in ComfyUI: Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:40.696719+00:00
---

# Bria FIBO 2.0 Open Weights in ComfyUI: Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/bria/fibo-2-0/

## Auf dieser Seite

Nach oben

  * Fibo 2.0 Turbo: Bildbearbeitung
  * Fibo 2.0 Dev: Bildbearbeitung
  * Modelle herunterladen
  * Lizenz



FIBO 2.0

# Bria FIBO 2.0 Open Weights in ComfyUI: Bildbearbeitung

Seite kopierenSeite kopieren

Bria FIBO 2.0 Bildbearbeitung lokal in ComfyUI mit den Open-Weight-Workflows Turbo und Dev ausführen.

Seite kopierenSeite kopieren

FIBO 2.0 ist das 8B-Bildmodell von Bria, das mit einem einzigen Satz Gewichte generiert und bearbeitet. Die Open-Weight-Version läuft lokal in ComfyUI ohne Credits, arbeitet im FLUX.2 VAE Latent-Raum und kodiert Prompts mit Qwen3-VL-4B. Zwei Vorlagen sind enthalten. **Fibo 2.0 Turbo: Image Edit** ist die destillierte Version für schnelle Richtungstests, und **Fibo 2.0 Dev: Image Edit** führt das nicht destillierte Basismodell für die sauberste Bearbeitung aus. Beide nehmen ein Referenzbild und eine einzeilige Anweisung entgegen.

  * Lokale Nutzer

  * Cloud-Nutzer




Stellen Sie sicher, dass Ihr ComfyUI aktualisiert ist.

  * [ComfyUI herunterladen](https://www.comfy.org/download)
  * [Aktualisierungsleitfaden](https://docs.comfy.org/de/installation/update_comfyui)

Die Workflows in dieser Anleitung finden Sie in den [Workflow-Vorlagen](https://docs.comfy.org/de/interface/features/template). Wenn Sie sie nicht in den Vorlagen finden, ist Ihr ComfyUI möglicherweise veraltet.Wenn beim Laden eines Workflows Nodes fehlen, kommen folgende Ursachen infrage:

  1. Sie verwenden nicht die neueste ComfyUI-Version (Nightly-Version)
  2. Einige Nodes konnten beim Start nicht importiert werden



  * [Cloud](https://cloud.comfy.org) wird nach der Veröffentlichung der stabilen ComfyUI-Version aktualisiert.

Wenn Sie also in diesem Dokument einen fehlenden Core-Node finden, kann das daran liegen, dass die neuen Core-Nodes noch nicht in der neuesten stabilen Version veröffentlicht wurden. Bitte warten Sie auf die nächste stabile Version.

## Fibo 2.0 Turbo: Bildbearbeitung

![Fibo 2.0 Turbo: Image Edit, Referenzbild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_fibo2_edit_turbo_pe-1.webp) ![Fibo 2.0 Turbo: Image Edit, Ergebnis](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_fibo2_edit_turbo_pe-2.webp)

## Run on Comfy Cloud

Führen Sie den Turbo-Bildbearbeitungs-Workflow auf Comfy Cloud aus

## Fibo 2.0 Turbo: Image Edit

Laden Sie den Workflow herunter oder suchen Sie in der Vorlagenbibliothek nach „Fibo 2.0 Turbo: Image Edit“

## auburn_afro_payphone_portrait.png

Beispielreferenzbild für den Node LoadImage

Laden Sie das Referenzbild, beschreiben Sie im `prompt` den gewünschten Endzustand des Bereichs, den Sie ändern möchten, und führen Sie den Workflow aus.

## Fibo 2.0 Dev: Bildbearbeitung

![Fibo 2.0 Dev: Bildbearbeitung, Referenzbild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_fibo2_edit_dev_pe-1.webp) ![Fibo 2.0 Dev: Bildbearbeitung, Ergebnis](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_fibo2_edit_dev_pe-2.webp)

## Auf Comfy Cloud ausführen

Führen Sie den Dev-Workflow für die Bildbearbeitung auf Comfy Cloud aus

## Fibo 2.0 Dev: Image Edit

Laden Sie den Workflow herunter oder suchen Sie in der Vorlagenbibliothek nach „Fibo 2.0 Dev: Image Edit“

## red_bowler_hat_portrait.png

Beispiel-Referenzbild für den Node LoadImage

Derselbe Graph mit den nicht destillierten Gewichten. Das Sampling dauert etwa zwölfmal so lange und liefert feinere Texturdetails. Behalten Sie den strukturierten `negative_prompt` bei, der mitgeliefert wird.

## Modelle herunterladen

Beide Vorlagen laden die int8_convrot-Dateien, den bf16-Textencoder mit 4B und den 8B-Encoder, mit dem der Prompt-Enhancer das Referenzbild liest. Die bf16-Diffusionsdateien enthalten dieselben Gewichte in voller Präzision und sind etwa doppelt so groß.

## fibo2_edit_turbo_int8_convrot.safetensors

fibo2_edit_turbo_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

## fibo2_dev_int8_convrot.safetensors

fibo2_dev_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

## fibo2_edit_turbo_bf16.safetensors

fibo2_edit_turbo_bf16.safetensors → ComfyUI/models/diffusion_models/

## fibo2_dev_bf16.safetensors

fibo2_dev_bf16.safetensors → ComfyUI/models/diffusion_models/

## qwen3vl_4b_bf16.safetensors

qwen3vl_4b_bf16.safetensors → ComfyUI/models/text_encoders/

## qwen3vl_4b_int8_convrot.safetensors

qwen3vl_4b_int8_convrot.safetensors → ComfyUI/models/text_encoders/

## qwen3vl_8b_int8_convrot.safetensors

qwen3vl_8b_int8_convrot.safetensors → ComfyUI/models/text_encoders/

## flux2-vae.safetensors

flux2-vae.safetensors → ComfyUI/models/vae/

## fibo_2.0_turbo_lora_avg_rank_270_bf16.safetensors

Optionales Turbo-LoRA, beschleunigt die Dev-Basis → ComfyUI/models/loras/

## Lizenz

Die FIBO 2.0 Gewichte werden von BRIA AI unter [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) veröffentlicht, was die nicht-kommerzielle Nutzung abdeckt. Für die kommerzielle Nutzung ist eine separate Vereinbarung mit Bria oder den gehosteten [Bria FIBO 2.0 Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/bria/fibo) erforderlich.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/bria/fibo-2-0.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/bria/fibo-2-0)

[MiniMax H3 Image](https://docs.comfy.org/de/tutorials/image/minimax/minimax-h3-image)[P-H3-Image](https://docs.comfy.org/de/tutorials/image/pruna/p-h3-image)
