---
url: https://docs.comfy.org/de/tutorials/video/wan/wan-video/
title: Wan2.1 in ComfyUI: Text-zu-Video- und Bild-zu-Video-Workflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:57.124330+00:00
---

# Wan2.1 in ComfyUI: Text-zu-Video- und Bild-zu-Video-Workflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan-video/

## Auf dieser Seite

Nach oben

  * Beispiele für native Wan2.1-Workflows in ComfyUI
  * Modelle installieren
  * Wan2.1 Text-zu-Video-Workflow (1.3B)
    * Wan 2.1 Text zu Video
    * Modelle herunterladen
    * Schritte zum Ausführen
  * Wan2.1 Bild-zu-Video-Workflow (14B)
    * 480P-Version
    * Wan 2.1 Bild zu Video
    * Modell-Downloads
    * Schritte zum Ausführen
    * 720P-Version
    * Modell-Downloads
    * Schritte zum Ausführen



Wan2.1

# Wan2.1 in ComfyUI: Text-zu-Video- und Bild-zu-Video-Workflows

Seite kopierenSeite kopieren

Das 1.3B-Text-zu-Video-Modell und das 14B-Bild-zu-Video-Modell ausführen, mit Installation der Modelldateien und den nativen ComfyUI-Workflows für beide.

Seite kopierenSeite kopieren

