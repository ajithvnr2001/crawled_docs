---
url: https://docs.comfy.org/de/tutorials/video/hunyuan/hunyuan-video-1-5/
title: HunyuanVideo 1.5 in ComfyUI: Text zu Video und Bild zu Video auf Consumer-GPUs - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:55.111989+00:00
---

# HunyuanVideo 1.5 in ComfyUI: Text zu Video und Bild zu Video auf Consumer-GPUs - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/hunyuan/hunyuan-video-1-5/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
  * Gemeinsame Modelle für alle Workflows
    * Speicherort
  * Hunyuan Video 1.5 Text-zu-Video-Workflow
    * Modelle herunterladen
    * Modellspeicherung
    * Schritte zum Ausführen des Workflows
  * Workflow für Bild zu Video mit Hunyuan Video 1.5
    * Modelle herunterladen
    * Modellspeicherung
    * Workflow ausführen
  * Super-Resolution-Upscaler



Hunyuan

# HunyuanVideo 1.5 in ComfyUI: Text zu Video und Bild zu Video auf Consumer-GPUs

Seite kopierenSeite kopieren

HunyuanVideo 1.5 in ComfyUI auf einer 24-GB-GPU: 8,3B Text zu Video und Bild zu Video in 720p, dazu ein Super-Resolution-Upscaler für 1080p.

Seite kopierenSeite kopieren

