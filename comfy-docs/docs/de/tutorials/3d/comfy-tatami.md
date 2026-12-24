---
url: https://docs.comfy.org/de/tutorials/3d/comfy-tatami/
title: Comfy Tatami in ComfyUI: Bild und Text zu 5 PBR-Material-Maps - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:42.123766+00:00
---

# Comfy Tatami in ComfyUI: Bild und Text zu 5 PBR-Material-Maps - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/3d/comfy-tatami/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
    * Comfy Tatami: Bild zu Material
    * Comfy Tatami: Text zu Material



3D

# Comfy Tatami in ComfyUI: Bild und Text zu 5 PBR-Material-Maps

Seite kopierenSeite kopieren

Aus einem Texturfoto oder Prompt entstehen mit Comfy Tatami in ComfyUI fünf PBR-Maps: fünf LoRAs auf Qwen-Image-Edit-2509.

Seite kopierenSeite kopieren

**Comfy Tatami** verwandelt eine Oberflächentextur in die fünf Maps, die ein PBR-Material braucht: Basecolor, Normal, Height, Roughness und Ambient Occlusion. Es ist ein Set aus fünf LoRAs für Qwen-Image-Edit-2509, ein LoRA pro Map, jedes von dem Marigold-v2-LoRA seiner Basisaufgabe aus feinabgestimmt, und es läuft lokal in ComfyUI. Zwei Vorlagen nutzen es. Bild zu Material nimmt ein Texturbild, das Sie bereits haben. Text zu Material erzeugt die Textur zuerst: MiniMax H3 Image generiert aus Ihrem Prompt eine nahtlose Oberfläche mit 2048 px, und Comfy Tatami macht daraus die Maps.

## Modell-Highlights

  * **Fünf Maps pro Durchlauf** : Basecolor, Normal, Height, Roughness und Ambient Occlusion, jede als eigene PNG gespeichert
  * **Ein LoRA pro Map** : Jede Map hat ein eigenes LoRA und verwendet das Marigold-v2-Konditionierungs-Embedding und den VAE ihrer Basisaufgabe wieder
  * **Nahtloses Tiling integriert** : Die Vorlagen kacheln die Maps schon während der Generierung, und das Tiling lässt sich für eine Textur abschalten, die sich nicht wiederholt
  * **Auf Draufsicht-Ausschnitte trainiert** : 1024-px-Ausschnitte aus 2048-px-Draufsicht-Renderings von Materialien, daher passen flache, gleichmäßig beleuchtete quadratische Texturen in diesem Bereich am besten
  * **Maps lassen sich direkt in einen Shader übernehmen** : Basecolor und Normal als 8-Bit-PNG, Height als 16-Bit-Graustufen, Roughness und Ambient Occlusion als 8-Bit-Graustufen
  * **Zwei Eingänge** : ein vorhandenes Texturbild oder ein Text-Prompt, der zuerst die nahtlose Textur generiert

