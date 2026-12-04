---
url: https://docs.comfy.org/de/tutorials/video/cosmos/cosmos-predict2-video2world/
title: Cosmos Predict2 Video2World in ComfyUI: Bilder zu Video generieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:55.247917+00:00
---

# Cosmos Predict2 Video2World in ComfyUI: Bilder zu Video generieren - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/cosmos/cosmos-predict2-video2world/

## Auf dieser Seite

Nach oben

  * Cosmos Predict2 Video2World-Workflow
    * 1\. Workflow-Datei
    * 2\. Modelle manuell installieren
    * 3\. Workflow Schritt für Schritt ausführen



Cosmos

# Cosmos Predict2 Video2World in ComfyUI: Bilder zu Video generieren

Seite kopierenSeite kopieren

Erzeugen Sie mit dem NVIDIA Cosmos-Predict2 Video2World Workflow in ComfyUI physikbewusstes Video aus einem Standbild, inklusive manueller Installation.

Seite kopierenSeite kopieren

Cosmos-Predict2 ist NVIDIAs Foundation-Modell der nächsten Generation für die physische Welt und wurde speziell für hochwertige visuelle Generierungs- und Vorhersageaufgaben in Physical-AI-Szenarien entwickelt. Das Modell zeichnet sich durch außergewöhnliche physikalische Genauigkeit, Interaktivität mit der Umgebung und Detailtreue aus und ermöglicht die realistische Simulation komplexer physikalischer Phänomene und dynamischer Szenen. Cosmos-Predict2 unterstützt verschiedene Generierungsmethoden, darunter Text zu Bild (Text2Image) und Video-to-World (Video2World), und wird vielfach in der industriellen Simulation, im autonomen Fahren, in der Stadtplanung, in der wissenschaftlichen Forschung und in weiteren Bereichen eingesetzt. Es dient als grundlegendes Werkzeug, um die tiefe Integration von intelligenter Vision und der physischen Welt voranzutreiben.

## GitHub

Quellcode und Dokumentation zu Cosmos-Predict2

## Hugging Face

Modellsammlung zu Cosmos-Predict2

Diese Anleitung führt Sie durch die **Video2World** -Generierung in ComfyUI. Für den Text-zu-Bild-Bereich lesen Sie bitte den folgenden Abschnitt:

## Cosmos Predict2 Text zu Bild

Cosmos-Predict2 für die Text-zu-Bild-Generierung verwenden

## Auf Comfy Cloud ausführen

Führen Sie Cosmos-Predict2 Workflows auf Comfy Cloud mit leistungsstarken GPUs aus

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

## Cosmos Predict2 Video2World-Workflow

Beim Testen der 2B-Version werden etwa 16GB VRAM benötigt.

### 1\. Workflow-Datei

Bitte laden Sie das folgende Video herunter und ziehen Sie es in ComfyUI, um den Workflow zu laden. Der Workflow enthält bereits eingebettete Download-Links für die Modelle.

## Auf Comfy Cloud ausführen

Diesen Workflow auf Comfy Cloud mit vorinstallierten Modellen ausführen

## Workflow-Datei herunterladen

Die Workflow-Datei im JSON-Format herunterladen

Bitte laden Sie das folgende Bild als Eingabe herunter: ![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/video/cosmos/predict2/input.png)

### 2\. Modelle manuell installieren

Wenn der Modelldownload nicht erfolgreich war, können Sie die Modelle in diesem Abschnitt selbst manuell herunterladen. **Diffusionsmodell**

## Diffusionsmodell

cosmos_predict2_2B_video2world_480p_16fps.safetensors

Weitere Gewichte finden Sie zum Herunterladen unter [Cosmos_Predict2_repackaged](https://huggingface.co/Comfy-Org/Cosmos_Predict2_repackaged). **Textencoder**

## Textencoder

oldt5_xxl_fp8_e4m3fn_scaled.safetensors

**VAE**

## VAE

wan_2.1_vae.safetensors

Speicherort der Dateien
    
    
    📂 ComfyUI/
    ├──📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └─── cosmos_predict2_2B_video2world_480p_16fps.safetensors
    │   ├── 📂 text_encoders/
    │   │   └─── oldt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   └── 📂 vae/
    │       └──  wan_2.1_vae.safetensors
    

### 3\. Workflow Schritt für Schritt ausführen

![Schritt-für-Schritt-Anleitung für den Workflow](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/cosmos/cosmos_predict2_2B_video2world_480p_16fps_step_guide.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=ea0b6deafa617381a38a57ccb3c92014) Bitte folgen Sie den Schritten im Bild, um den Workflow auszuführen:

  1. Stellen Sie sicher, dass im Node `Load Diffusion Model` die Datei `cosmos_predict2_2B_video2world_480p_16fps.safetensors` geladen ist
  2. Stellen Sie sicher, dass im Node `Load CLIP` die Datei `oldt5_xxl_fp8_e4m3fn_scaled.safetensors` geladen ist
  3. Stellen Sie sicher, dass im Node `Load VAE` die Datei `wan_2.1_vae.safetensors` geladen ist
  4. Laden Sie das bereitgestellte Eingabebild im Node `Load Image` hoch
  5. (Optional) Wenn Sie das erste und das letzte Frame steuern möchten, aktivieren Sie mit dem Tastenkürzel `Ctrl(cmd) + B` die Eingabe für das letzte Frame
  6. (Optional) Sie können die Prompts im Node `ClipTextEncode` ändern
  7. (Optional) Ändern Sie die Größe und die Frame-Anzahl im Node `CosmosPredict2ImageToVideoLatent`
  8. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie das Tastenkürzel `Ctrl(cmd) + Enter`, um den Workflow auszuführen
  9. Sobald die Generierung abgeschlossen ist, wird das Video automatisch im Verzeichnis `ComfyUI/output/` gespeichert; Sie können es auch im Node `save video` in der Vorschau ansehen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/cosmos/cosmos-predict2-video2world.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/cosmos/cosmos-predict2-video2world)

[HunyuanVideo 1.5](https://docs.comfy.org/de/tutorials/video/hunyuan/hunyuan-video-1-5)[Kandinsky 5.0](https://docs.comfy.org/de/tutorials/video/kandinsky/kandinsky-5)
