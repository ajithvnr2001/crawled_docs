---
url: https://docs.comfy.org/de/tutorials/video/hunyuan/hunyuan-video/
title: ComfyUI Hunyuan Video Beispiele - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:55.186409+00:00
---

# ComfyUI Hunyuan Video Beispiele - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/hunyuan/hunyuan-video/

## Auf dieser Seite

Nach oben

  * Gemeinsame Modelle für alle Workflows
  * Workflow für Hunyuan Text zu Video
    * 1\. Workflow
    * 2\. Modelle manuell installieren
    * 3\. Workflow ausführen
  * Workflow für Hunyuan Bild zu Video
    * Gemeinsames Modell für die Versionen v1 und v2
    * V1-„concat“-Bild-zu-Video-Workflow
    * 1\. Workflow und Assets
    * 2\. Zugehörige Modelle manuell installieren
    * 3\. Schritte zum Ausführen des Workflows
    * v2 „replace“ Workflow für Bild zu Video
    * 1\. Workflow und Assets
    * 2\. Zugehörige Modelle manuell installieren
    * 3\. Workflow ausführen
  * Selbst ausprobieren



Hunyuan

# ComfyUI Hunyuan Video Beispiele

Seite kopierenSeite kopieren

Erzeugen Sie mit dem 13B-Hunyuan-Video von Tencent in ComfyUI Video aus Text oder einem Bild, inklusive Modelldownloads und beider offizieller Workflows.

Seite kopierenSeite kopieren