[HunyuanVideo 1.5](https://github.com/Tencent/HunyuanVideo) ist ein leichtgewichtiges Modell mit 8.3B Parametern, das vom Hunyuan-Team von Tencent entwickelt wurde. Es liefert Videogenerierung in Flaggschiff-Qualität auf Consumer-GPUs (24GB VRAM) und senkt die Einstiegshürde drastisch, ohne Kompromisse bei der Qualität einzugehen.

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

## Modell-Highlights

  * **Kompaktes Kraftpaket** : Liefert SOTA-Leistung vergleichbar mit größeren Modellen und läuft dabei auf Consumer-Hardware.
  * **Vielseitige Generierung** : Unterstützt hochwertiges Text zu Video und Bild zu Video (5-10s) mit außergewöhnlicher Konsistenz.
  * **Präzise Steuerung** : Starke Anweisungsbefolgung für Kamerabewegungen, Physik und emotionale Ausdrücke.
  * **Kinoreife Qualität** : Native 720p-Ausgabe (auf 1080p hochskalierbar) mit professioneller Ästhetik.
  * **Umfangreiche Funktionen** : Unterstützt vielfältige Stile (realistisch, Anime, 3D) und Textwiedergabe im Video (Chinesisch/Englisch).



## Gemeinsame Modelle für alle Workflows

Die folgenden Modelle werden sowohl in Text-zu-Video- als auch in Bild-zu-Video-Workflows verwendet. Laden Sie sie herunter und speichern Sie sie in den angegebenen Verzeichnissen:

## Qwen2.5 VL 7B herunterladen

qwen_2.5_vl_7b_fp8_scaled.safetensors — in `ComfyUI/models/text_encoders/` speichern

## ByT5 Small herunterladen

byt5_small_glyphxl_fp16.safetensors — in `ComfyUI/models/text_encoders/` speichern

## HunyuanVideo 1.5 VAE herunterladen

hunyuanvideo15_vae_fp16.safetensors — in `ComfyUI/models/vae/` speichern

#### Speicherort
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │   ├── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   │   └── byt5_small_glyphxl_fp16.safetensors
    │   └── 📂 vae/
    │       └── hunyuanvideo15_vae_fp16.safetensors
    

## Hunyuan Video 1.5 Text-zu-Video-Workflow

HunyuanVideo 1.5 Text zu Video erzeugt aus Beschreibungen in natürlicher Sprache Videos mit einer Länge von 5 bis 10 Sekunden, mit verbesserter Qualität und geringerem VRAM-Bedarf. ![ComfyUI-Workflow: Hunyuan Video 1.5 T2V](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_hunyuan_video_1.5_720p_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Hunyuan Video 1.5 T2V” suchen

### Modelle herunterladen

## T2V-Diffusionsmodell herunterladen

hunyuanvideo1.5_720p_t2v_fp16.safetensors: nach `ComfyUI/models/diffusion_models/` speichern

#### Modellspeicherung
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │   ├── qwen_2.5_vl_7b_fp8_scaled.safetensors       // Gemeinsames Modell
    │   │   └── byt5_small_glyphxl_fp16.safetensors           // Gemeinsames Modell
    │   ├── 📂 vae/
    │   │   └── hunyuanvideo15_vae_fp16.safetensors           // Gemeinsames Modell
    │   └── 📂 diffusion_models/
    │       └── hunyuanvideo1.5_720p_t2v_fp16.safetensors     // T2V-Modell
    

### Schritte zum Ausführen des Workflows

  1. Stellen Sie sicher, dass der Node `DualCLIPLoader` diese Modelle geladen hat: 
     * clip_name1: `qwen_2.5_vl_7b_fp8_scaled.safetensors`
     * clip_name2: `byt5_small_glyphxl_fp16.safetensors`
  2. Stellen Sie sicher, dass der Node `Load Diffusion Model` `hunyuanvideo1.5_720p_t2v_fp16.safetensors` geladen hat
  3. Stellen Sie sicher, dass der Node `Load VAE` `hunyuanvideo15_vae_fp16.safetensors` geladen hat
  4. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(Cmd) + Enter`, um den Workflow auszuführen



Der Workflow enthält einen Node für Super-Resolution-Upscaling. Wenn er aktiviert ist, verwendet er `hunyuanvideo1.5_1080p_sr_distilled_fp16.safetensors`, um die Ausgabe auf 1080p hochzurechnen.

## Workflow für Bild zu Video mit Hunyuan Video 1.5

HunyuanVideo 1.5 Bild zu Video verwandelt statische Bilder in glatte, hochwertige Videos mit verbesserter Konsistenz und Bewegungsdynamik. ![ComfyUI-Workflow: Hunyuan Video 1.5 I2V](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_hunyuan_video_1.5_720p_i2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Hunyuan Video 1.5 I2V” suchen

**Eingabematerialien**

## Eingabebild

Laden Sie das Standard-Eingabebild herunter, oder verwenden Sie Ihr eigenes Bild als Startframe.

### Modelle herunterladen

## CLIP Vision herunterladen

sigclip_vision_patch14_384.safetensors: speichern unter `ComfyUI/models/clip_vision/`

## I2V-Diffusionsmodell herunterladen

hunyuanvideo1.5_720p_i2v_fp16.safetensors: speichern unter `ComfyUI/models/diffusion_models/`

#### Modellspeicherung
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 clip_vision/
    │   │   └── sigclip_vision_patch14_384.safetensors          // I2V-Vision-Encoder
    │   ├── 📂 text_encoders/
    │   │   ├── qwen_2.5_vl_7b_fp8_scaled.safetensors           // Gemeinsames Modell
    │   │   └── byt5_small_glyphxl_fp16.safetensors             // Gemeinsames Modell
    │   ├── 📂 vae/
    │   │   └── hunyuanvideo15_vae_fp16.safetensors             // Gemeinsames Modell
    │   └── 📂 diffusion_models/
    │       └── hunyuanvideo1.5_720p_i2v_fp16.safetensors       // I2V-Modell
    

### Workflow ausführen

  1. Stellen Sie sicher, dass der Node `DualCLIPLoader` diese Modelle geladen hat: 
     * clip_name1: `qwen_2.5_vl_7b_fp8_scaled.safetensors`
     * clip_name2: `byt5_small_glyphxl_fp16.safetensors`
  2. Stellen Sie sicher, dass der Node `CLIPVisionLoader` das Modell `sigclip_vision_patch14_384.safetensors` geladen hat
  3. Stellen Sie sicher, dass der Node `Load Diffusion Model` das Modell `hunyuanvideo1.5_720p_i2v_fp16.safetensors` geladen hat
  4. Stellen Sie sicher, dass der Node `Load VAE` das Modell `hunyuanvideo15_vae_fp16.safetensors` geladen hat
  5. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(Cmd) + Enter`, um den Workflow auszuführen



## Super-Resolution-Upscaler

Beide Workflows enthalten einen Super-Resolution-Node, mit dem sich das Ausgabevideo von 720p auf 1080p hochskalieren lässt. Dieser optionale Upscaler verwendet ein destilliertes Modell für eine effiziente Ausgabe in hoher Auflösung.

## 1080p-Upscaler herunterladen

hunyuanvideo1.5_1080p_sr_distilled_fp16.safetensors: speichern unter `ComfyUI/models/diffusion_models/`

Alle gemeinsam genutzten und workflowspezifischen Modelle zusammen:
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 clip_vision/
    │   │   └── sigclip_vision_patch14_384.safetensors
    │   ├── 📂 text_encoders/
    │   │   ├── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   │   └── byt5_small_glyphxl_fp16.safetensors
    │   ├── 📂 vae/
    │   │   └── hunyuanvideo15_vae_fp16.safetensors
    │   └── 📂 diffusion_models/
    │       ├── hunyuanvideo1.5_720p_t2v_fp16.safetensors        // T2V model
    │       ├── hunyuanvideo1.5_720p_i2v_fp16.safetensors        // I2V model
    │       └── hunyuanvideo1.5_1080p_sr_distilled_fp16.safetensors  // Upscaler
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/hunyuan/hunyuan-video-1-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/hunyuan/hunyuan-video-1-5)

[Hunyuan Video](https://docs.comfy.org/de/tutorials/video/hunyuan/hunyuan-video)[Cosmos-Predict2](https://docs.comfy.org/de/tutorials/video/cosmos/cosmos-predict2-video2world)
