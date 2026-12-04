---
url: https://docs.comfy.org/de/tutorials/3d/ultratex/
title: UltraTex in ComfyUI: Ein 3D-Modell aus einem Bild texturieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:38.694782+00:00
---

# UltraTex in ComfyUI: Ein 3D-Modell aus einem Bild texturieren - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/3d/ultratex/

## Auf dieser Seite

Nach oben

  * 3D-Modell texturieren
  * Was zu ändern ist
  * Bevor Sie starten
  * Modelle herunterladen



3D

# UltraTex in ComfyUI: Ein 3D-Modell aus einem Bild texturieren

Seite kopierenSeite kopieren

Ungetexturiertes 3D-Mesh in ComfyUI mit UltraTex auf FLUX.2 Klein 9B texturieren: Normalansichten rendern, Albedo und Metallic/Roughness malen, PBR-GLB backen.

Seite kopierenSeite kopieren

**UltraTex** texturiert ein 3D-Mesh anhand eines einzelnen Referenzbildes. Es ist ein 2K-Multi-View-Texturierungsframework von der SIGGRAPH Asia 2026, und in ComfyUI läuft es auf dem Backbone FLUX.2 Klein base 9B: Die UltraTex LoRAs malen dieses Modell zu einem Texturgenerator um, und der UltraTex VAE hält die gerenderten Ansichten sauber. Richten Sie es auf ein untexturiertes Mesh plus ein Bild davon, wie das Objekt aussehen soll. Der Workflow rendert das Mesh aus sechs World-Normal-Ansichten, malt Albedo in einem Durchgang und Metallic/Roughness in einem weiteren, backt beides auf die UVs des Mesh und speichert eine PBR-GLB zusammen mit den PNG-Maps. Er benötigt ComfyUI **0.46.0+** und das Vorlagenpaket **0.11.115+**.

## 3D-Modell texturieren

Laden Sie Ihr Mesh in **Load 3D (Advanced)** und das Referenzbild in **Load Image** , und führen Sie anschließend den Workflow aus. Die Vorlage enthält ein Mesh einer Froschstatuette sowie die bemalte Version davon, sodass sie direkt nach dem Herunterladen ausgeführt werden kann. ![UltraTex texturiert ein Mesh einer Froschstatuette anhand eines Referenzbilds](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_ultratex_texture_3d_model-1.webp)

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

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „UltraTex: Texture a 3D Model“

**Eingabematerialien**

## sir_frog.obj

Das zu texturierende Mesh, geöffnet in Load 3D (Advanced)

## sir_frog.png

Die Referenz: So soll das Objekt aussehen

## Was zu ändern ist

  * **Load 3D (Advanced)** : Ihr Mesh und die Kamera, aus der die Vorderansicht aufgenommen wird. Der Bake verwendet dasselbe Kamera-Rig erneut.
  * **Load Image** : die Referenz aus Sicht der vorderen Kamera, da sie auf der Vorderansicht landet. Behalten Sie jeweils ein Objekt in einer Ausrichtung.
  * **Rendered Mesh Resolution** (1024) legt die Größe der Renderings und des Latents fest. **Texture Resolution** (4096) legt die Größe der gebackenen Maps fest.
  * **Albedo pass** läuft mit 4 Schritten bei Seed 1. **Metallic/roughness pass** läuft mit 8 Schritten bei Seed 4.
  * **Camera orbit** ist auf vier Seitenansichten plus Oben und Unten angeheftet, insgesamt sechs Ansichten. UltraTex-Konditionierung akzeptiert nur diesen Satz von sechs Ansichten oder die vier Seitenansichten allein, daher benötigt ein reduzierter Orbit eine passende Latent-Batch-Größe von 4.



## Bevor Sie starten

  * Das Mesh muss bereits UVs besitzen. Der Bake-Schritt und der Schritt zum Anwenden verwenden sie erneut; es gibt keinen Unwrap-Schritt.
  * Seeds ändern nur die Oberflächendetails. Die Silhouette stammt immer vom Mesh.
  * `fill_unseen` erweitert Farbe in Texel hinein, die keine Ansicht erfasst hat. Deaktivieren Sie es, um in diesen Bereichen die eigene Textur des Meshes beizubehalten.



## Modelle herunterladen

Sieben Dateien gehören in `ComfyUI/models`. Der mitgelieferte Graph benötigt 13.16 GB. Wenn Sie den Checkpoint durch die Version mit voller Präzision ersetzen, steigt der Bedarf auf 21.87 GB.

## Diffusionsmodell: flux-2-klein-base-9b_int8_convrot.safetensors

FLUX.2 Klein base 9B, INT8, 9.44 GB. Ablegen unter `ComfyUI/models/diffusion_models/`

## Distillations-LoRA: flux-2-klein-9b_distill_lora_avg_rank_345_bf16.safetensors

Wird mit Stärke 0.5 geladen, 1.96 GB. Ablegen unter `ComfyUI/models/loras/`

## Albedo-LoRA: ultratex_flux2_klein_9b_albedo_lora_bf16.safetensors

Albedo-Pass, 478 MB. Ablegen unter `ComfyUI/models/loras/`

## Metallic/Roughness-LoRA: ultratex_flux2_klein_9b_metallic_roughness_lora_bf16.safetensors

Metallic/Roughness-Pass, 478 MB. Ablegen unter `ComfyUI/models/loras/`

## Embedding: flux-2-klein-9b_empty_prompt.safetensors

Vorab kodierter leerer Prompt, 25 MB. Ablegen unter `ComfyUI/models/embeddings/`

## VAE: ultratex_flux2_vae_fp32.safetensors

UltraTex VAE, FP32, 336 MB. Ablegen unter `ComfyUI/models/vae/`

## Hintergrundentfernung: birefnet.safetensors

Maskiert das Referenzbild, 444 MB. Ablegen unter `ComfyUI/models/background_removal/`

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── flux-2-klein-base-9b_int8_convrot.safetensors
    │   ├── 📂 loras/
    │   │   ├── flux-2-klein-9b_distill_lora_avg_rank_345_bf16.safetensors
    │   │   ├── ultratex_flux2_klein_9b_albedo_lora_bf16.safetensors
    │   │   └── ultratex_flux2_klein_9b_metallic_roughness_lora_bf16.safetensors
    │   ├── 📂 embeddings/
    │   │   └── flux-2-klein-9b_empty_prompt.safetensors
    │   ├── 📂 vae/
    │   │   └── ultratex_flux2_vae_fp32.safetensors
    │   └── 📂 background_removal/
    │       └── birefnet.safetensors
    

Der Graph lädt keinen Text-Encoder: `Load Conditioning` liest stattdessen den vorab kodierten leeren Prompt. Die Modellgewichte unterliegen der [FLUX Non-Commercial License](https://huggingface.co/black-forest-labs/FLUX.2-klein-9B/blob/main/LICENSE.md). Paper und Code: [UltraTex on arXiv](https://arxiv.org/abs/2609.23169), [yiboz2001/UltraTex](https://github.com/yiboz2001/UltraTex).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/3d/ultratex.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/3d/ultratex)

[Idol](https://docs.comfy.org/de/tutorials/3d/idol)[Pixal3D](https://docs.comfy.org/de/tutorials/3d/pixal3d)