Die Wan2.1-Videoserie ist ein Modell zur Videogenerierung, das Alibaba im Februar 2025 unter der [Apache-2.0-Lizenz](https://github.com/Wan-Video/Wan2.1?tab=Apache-2.0-1-ov-file) als Open Source veröffentlicht hat. Es ist in zwei Versionen verfügbar:

  * 14B (14 Milliarden Parameter)
  * 1.3B (1.3 Milliarden Parameter) Abgedeckt sind mehrere Aufgaben, darunter Text zu Video (T2V) und Bild zu Video (I2V). Das Modell übertrifft bestehende Open-Source-Modelle nicht nur in der Leistung: Vor allem benötigt die Lightweight-Version nur 8 GB VRAM zum Ausführen, was die Einstiegshürde deutlich senkt.



  * [Wan2.1 Code-Repository](https://github.com/Wan-Video/Wan2.1)
  * [Wan2.1 Modell-Repository](https://huggingface.co/Wan-AI)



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

## Beispiele für native Wan2.1-Workflows in ComfyUI

Bitte aktualisieren Sie ComfyUI auf die neueste Version, bevor Sie mit den Beispielen beginnen, damit native Wan Video-Unterstützung verfügbar ist.

## Modelle installieren

Alle in dieser Anleitung genannten Modelle finden Sie [hier](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files). Im Folgenden finden Sie die gängigen Modelle, die Sie für die Beispiele in dieser Anleitung benötigen und die Sie vorab herunterladen können: Wählen Sie eine Version des **Text-Encoders** zum Herunterladen:

## umt5_xxl_fp16.safetensors

Text-Encoder mit FP16-Präzision. Ablage in `ComfyUI/models/text_encoders/`

## umt5_xxl_fp8_e4m3fn_scaled.safetensors

Skalierter Text-Encoder mit FP8-Präzision. Ablage in `ComfyUI/models/text_encoders/`

**VAE**

## wan_2.1_vae.safetensors

Wan2.1 VAE-Modell. Ablage in `ComfyUI/models/vae/`

**CLIP Vision**

## clip_vision_h.safetensors

CLIP-Vision-Modell für die Bildkonditionierung. Ablage in `ComfyUI/models/clip_vision/`

Speicherorte der Dateien:
    
    
    ComfyUI/
    ├── models/
    │   ├── diffusion_models/
    │   │   └── ... (download per workflow below)
    │   ├── text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── vae/
    │   │   └── wan_2.1_vae.safetensors
    │   └── clip_vision/
    │       └── clip_vision_h.safetensors
    

Für Diffusion-Modelle verwenden wir in dieser Anleitung die Modelle mit FP16-Präzision, da sie nach unseren Erfahrungen bessere Ergebnisse liefern als die bf16-Versionen. Wenn Sie andere Präzisionsversionen benötigen, besuchen Sie bitte [diese Seite](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models), um sie herunterzuladen.

## Wan2.1 Text-zu-Video-Workflow (1.3B)

### Wan 2.1 Text zu Video

Generieren Sie Videos aus Text-Prompts mit Wan 2.1. ![Vorschau des Wan 2.1 Text-zu-Video-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/text_to_video_wan-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 2.1 Text to Video“ suchen

### Modelle herunterladen

## wan2.1_t2v_1.3B_fp16.safetensors

Diffusionsmodell für Wan2.1 Text zu Video. Ablegen in `ComfyUI/models/diffusion_models/`

> Wenn Sie andere t2v-Präzisionsversionen benötigen, besuchen Sie [hier](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files/diffusion_models), um sie herunterzuladen.

### Schritte zum Ausführen

![Schritte des ComfyUI Wan2.1 Workflows](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2.1_t2v_1.3b_flow_diagram.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=db6d32906ab2db132e6b92fdb0823419)

  1. Stellen Sie sicher, dass der Node `Load Diffusion Model` das Modell `wan2.1_t2v_1.3B_fp16.safetensors` geladen hat
  2. Stellen Sie sicher, dass der Node `Load CLIP` das Modell `umt5_xxl_fp8_e4m3fn_scaled.safetensors` geladen hat
  3. Stellen Sie sicher, dass der Node `Load VAE` das Modell `wan_2.1_vae.safetensors` geladen hat
  4. (Optional) Bei Bedarf können Sie die Videoabmessungen im Node `EmptyHunyuanLatentVideo` ändern
  5. (Optional) Wenn Sie die Prompts (Positiv und Negativ) ändern möchten, nehmen Sie die Änderungen im Node `CLIP Text Encoder` bei Nummer `5` vor
  6. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung auszuführen



## Wan2.1 Bild-zu-Video-Workflow (14B)

**Da Wan Video die 480P- und 720P-Modelle trennt** , müssen wir in dieser Anleitung Beispiele für beide Auflösungen bereitstellen. Neben der Verwendung unterschiedlicher Modelle gibt es auch leichte Unterschiede bei den Parametern.

### 480P-Version

### Wan 2.1 Bild zu Video

Generieren Sie mit Wan 2.1 Videos aus Bildern. ![Vorschau des Wan 2.1 Bild-zu-Video-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_to_video_wan-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 2.1 Image to Video“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## image_to_video_wan_start_image.png

`LoadImage`-Node 52 · `image_to_video_wan_start_image.png`

![image_to_video_wan_start_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_to_video_wan_start_image.png)

#### Modell-Downloads

## wan2.1_i2v_480p_14B_fp16.safetensors

Diffusionsmodell für Wan2.1 I2V 480P. Ablegen in `ComfyUI/models/diffusion_models/`

#### Schritte zum Ausführen

![Schritte des ComfyUI Wan2.1 Workflows](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2.1_i2v_14b_480p_flow_diagram.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=91de28e61a2633cf39b3a52afc2a6459)

  1. Stellen Sie sicher, dass im `Load Diffusion Model`-Node das Modell `wan2.1_i2v_480p_14B_fp16.safetensors` geladen ist
  2. Stellen Sie sicher, dass im `Load CLIP`-Node das Modell `umt5_xxl_fp8_e4m3fn_scaled.safetensors` geladen ist
  3. Stellen Sie sicher, dass im `Load VAE`-Node das Modell `wan_2.1_vae.safetensors` geladen ist
  4. Stellen Sie sicher, dass im `Load CLIP Vision`-Node das Modell `clip_vision_h.safetensors` geladen ist
  5. Laden Sie das bereitgestellte Eingabebild im `Load Image`-Node hoch
  6. (Optional) Geben Sie im `CLIP Text Encoder`-Node die Beschreibung des Videos ein, das Sie generieren möchten
  7. (Optional) Bei Bedarf können Sie die Abmessungen des Videos im `WanImageToVideo`-Node ändern
  8. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung auszuführen



### 720P-Version

![Wan2.1 Bild-zu-Video-Workflow 14B 720P](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/wan2.1/wan2.1_i2v_14b_720P.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie das Workflow-Bild herunter und ziehen Sie es in ComfyUI, um den Workflow zu laden

## Eingabebild

Laden Sie das Standard-Eingabebild herunter oder verwenden Sie Ihr eigenes Bild.

#### Modell-Downloads

## wan2.1_i2v_720p_14B_fp16.safetensors

Diffusionsmodell für Wan2.1 I2V 720P. Ablegen in `ComfyUI/models/diffusion_models/`

#### Schritte zum Ausführen

![Schritte des ComfyUI Wan2.1 Workflows](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2.1_i2v_14b_720p_flow_diagram.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=c99af487f3164515ac1ffaf94f0add71)

  1. Stellen Sie sicher, dass im `Load Diffusion Model`-Node das Modell `wan2.1_i2v_720p_14B_fp16.safetensors` geladen ist
  2. Stellen Sie sicher, dass im `Load CLIP`-Node das Modell `umt5_xxl_fp8_e4m3fn_scaled.safetensors` geladen ist
  3. Stellen Sie sicher, dass im `Load VAE`-Node das Modell `wan_2.1_vae.safetensors` geladen ist
  4. Stellen Sie sicher, dass im `Load CLIP Vision`-Node das Modell `clip_vision_h.safetensors` geladen ist
  5. Laden Sie das bereitgestellte Eingabebild im `Load Image`-Node hoch
  6. (Optional) Geben Sie im `CLIP Text Encoder`-Node die Beschreibung des Videos ein, das Sie generieren möchten
  7. (Optional) Bei Bedarf können Sie die Abmessungen des Videos im `WanImageToVideo`-Node ändern
  8. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung auszuführen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan-video.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan-video)

[Wan2.2 Fun Camera](https://docs.comfy.org/de/tutorials/video/wan/wan2-2-fun-camera)[InfiniteTalk](https://docs.comfy.org/de/tutorials/video/wan/wan-infinitetalk)
