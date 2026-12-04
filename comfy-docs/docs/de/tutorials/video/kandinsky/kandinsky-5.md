---
url: https://docs.comfy.org/de/tutorials/video/kandinsky/kandinsky-5/
title: Kandinsky 5.0 in ComfyUI: Text zu Video und Bild zu Video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:55.041209+00:00
---

# Kandinsky 5.0 in ComfyUI: Text zu Video und Bild zu Video - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/kandinsky/kandinsky-5/

## Auf dieser Seite

Nach oben

  * Überblick
  * Modellvarianten
  * Workflow Text zu Video
    * Kandinsky 5.0 Video Lite: Text zu Video
    * 2\. Modelle manuell herunterladen
  * Workflow Bild zu Video
    * Kandinsky 5.0 Video Lite: Bild zu Video
    * 2\. Modelle manuell herunterladen
  * Ressourcen



Kandinsky

# Kandinsky 5.0 in ComfyUI: Text zu Video und Bild zu Video

Seite kopierenSeite kopieren

Kandinsky 5.0 Video Lite in ComfyUI: Text zu Video bis 10 Sekunden, Bild zu Video mit 5 Sekunden sowie SFT-, No-CFG- und Distilled-Varianten mit 2B Parametern.

Seite kopierenSeite kopieren

[Kandinsky 5.0](https://huggingface.co/kandinskylab/Kandinsky-5.0-I2V-Lite-5s) ist eine Familie von Diffusionsmodellen für die Video- und Bildgenerierung, die von [Kandinsky Lab](https://huggingface.co/kandinskylab) entwickelt wurde. Das Kandinsky 5.0 T2V Lite ist ein kompaktes Modell mit 2B Parametern, das zu den besten Open-Source-Modellen für die Videogenerierung zählt und Videos mit bis zu 10 Sekunden Länge erzeugen kann.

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

## Überblick

Kandinsky 5.0 nutzt eine Latent-Diffusion-Pipeline mit Flow Matching und bietet:

  * **Diffusion Transformer (DiT):** Zentrales generatives Backbone mit Cross-Attention zu Text-Embeddings
  * **Qwen2.5-VL und CLIP:** Liefern hochwertige Text-Embeddings
  * **HunyuanVideo 3D VAE:** Kodiert Videos in einen Latent-Raum und dekodiert sie daraus

Die Modellfamilie umfasst mehrere Varianten, die für verschiedene Anwendungsfälle optimiert sind:

  * **SFT-Modell:** Höchste Generierungsqualität
  * **CFG-distilled:** 2× schnellere Inferenz
  * **Diffusion-distilled:** 6× schneller bei minimalem Qualitätsverlust (16 Schritte)
  * **Pretrain-Modell:** Für Fine-Tuning ausgelegt

Alle Modelle sind als Versionen zur 5- und 10-Sekunden-Videogenerierung verfügbar.

## Modellvarianten

Modell| Videodauer| NFE| Latenz (H100)  
---|---|---|---  
Kandinsky 5.0 T2V Lite SFT| 5s / 10s| 100| 139s / 224s  
Kandinsky 5.0 T2V Lite no-CFG| 5s / 10s| 50| 77s / 124s  
Kandinsky 5.0 T2V Lite distill| 5s / 10s| 16| 35s / 61s  
Kandinsky 5.0 I2V Lite| 5s| 100| 673s  
  
## Workflow Text zu Video

### Kandinsky 5.0 Video Lite: Text zu Video

Ein leichtgewichtiges 2B-Modell, das Videos aus englischen und russischen Prompts in hoher visueller Qualität erzeugt. ![Vorschau des Workflows Kandinsky 5.0 Video Lite Text to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_kandinsky5_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Kandinsky 5.0 Video Lite Text to Video“ suchen

### 2\. Modelle manuell herunterladen

**Text-Encoder**

## Text-Encoder: qwen_2.5_vl_7b_fp8_scaled.safetensors

Qwen2.5-VL 7B Text-Encoder (FP8). Legen Sie die Datei in `ComfyUI/models/text_encoders/` ab

## Text-Encoder: clip_l.safetensors

CLIP-L Text-Encoder. Legen Sie die Datei in `ComfyUI/models/text_encoders/` ab

**Diffusionsmodell**

## Diffusionsmodell: kandinsky5lite_t2v_sft_5s.safetensors

Kandinsky 5.0 T2V Lite SFT Diffusionsmodell (5s). Legen Sie die Datei in `ComfyUI/models/diffusion_models/` ab

**VAE**

## VAE: hunyuan_video_vae_bf16.safetensors

HunyuanVideo 3D VAE. Legen Sie die Datei in `ComfyUI/models/vae/` ab
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      ├── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   │      └── clip_l.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── kandinsky5lite_t2v_sft_5s.safetensors
    │   └── 📂 vae/
    │          └── hunyuan_video_vae_bf16.safetensors
    

## Workflow Bild zu Video

### Kandinsky 5.0 Video Lite: Bild zu Video

Ein leichtgewichtiges 2B-Modell, das aus englischen und russischen Prompts Videos in hoher visueller Qualität generiert. ![Vorschau des Workflows Kandinsky 5.0 Video Lite Image to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_kandinsky5_i2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Kandinsky 5.0 Video Lite Image to Video” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## crystal_flower.png

`LoadImage`-Node 11 · `crystal_flower.png`

![crystal_flower.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/crystal_flower.png)

### 2\. Modelle manuell herunterladen

**Text-Encoder**

## Text-Encoder: qwen_2.5_vl_7b_fp8_scaled.safetensors

Qwen2.5-VL 7B Text-Encoder (FP8). Ablegen in `ComfyUI/models/text_encoders/`

## Text-Encoder: clip_l.safetensors

CLIP-L Text-Encoder. Ablegen in `ComfyUI/models/text_encoders/`

**Diffusionsmodell**

## Diffusionsmodell: kandinsky5lite_i2v_5s.safetensors

Kandinsky 5.0 I2V Lite Diffusionsmodell (5s). Ablegen in `ComfyUI/models/diffusion_models/`

**VAE**

## VAE: hunyuan_video_vae_bf16.safetensors

HunyuanVideo 3D VAE. Ablegen in `ComfyUI/models/vae/`
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      ├── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   │      └── clip_l.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── kandinsky5lite_i2v_5s.safetensors
    │   └── 📂 vae/
    │          └── hunyuan_video_vae_bf16.safetensors
    

## Ressourcen

  * [HuggingFace-Modellsammlung](https://huggingface.co/collections/kandinskylab/kandinsky-50-video-lite)
  * [GitHub-Repository](https://github.com/ai-forever/Kandinsky-5)
  * [ComfyUI-Integration](https://github.com/ai-forever/Kandinsky-5/blob/main/comfyui/README.md)
  * [Projektseite](https://kandinskylab.github.io/kandinsky-5/)



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/kandinsky/kandinsky-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/kandinsky/kandinsky-5)

[Cosmos-Predict2](https://docs.comfy.org/de/tutorials/video/cosmos/cosmos-predict2-video2world)[SCAIL-2](https://docs.comfy.org/de/tutorials/video/zai/scail2)
