---
url: https://docs.comfy.org/de/tutorials/video/wan/fun-camera/
title: Wan2.1 Fun Camera in ComfyUI: Videogenerierung mit Kamerabewegung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:56.136460+00:00
---

# Wan2.1 Fun Camera in ComfyUI: Videogenerierung mit Kamerabewegung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/fun-camera/

## Auf dieser Seite

Nach oben

  * Über Wan2.1 Fun Camera
  * Modelle installieren
    * Diffusionsmodelle
    * Text-Encoder
    * VAE
    * CLIP Vision
  * ComfyUI Wan2.1 Fun Camera 1.3B Workflow
    * Wan 2.1 Fun Camera 1.3B
    * 3\. Den Workflow Schritt für Schritt abschließen
  * ComfyUI Wan2.1 Fun Camera 14B Workflow
    * Wan 2.1 Fun Camera 14B
  * Leistungsreferenz



Wan2.1

# Wan2.1 Fun Camera in ComfyUI: Videogenerierung mit Kamerabewegung

Seite kopierenSeite kopieren

Erzeugen Sie mit Wan2.1 Fun Camera in ComfyUI Videos, deren Kamera Ihrer Vorgabe folgt – als 1.3B- und 14B-Version, 512 bis 1024 px, bis zu 81 Frames.

Seite kopierenSeite kopieren

Wan2.1 Fun Camera ist ein Modell zur Videogenerierung mit Kamerabewegung aus Alibabas VideoX-Fun-Projekt, das in ComfyUI nativ unterstützt wird. Es generiert Videos, deren Kamerabewegung Ihren Steuerbedingungen folgt, sodass Sie die Kamerabewegung in der Ausgabe steuern können, statt jede Aufnahme im Prompt beschreiben zu müssen. Das Modell gehört zur Wan2.1-Fun-Familie und ist in zwei Größen erhältlich: die 1.3B-Version (etwa 19 GB) für ressourcenschonende lokale Ausführungen und die 14B-Version (etwa 47 GB) für Ausgaben mit höherer Wiedergabetreue. Beide unterstützen die Videovorhersage in mehreren Auflösungen bei 512, 768 und 1024 Pixeln, sind mit 16 Bildern pro Sekunde für bis zu 81 Bilder (etwa 5 Sekunden) trainiert und akzeptieren mehrsprachige Prompts. Die Gewichte werden unter der Apache-2.0-Lizenz veröffentlicht.

## Über Wan2.1 Fun Camera

