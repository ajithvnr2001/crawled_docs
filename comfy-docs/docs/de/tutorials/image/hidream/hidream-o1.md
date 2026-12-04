---
url: https://docs.comfy.org/de/tutorials/image/hidream/hidream-o1/
title: HiDream-O1-Image in ComfyUI: Bildgenerierung und Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:40.999230+00:00
---

# HiDream-O1-Image in ComfyUI: Bildgenerierung und Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/hidream/hidream-o1/

## Auf dieser Seite

Nach oben

  * Modellversionen
  * HiDream-O1-Image: Vollständiger Workflow
    * HiDream O1 Full: Bildgenerierung
    * 1\. Workflow herunterladen
    * 2\. Modelle herunterladen
    * 3\. Workflow verwenden
  * HiDream-O1-Image Dev Workflow
    * HiDream O1 Dev
    * 1\. Workflow herunterladen
    * 2\. Modelle herunterladen
    * 3\. Workflow verwenden
  * Zusätzliche Hinweise



HiDream

# HiDream-O1-Image in ComfyUI: Bildgenerierung und Bildbearbeitung

Seite kopierenSeite kopieren

Bilder mit bis zu 2048 x 2048 mit HiDream-O1-Image in ComfyUI erzeugen: Text zu Bild, instruktionsbasierte Bearbeitung und subjektgesteuerte Personalisierung.

Seite kopierenSeite kopieren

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