Die Hunyuan Video-Serie wird von [Tencent](https://huggingface.co/tencent) entwickelt und als Open Source veröffentlicht. Sie zeichnet sich durch eine hybride Architektur aus, die sowohl Text zu Video als auch Bild zu Video mit einer Parametergröße von 13B unterstützt. Technische Merkmale:

  * **Kernarchitektur:** Verwendet eine DiT-Architektur (Diffusion Transformer) ähnlich Sora, die Text-, Bild- und Bewegungsinformationen effektiv fusioniert, um Konsistenz, Qualität und Ausrichtung zwischen den generierten Videoframes zu verbessern. Ein einheitlicher Full-Attention-Mechanismus ermöglicht Kameraübergänge zwischen mehreren Ansichten und gewährleistet gleichzeitig die Konsistenz des Motivs.
  * **3D VAE:** Der benutzerdefinierte 3D VAE komprimiert Videos in einen kompakten Latent-Raum, wodurch die Generierung von Bild zu Video effizienter wird.
  * **Überlegene Ausrichtung von Bild, Video und Text:** Durch MLLM-Text-Encoder, die sich sowohl bei der Bild- als auch bei der Videogenerierung auszeichnen, werden Textanweisungen besser befolgt, Details erfasst und komplexe Schlussfolgerungen gezogen.

Mehr erfahren Sie in den offiziellen Repositories: [Hunyuan Video](https://github.com/Tencent/HunyuanVideo) und [Hunyuan Video-I2V](https://github.com/Tencent/HunyuanVideo-I2V). Diese Anleitung zeigt Ihnen Schritt für Schritt, wie Sie in ComfyUI sowohl Workflows für Text zu Video als auch für Bild zu Video einrichten.

Die Workflow-Bilder in dieser Anleitung enthalten Metadaten mit Download-Informationen zu den Modellen.Ziehen Sie sie einfach in ComfyUI oder verwenden Sie das Menü `Workflows` -> `Open (ctrl+o)`, um den entsprechenden Workflow zu laden. Sie werden dann aufgefordert, die erforderlichen Modelle herunterzuladen.Alternativ bietet diese Anleitung direkte Modell-Links, falls automatische Downloads fehlschlagen oder Sie nicht die Desktop-Version verwenden. Alle Modelle stehen [hier](https://huggingface.co/Comfy-Org/HunyuanVideo_repackaged/tree/main/split_files) zum Herunterladen zur Verfügung.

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

## Gemeinsame Modelle für alle Workflows

Die folgenden Modelle werden sowohl in Text-zu-Video- als auch in Bild-zu-Video-Workflows verwendet. Laden Sie sie herunter und speichern Sie sie in den angegebenen Verzeichnissen:

## Textencoder: clip_l.safetensors

Speichern unter ComfyUI/models/text_encoders

## Textencoder: llava_llama3_fp8_scaled.safetensors

Speichern unter ComfyUI/models/text_encoders

## VAE: hunyuan_video_vae_bf16.safetensors

Speichern unter ComfyUI/models/vae

Speicherort:
    
    
    ComfyUI/
    ├── models/
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors
    │   │   └── llava_llama3_fp8_scaled.safetensors
    │   └── vae/
    │       └── hunyuan_video_vae_bf16.safetensors
    

## Workflow für Hunyuan Text zu Video

Hunyuan Text zu Video wurde im Dezember 2024 als Open Source veröffentlicht und unterstützt die Generierung von 5-sekündigen Kurzvideos anhand natürlichsprachlicher Beschreibungen auf Chinesisch und Englisch.

### 1\. Workflow

Laden Sie das untenstehende Workflow-Bild herunter und ziehen Sie es in ComfyUI, um den Workflow zu laden: ![ComfyUI-Workflow: Hunyuan Text-to-Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/hunyuan_video_text_to_video-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Hunyuan Video“ suchen

### 2\. Modelle manuell installieren

## Diffusionsmodell: hunyuan_video_t2v_720p_bf16.safetensors

Nach ComfyUI/models/diffusion_models speichern

Stellen Sie sicher, dass sich alle diese Modelldateien an den richtigen Orten befinden:
    
    
    ComfyUI/
    ├── models/
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors                       // Gemeinsames Modell
    │   │   └── llava_llama3_fp8_scaled.safetensors      // Gemeinsames Modell
    │   ├── vae/
    │   │   └── hunyuan_video_vae_bf16.safetensors       // Gemeinsames Modell
    │   └── diffusion_models/
    │       └── hunyuan_video_t2v_720p_bf16.safetensors  // T2V-Modell
    

### 3\. Workflow ausführen

![ComfyUI Hunyuan Video T2V-Workflow](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/advanced/hunyuanvideo/flow_diagram_t2v.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=8cf9db23e82c1c31702966878d7d6326)

  1. Stellen Sie sicher, dass der Node `DualCLIPLoader` diese Modelle geladen hat: 
     * clip_name1: clip_l.safetensors
     * clip_name2: llava_llama3_fp8_scaled.safetensors
  2. Stellen Sie sicher, dass der Node `Load Diffusion Model` `hunyuan_video_t2v_720p_bf16.safetensors` geladen hat
  3. Stellen Sie sicher, dass der Node `Load VAE` `hunyuan_video_vae_bf16.safetensors` geladen hat
  4. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen



Wenn der Parameter `length` im Node `EmptyHunyuanLatentVideo` auf 1 gesetzt ist, kann das Modell ein statisches Bild generieren.

## Workflow für Hunyuan Bild zu Video

Das Modell Hunyuan Image-to-Video wurde am 6. März 2025 als Open Source veröffentlicht, basierend auf dem HunyuanVideo-Framework. Es wandelt statische Bilder in glatte, hochwertige Videos um und stellt außerdem LoRA-Trainingscode bereit, um spezielle Videoeffekte wie Haarwachstum, Objektverwandlung und mehr anzupassen. Derzeit gibt es das Modell Hunyuan Image-to-Video in zwei Versionen:

  * v1 „concat“: Bessere Bewegungsflüssigkeit, aber geringere Treue zur Bildvorgabe
  * v2 „replace“: Einen Tag nach v1 aktualisiert, mit besserer Bildführung, aber scheinbar weniger dynamisch als v1



v1 „concat“

![HunyuanVideo v1](https://comfyanonymous.github.io/ComfyUI_examples/hunyuan_video/hunyuan_video_image_to_video.webp)

v2 „replace“

![HunyuanVideo v2](https://comfyanonymous.github.io/ComfyUI_examples/hunyuan_video/hunyuan_video_image_to_video_v2.webp)

### Gemeinsames Modell für die Versionen v1 und v2

## CLIP Vision: llava_llama3_vision.safetensors

Nach ComfyUI/models/clip_vision speichern

### V1-„concat“-Bild-zu-Video-Workflow

#### 1\. Workflow und Assets

Laden Sie das Workflow-Bild unten herunter und ziehen Sie es in ComfyUI, um den Workflow zu laden: ![ComfyUI Workflow - Hunyuan Bild-zu-Video v1](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/hunyuan-video/i2v/v1_robot.webp)

## Workflow herunterladen

Laden Sie das Workflow-Bild herunter und ziehen Sie es in ComfyUI

Laden Sie das folgende Bild herunter und verwenden Sie es als Startbild für die Bild-zu-Video-Generierung:

## Startbild: robot-ballet.png

Speichern Sie es und verwenden Sie es als Eingabebild für die I2V-Generierung

#### 2\. Zugehörige Modelle manuell installieren

## Diffusionsmodell: hunyuan_video_image_to_video_720p_bf16.safetensors

In ComfyUI/models/diffusion_models speichern

Stellen Sie sicher, dass sich alle diese Modelldateien an den richtigen Orten befinden:
    
    
    ComfyUI/
    ├── models/
    │   ├── clip_vision/
    │   │   └── llava_llama3_vision.safetensors                     // Gemeinsam genutztes I2V-Modell
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors                                  // Gemeinsam genutztes Modell
    │   │   └── llava_llama3_fp8_scaled.safetensors                 // Gemeinsam genutztes Modell
    │   ├── vae/
    │   │   └── hunyuan_video_vae_bf16.safetensors                  // Gemeinsam genutztes Modell
    │   └── diffusion_models/
    │       └── hunyuan_video_image_to_video_720p_bf16.safetensors  // Modell der I2V-Version v1 „concat“
    

#### 3\. Schritte zum Ausführen des Workflows

![ComfyUI Hunyuan Video I2V v1-Workflow](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/advanced/hunyuanvideo/flow_diagram_i2v_v1.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=66d1fd271cc2a45a4fbcd92850074912)

  1. Stellen Sie sicher, dass `DualCLIPLoader` diese Modelle geladen hat: 
     * clip_name1: clip_l.safetensors
     * clip_name2: llava_llama3_fp8_scaled.safetensors
  2. Stellen Sie sicher, dass `Load CLIP Vision` das Modell `llava_llama3_vision.safetensors` geladen hat
  3. Stellen Sie sicher, dass `Load Image Model` das Modell `hunyuan_video_image_to_video_720p_bf16.safetensors` geladen hat
  4. Stellen Sie sicher, dass `Load VAE` den Wert `vae_name: hunyuan_video_vae_bf16.safetensors` geladen hat
  5. Stellen Sie sicher, dass `Load Diffusion Model` das Modell `hunyuan_video_image_to_video_720p_bf16.safetensors` geladen hat
  6. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen



### v2 „replace“ Workflow für Bild zu Video

Der v2-Workflow ist im Wesentlichen derselbe wie der v1-Workflow. Sie müssen lediglich das **replace** -Modell herunterladen und im Node `Load Diffusion Model` verwenden.

#### 1\. Workflow und Assets

Laden Sie das Workflow-Bild unten herunter und ziehen Sie es in ComfyUI, um den Workflow zu laden: ![ComfyUI-Workflow für Hunyuan Bild zu Video v2](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/hunyuan-video/i2v/v2_fennec_gril.webp)

## Workflow herunterladen

Laden Sie das Workflow-Bild herunter und ziehen Sie es in ComfyUI.

Laden Sie das Bild unten herunter und verwenden Sie es als Startbild für die Bild-zu-Video-Generierung:

## Startbild: flux_dev_example.png

Speichern Sie das Bild und verwenden Sie es als Eingabebild für die I2V-Generierung.

#### 2\. Zugehörige Modelle manuell installieren

## Diffusionsmodell: hunyuan_video_v2_replace_image_to_video_720p_bf16.safetensors

Unter ComfyUI/models/diffusion_models speichern

Stellen Sie sicher, dass sich alle diese Modelldateien an den richtigen Speicherorten befinden:
    
    
    ComfyUI/
    ├── models/
    │   ├── clip_vision/
    │   │   └── llava_llama3_vision.safetensors                                // Gemeinsam genutztes I2V-Modell
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors                                             // Gemeinsam genutztes Modell
    │   │   └── llava_llama3_fp8_scaled.safetensors                            // Gemeinsam genutztes Modell
    │   ├── vae/
    │   │   └── hunyuan_video_vae_bf16.safetensors                             // Gemeinsam genutztes Modell
    │   └── diffusion_models/
    │       └── hunyuan_video_v2_replace_image_to_video_720p_bf16.safetensors  // Modell der Version V2 „replace“
    

#### 3\. Workflow ausführen

![ComfyUI Hunyuan Video I2V v2-Workflow](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/advanced/hunyuanvideo/flow_diagram_i2v_v2.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=f26ddd8edc837fbf9d2bb4f6459a82ee)

  1. Stellen Sie sicher, dass der Node `DualCLIPLoader` die folgenden Modelle geladen hat: 
     * clip_name1: clip_l.safetensors
     * clip_name2: llava_llama3_fp8_scaled.safetensors
  2. Stellen Sie sicher, dass der Node `Load CLIP Vision` die Datei `llava_llama3_vision.safetensors` geladen hat.
  3. Stellen Sie sicher, dass der Node `Load Image Model` die Datei `hunyuan_video_image_to_video_720p_bf16.safetensors` geladen hat.
  4. Stellen Sie sicher, dass der Node `Load VAE` die Datei `hunyuan_video_vae_bf16.safetensors` geladen hat.
  5. Stellen Sie sicher, dass der Node `Load Diffusion Model` die Datei `hunyuan_video_v2_replace_image_to_video_720p_bf16.safetensors` geladen hat.
  6. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen.



## Selbst ausprobieren

Hier finden Sie einige Bilder und Prompts, die wir bereitstellen. Verwenden Sie sie unverändert oder passen Sie sie an, um Ihr eigenes Video zu erstellen. ![Beispiel](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/advanced/hunyuanvideo/humanoid_android_dressed_in_a_flowing.png?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=16d6b0ea15e14c74e8d2e5bfacfe4bf8)
    
    
    Futuristic robot dancing ballet, dynamic motion, fast motion, fast shot, moving scene
    

* * *

![Beispiel](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/advanced/hunyuanvideo/samurai.png?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=f8a76a691a7a9ebda088941350538375)
    
    
    Samurai waving sword and hitting the camera. camera angle movement, zoom in, fast scene, super fast, dynamic
    

* * *

![Beispiel](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/advanced/hunyuanvideo/a_flying_car.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=aa2ce4f30c4d367170a8a696e62a7c7e)
    
    
    flying car fastly moving and flying through the city
    

* * *

![Beispiel](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/advanced/hunyuanvideo/cyber_car_race.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=875b086bd33ac131bda4fe6c718b9bc7)
    
    
    cyberpunk car race in night city, dynamic, super fast, fast shot
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/hunyuan/hunyuan-video.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/hunyuan/hunyuan-video)

[Bernini-R](https://docs.comfy.org/de/tutorials/video/bytedance/bernini-r)[HunyuanVideo 1.5](https://docs.comfy.org/de/tutorials/video/hunyuan/hunyuan-video-1-5)