**Wan2.1 Fun Camera** ist ein vom Alibaba-Team veröffentlichtes Projekt zur Videogenerierung, das sich darauf konzentriert, die Videogenerierung über Kamerabewegungen zu steuern. **Modellgewichte herunterladen** :

  * [14B-Version](https://huggingface.co/alibaba-pai/Wan2.1-Fun-V1.1-14B-Control-Camera)
  * [1.3B-Version](https://huggingface.co/alibaba-pai/Wan2.1-Fun-V1.1-1.3B-Control-Camera)

**Code-Repository** : [VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun) **ComfyUI unterstützt das Modell Wan2.1 Fun Camera jetzt nativ**.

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

## Modelle installieren

Diese Modelle müssen nur einmal installiert werden. Zusätzlich sind die Download-Informationen für die Modelle in den entsprechenden Workflow-Bildern enthalten, sodass Sie Ihre bevorzugte Art des Downloads wählen können. Alle folgenden Modelle finden Sie unter [Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged)

### Diffusionsmodelle

Wählen Sie entweder 1.3B oder 14B:

## wan2.1_fun_camera_v1.1_1.3B_bf16.safetensors

Wan2.1 Fun Camera 1.3B Diffusionsmodell

## wan2.1_fun_camera_v1.1_14B_bf16.safetensors

Wan2.1 Fun Camera 14B Diffusionsmodell

Wenn Sie bereits Modelle aus dem Wan2.1-Umfeld verwendet haben, sollten Sie die folgenden Modelle schon haben. Falls nicht, laden Sie sie bitte herunter:

### Text-Encoder

Wählen Sie eine der folgenden Optionen:

## umt5_xxl_fp16.safetensors

Text-Encoder mit voller Präzision

## umt5_xxl_fp8_e4m3fn_scaled.safetensors

FP8-quantisierter Text-Encoder (empfohlen für weniger VRAM)

### VAE

## wan_2.1_vae.safetensors

Wan2.1 VAE-Modell

### CLIP Vision

## clip_vision_h.safetensors

CLIP-Vision-Encoder

Speicherort der Dateien:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │ ├── 📂 diffusion_models/
    │ │   ├── wan2.1_fun_camera_v1.1_1.3B_bf16.safetensors # 1.3B version
    │ │   └── wan2.1_fun_camera_v1.1_14B_bf16.safetensors # 14B version
    │ ├── 📂 text_encoders/
    │ │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │ ├── 📂 vae/
    │ │   └── wan_2.1_vae.safetensors
    │ └── 📂 clip_vision/
    │     └── clip_vision_h.safetensors
    

## ComfyUI Wan2.1 Fun Camera 1.3B Workflow

### Wan 2.1 Fun Camera 1.3B

Generieren Sie dynamische Videos mit filmischen Kamerabewegungen mithilfe des Modells Wan 2.1 Fun Camera 1.3B. ![Vorschau des Wan 2.1 Fun Camera 1.3B Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2.1_fun_camera_v1.1_1.3B-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Wan 2.1 Fun Camera 1.3B“

Laden Sie das folgende Video herunter und ziehen Sie es in ComfyUI, um den entsprechenden Workflow zu laden:

Wenn Sie die 14B-Version verwenden möchten, ersetzen Sie einfach die Modelldatei durch die 14B-Version. Beachten Sie jedoch die VRAM-Anforderungen.

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## video_wan2.1_fun_camera_v1.1_1.3B_start_image.jpg

`LoadImage`-Node 52 · `video_wan2.1_fun_camera_v1.1_1.3B_start_image.jpg`

![video_wan2.1_fun_camera_v1.1_1.3B_start_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/video_wan2.1_fun_camera_v1.1_1.3B_start_image.jpg)

### 3\. Den Workflow Schritt für Schritt abschließen

![Schritte im Wan2.1 Fun Camera Workflow](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2-1-fun-camera-1-3b-step-guide.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=f6fb10f8a36cb9036a66e1e99986c641)

  1. Stellen Sie sicher, dass die richtige Version der Modelldatei geladen ist: 
     * 1.3B-Version: `wan2.1_fun_camera_v1.1_1.3B_bf16.safetensors`
     * 14B-Version: `wan2.1_fun_camera_v1.1_14B_bf16.safetensors`
  2. Stellen Sie sicher, dass im `Load CLIP`-Node `umt5_xxl_fp8_e4m3fn_scaled.safetensors` geladen ist
  3. Stellen Sie sicher, dass im `Load VAE`-Node `wan_2.1_vae.safetensors` geladen ist
  4. Stellen Sie sicher, dass im `Load CLIP Vision`-Node `clip_vision_h.safetensors` geladen ist
  5. Laden Sie das Startbild in den `Load Image`-Node hoch
  6. Passen Sie den Prompt an, wenn Sie Ihr eigenes Eingabebild verwenden
  7. Legen Sie die Kamerabewegung im `WanCameraEmbedding`-Node fest
  8. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Generierung auszuführen



## ComfyUI Wan2.1 Fun Camera 14B Workflow

### Wan 2.1 Fun Camera 14B

Generieren Sie hochwertige Videos mit erweiterter Kamerasteuerung mithilfe des vollständigen 14B-Modells. ![Vorschau des Workflows Wan 2.1 Fun Camera 14B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2.1_fun_camera_v1.1_14B-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 2.1 Fun Camera 14B“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## video_wan2.1_fun_camera_v1.1_14B_start_image.jpg

`LoadImage`-Node 52 · `video_wan2.1_fun_camera_v1.1_14B_start_image.jpg`

![video_wan2.1_fun_camera_v1.1_14B_start_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/video_wan2.1_fun_camera_v1.1_14B_start_image.jpg)

## Leistungsreferenz

**1.3B-Version** :

  * Eine 512x512-Auflösung auf einer RTX 4090 dauert etwa 72 Sekunden, um 81 Frames zu generieren

**14B-Version** :

  * Bei einer RTX4090 mit 24 GB VRAM kann es beim Generieren einer 512x512-Auflösung zu unzureichendem Speicher kommen; auch auf einer A100 sind bei größeren Auflösungen Speicherprobleme aufgetreten



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/fun-camera.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/fun-camera)

[Wan2.1 Fun Control](https://docs.comfy.org/de/tutorials/video/wan/fun-control)[Wan2.1 Fun InP](https://docs.comfy.org/de/tutorials/video/wan/fun-inp)