![HiDream-O1-Image Demo](https://raw.githubusercontent.com/HiDream-ai/HiDream-O1-Image/main/assets/general.webp) HiDream-O1-Image ist ein einheitliches generatives Bild-Grundlagenmodell, das HiDream-ai am 8. Mai 2026 als Open Source veröffentlicht hat. Es basiert auf einem Pixel-level Unified Transformer (UiT) und kommt ohne externe VAEs oder getrennte Text-Encoder aus. Es unterstützt **Text zu Bild** , **anweisungsbasierte Bildbearbeitung** , **subjektgesteuerte Personalisierung** und **Storyboard-Generierung** mit einer Auflösung von bis zu 2.048 × 2.048. HiDream-O1-Image wird unter der [MIT License](https://github.com/HiDream-ai/HiDream-O1-Image?tab=MIT-1-ov-file) veröffentlicht und in ComfyUI nativ unterstützt (PR [#13817](https://github.com/Comfy-Org/ComfyUI/pull/13817)). [HiDream-O1-Image - GitHub](https://github.com/HiDream-ai/HiDream-O1-Image)

### Modellversionen

Modell| Inferenzschritte| Repository  
---|---|---  
HiDream-O1-Image (Full)| 50| [🤗 HiDream-O1-Image](https://huggingface.co/HiDream-ai/HiDream-O1-Image)  
HiDream-O1-Image-Dev| 28| [🤗 HiDream-O1-Image-Dev](https://huggingface.co/HiDream-ai/HiDream-O1-Image-Dev)  
  
## HiDream-O1-Image: Vollständiger Workflow

### HiDream O1 Full: Bildgenerierung

Geben Sie einen Text-Prompt ein und laden Sie optional Referenzbilder hoch. Generieren Sie ein hochauflösendes Bild mit bis zu 2048x2048 per Text zu Bild, Bearbeitung oder subjektgesteuerter Personalisierung. ![Vorschau des Workflows HiDream O1 Full](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_hidream_o1-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HiDream O1 Full: Image generation“ suchen

**Beispielausgabe** ![Beispielausgabe von HiDream O1 Full](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_hidream_o1.png)

### 1\. Workflow herunterladen

### 2\. Modelle herunterladen

**Checkpoint** : neu gepackt und quantisiert. Alle verwenden bf16 für die stärksten Ausreißer, ungenutzte Deepstack-Ebenen wurden entfernt:

  * [hidream_o1_image_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_fp8_scaled.safetensors): FP8, verwendet fp8/mxfp8-Matmuls auf sicheren MLP-Ebenen für mehr Geschwindigkeit auf unterstützter Hardware
  * [hidream_o1_image_mxfp8.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_mxfp8.safetensors): MXFP8-quantisierte Variante
  * [hidream_o1_image_bf16.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_bf16.safetensors): Vollständige bf16-Präzision (größte Variante)

**Text Encoder** (Prompt-Optimierung): wird von allen Versionen gemeinsam verwendet:

  * [gemma4_e4b_it_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/gemma-4/blob/main/text_encoders/gemma4_e4b_it_fp8_scaled.safetensors)

**LoRA (optional)** : Die Dev-Distillation lässt sich auch als LoRA auf das Full-Modell anwenden, sodass Sie die Stärke der Destillation anpassen können (von [Kijai](https://huggingface.co/Kijai/hidream-O1-image_comfy)):

  * [hidream_o1_dev_lora_rank_64_bf16.safetensors](https://huggingface.co/Kijai/hidream-O1-image_comfy/blob/main/loras/hidream_o1_dev_lora_rank_64_bf16.safetensors): Voller Rang
  * [hidream_o1_dev_lora_rank_64_bf16_pruned_v1.safetensors](https://huggingface.co/Kijai/hidream-O1-image_comfy/blob/main/loras/hidream_o1_dev_lora_rank_64_bf16_pruned_v1.safetensors): Gekürzte Variante
  * [hidream_o1_image_dev_2604_lora_avg_rankg_224_bf16.safetensors](https://huggingface.co/Kijai/hidream-O1-image_comfy/blob/main/loras/hidream_o1_image_dev_2604_lora_avg_rankg_224_bf16.safetensors): Alternative Destillation auf Checkpoint-Basis


    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   ├── hidream_o1_image_fp8_scaled.safetensors
    │   │   ├── hidream_o1_image_mxfp8.safetensors
    │   │   └── hidream_o1_image_bf16.safetensors
    │   ├── 📂 loras/
    │   │   └── hidream_o1_dev_lora_rank_64_bf16.safetensors
    │   └── 📂 text_encoders/
    │       └── gemma4_e4b_it_fp8_scaled.safetensors
    

### 3\. Workflow verwenden

  * Stellen Sie sicher, dass `CheckpointLoaderSimple` Ihren gewählten Checkpoint lädt
  * Geben Sie Ihren Prompt im Node `CLIPTextEncode` ein
  * **Text-zu-Bild-Modus:** setzen Sie den Schalter **„Switch to Image Edit“** auf **aus** (Standard). Der Sampler verwendet dann Ihren Text-Prompt direkt.
  * **Bildbearbeitungsmodus:** setzen Sie **„Switch to Image Edit“** auf **an** , laden Sie anschließend ein Referenzbild im Node `Load Image` hoch und verbinden Sie es mit `HiDreamO1ReferenceImages`.



> **Hinweis:** Der O1-Sampler gibt Latent-Samples aus, die über einen Node `VAEDecode` mit dem von `CheckpointLoaderSimple` geladenen VAE dekodiert werden müssen.

## HiDream-O1-Image Dev Workflow

### HiDream O1 Dev

Geben Sie einen Text-Prompt und optionale Referenzbilder ein. Generieren Sie ein hochauflösendes Bild (bis zu 2048x2048) mit Unterstützung für Text zu Bild, Bildbearbeitung und subjektgesteuerte Personalisierung. ![Vorschau des HiDream O1 Dev Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_hidream_o1_dev-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “HiDream O1 Dev” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## noir_portrait.png

`LoadImage`-Node 213 · `noir_portrait.png`

![noir_portrait.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/noir_portrait.png)

**Beispielausgabe**

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/noir_portrait.png)![Beispielausgabe von HiDream O1 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_hidream_o1_dev.png)

### 1\. Workflow herunterladen

### 2\. Modelle herunterladen

**Checkpoint (Dev)** : neu gepackt und quantisiert. Alle verwenden bf16 für die stärksten Ausreißer, ungenutzte Deepstack-Ebenen wurden entfernt:

  * [hidream_o1_image_dev_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_dev_fp8_scaled.safetensors): FP8, verwendet fp8/mxfp8-Matmuls auf sicheren MLP-Ebenen für mehr Geschwindigkeit auf unterstützter Hardware
  * [hidream_o1_image_dev_mxfp8.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_dev_mxfp8.safetensors): MXFP8-quantisierte Variante
  * [hidream_o1_image_dev_bf16.safetensors](https://huggingface.co/Comfy-Org/HiDream-O1-Image/blob/main/checkpoints/hidream_o1_image_dev_bf16.safetensors): Volle bf16-Präzision (größte Datei)

**Text Encoder** (Prompt-Erweiterung): wird von allen Versionen gemeinsam genutzt:

  * [gemma4_e4b_it_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/gemma-4/blob/main/text_encoders/gemma4_e4b_it_fp8_scaled.safetensors)


    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   ├── hidream_o1_image_dev_fp8_scaled.safetensors
    │   │   ├── hidream_o1_image_dev_mxfp8.safetensors
    │   │   └── hidream_o1_image_dev_bf16.safetensors
    │   └── 📂 text_encoders/
    │       └── gemma4_e4b_it_fp8_scaled.safetensors
    

### 3\. Workflow verwenden

  * Stellen Sie sicher, dass `CheckpointLoaderSimple` `hidream_o1_image_dev_fp8_scaled.safetensors` lädt
  * Die Dev-Version verwendet 28 Schritte mit CFG=1.0, ein negativer Prompt ist nicht erforderlich
  * **Text-zu-Bild-Modus:** stellen Sie den Schalter **“Switch to Image Edit”** auf **off** (Standard)
  * **Bildbearbeitungsmodus:** stellen Sie **“Switch to Image Edit”** auf **on** , laden Sie ein Referenzbild in `Load Image` hoch und verbinden Sie es mit `HiDreamO1ReferenceImages`



## Zusätzliche Hinweise

  * **Lange Texte rendern:** HiDream-O1-Image ist besonders gut darin, Text in Bildern darzustellen. Geben Sie Textinhalt, Schriftstil, Farbe und Positionierung im Prompt an, um beste Ergebnisse zu erzielen. ![Lange Texte rendern & Layout-Steuerung](https://raw.githubusercontent.com/HiDream-ai/HiDream-O1-Image/main/assets/text-layout.webp)
  * **Bildskalierung:** Wenn Ihr Referenzbild zu groß ist, aktivieren Sie den Node `ImageScaleToTotalPixels` (Strg+B), um es auf 4MP zu skalieren.
  * **Patch-Seam-Smoothing (Experimentell):** Der Node `HiDreamO1PatchSeamSmoothing` reduziert sichtbare Nahtartefakte während des Samplings. Im Workflow Full ist er standardmäßig aktiviert.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/hidream/hidream-o1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/hidream/hidream-o1)

[HiDream-e1](https://docs.comfy.org/de/tutorials/image/hidream/hidream-e1)[Ovis-Image](https://docs.comfy.org/de/tutorials/image/ovis/ovis-image)