**Lizenz** : Comfy Tatami steht unter Apache 2.0, und der Qwen-Image-Edit-2509 Checkpoint, auf dem es läuft, ebenfalls. Die Vorlage Text zu Material lädt außerdem MiniMax H3 Image und dessen Qwen3-VL Text-Encoder, für die die Community-Lizenzen von MiniMax H3 gelten. **Woher die Gewichte stammen** : [Comfy-Org/Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami) enthält die fünf LoRAs, die Marigold-v2-Embeddings und -VAEs sowie den neu verpackten Qwen-Image-Edit-2509 Checkpoint. Die Basis von Marigold V2 ist [huawei-bayerlab/marigold-v2-0](https://huggingface.co/huawei-bayerlab/marigold-v2-0). Die Gewichte für Text zu Material liegen in [Comfy-Org/MiniMax-H3-Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image) und [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3).

### Comfy Tatami: Bild zu Material

Ein Texturbild hinein, fünf PBR-Maps heraus. ![Geschichtetes Sandsteinmaterial, aus der Eingabetextur der Vorlage generiert und auf einer Vorschaukugel dargestellt](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_i2mat-1.webp) ![Dasselbe Material in Ausschnitten, die jede generierte Map auf einer Kugel zeigen](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_i2mat-2.webp)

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

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach “Comfy Tatami: Image to Material” suchen

**Eingabematerialien** Laden Sie eine flache, gleichmäßig beleuchtete Oberfläche in Draufsicht in den Node `LoadImage`:

## Eingabebild: stratified_sandstone.png

Eine quadratische Textur in Draufsicht. Wenn Sie die Vorlage aus der Template Library öffnen, wird sie für Sie geladen; wenn Sie das heruntergeladene JSON importieren, laden Sie die Datei herunter und wählen sie im Node Load Image aus.

**Ausführen** : Quadratische Texturen mit etwa 1024 bis 2048 px, gerade von oben aufgenommen, passen am besten zu den Trainingsdaten. Die Tiling-Nodes sind standardmäßig für eine Textur aktiv, die sich wiederholt; setzen Sie sie für ein Bild, das sich nicht wiederholt, auf false, damit seine gegenüberliegenden Kanten nicht ineinander übergehen. Die Maps werden nach `ComfyUI/output/` mit den Präfixen `tatami_basecolor`, `tatami_normal`, `tatami_height`, `tatami_roughness` und `tatami_ao` geschrieben. Erfordert ComfyUI **0.49.0** oder neuer. **Modelle**

## Diffusionsmodell: qwen_image_edit_2509_int8_convrot.safetensors

Qwen-Image-Edit-2509, INT8, 20.5 GB. In `ComfyUI/models/diffusion_models/` ablegen

## LoRA: comfy_tatami_basecolor.safetensors

Basecolor-Map, 1.7 GB. In `ComfyUI/models/loras/` ablegen

## LoRA: comfy_tatami_normal.safetensors

Normal-Map, 1.7 GB. In `ComfyUI/models/loras/` ablegen

## LoRA: comfy_tatami_height.safetensors

Height-Map, 1.7 GB. In `ComfyUI/models/loras/` ablegen

## LoRA: comfy_tatami_roughness.safetensors

Roughness-Map, 1.7 GB. In `ComfyUI/models/loras/` ablegen

## LoRA: comfy_tatami_ao.safetensors

Ambient-Occlusion-Map, 1.7 GB. In `ComfyUI/models/loras/` ablegen

## Embedding: marigold_v2_albedo_conditioning.safetensors

Marigold-v2-Albedo-Konditionierung, 2.5 MB. In `ComfyUI/models/embeddings/` ablegen

## Embedding: marigold_v2_depth_conditioning.safetensors

Marigold-v2-Depth-Konditionierung, 2.3 MB. In `ComfyUI/models/embeddings/` ablegen

## Embedding: marigold_v2_normals_conditioning.safetensors

Marigold-v2-Normals-Konditionierung, 2.4 MB. In `ComfyUI/models/embeddings/` ablegen

## VAE: marigold_v2_albedo_vae.safetensors

Albedo-VAE für Basecolor und Roughness, 254 MB. In `ComfyUI/models/vae/` ablegen

## VAE: marigold_v2_depth_log_stage2_vae.safetensors

Depth-VAE für Height und Ambient Occlusion, 254 MB. In `ComfyUI/models/vae/` ablegen

## VAE: marigold_v2_normals_vae.safetensors

Normals-VAE für die Normal-Map, 254 MB. In `ComfyUI/models/vae/` ablegen

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    └── 📂 models/
        ├── 📂 diffusion_models/
        │   └── qwen_image_edit_2509_int8_convrot.safetensors
        ├── 📂 loras/
        │   ├── comfy_tatami_ao.safetensors
        │   ├── comfy_tatami_basecolor.safetensors
        │   ├── comfy_tatami_height.safetensors
        │   ├── comfy_tatami_normal.safetensors
        │   └── comfy_tatami_roughness.safetensors
        ├── 📂 embeddings/
        │   ├── marigold_v2_albedo_conditioning.safetensors
        │   ├── marigold_v2_depth_conditioning.safetensors
        │   └── marigold_v2_normals_conditioning.safetensors
        └── 📂 vae/
            ├── marigold_v2_albedo_vae.safetensors
            ├── marigold_v2_depth_log_stage2_vae.safetensors
            └── marigold_v2_normals_vae.safetensors
    

### Comfy Tatami: Text zu Material

Schreiben Sie einen Prompt, erhalten Sie eine nahtlose Textur und daraus dann dieselben fünf PBR-Maps. ![Waldbodenmaterial, aus dem Text-Prompt generiert und auf einer Vorschaukugel dargestellt](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_t2mat-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach “Comfy Tatami: Text to Material” suchen

**Ausführen** : Beschreiben Sie im Prompt von **MiniMax H3 Image Conditioning** eine Oberfläche, die Sie direkt von oben sehen. Der mitgelieferte Prompt beginnt mit „Seamless tileable texture, flat top-down orthographic view of“, danach folgen die Anweisungen zu Material, Beleuchtung und Perspektive, und genau dieser Anfang sorgt dafür, dass die generierte Oberfläche kachelbar bleibt. Der Seed des Samplers ist fest, ändern Sie ihn, um eine andere Variation desselben Prompts zu erhalten. Der Node **Offset Image** verschiebt die Textur um die Hälfte ihrer Breite und Höhe, damit Sie prüfen können, ob die Kanten kacheln, und er ist optional. Die Textur wird als `texture_image` gespeichert, und die fünf Maps verwenden dieselben Präfixe wie in der Vorlage Bild zu Material. Erfordert ComfyUI **0.49.0** oder neuer. **Modelle** Diese Vorlage benötigt das Tatami-Set aus dem Abschnitt oben sowie drei weitere Dateien für den Schritt der Texturerzeugung. Die Dateien kommen in dieselben Ordner.

## Diffusionsmodell: minimax_h3_image_pruned_int8_convrot.safetensors

MiniMax H3 Image, INT8, 21 GB. In `ComfyUI/models/diffusion_models/` ablegen

## Text-Encoder: qwen3vl_32b_minimax_h3_int8_convrot.safetensors

Qwen3-VL Text-Encoder für MiniMax H3, 27.1 GB. In `ComfyUI/models/text_encoders/` ablegen

## VAE: minimax_h3_image_vae_fp16.safetensors

MiniMax H3 Image VAE, 1.17 GB. In `ComfyUI/models/vae/` ablegen

Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/3d/comfy-tatami.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/3d/comfy-tatami)

[Direct3D-V3](https://docs.comfy.org/de/tutorials/3d/direct3d-v3)[Seed3D 3.0](https://docs.comfy.org/de/tutorials/3d/seed3d-3-0)
