---
url: https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-edit/
title: Qwen-Image-Edit in ComfyUI: Text- und Mehrbildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:42.384801+00:00
---

# Qwen-Image-Edit in ComfyUI: Text- und Mehrbildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-edit/

## Auf dieser Seite

Nach oben

  * ComfyOrg Qwen-Image-Edit Livestream
  * Qwen-Image-Edit: Beispiel für einen nativen ComfyUI-Workflow
    * Qwen Image Edit
    * 1\. Workflow-Datei
    * 2\. Modelle herunterladen
    * 3\. Den Schritten zum Abschließen des Workflows folgen
  * Qwen Image Edit 2509
    * Modelldownload



Qwen

# Qwen-Image-Edit in ComfyUI: Text- und Mehrbildbearbeitung

Seite kopierenSeite kopieren

Qwen-Image-Edit ist die Bildbearbeitungsversion von Qwen-Image: ein 20B-Modell für präzise Textbearbeitung sowie semantische und optische Änderungen.

Seite kopierenSeite kopieren

**Qwen-Image-Edit** ist die Bildbearbeitungsversion von Qwen-Image. Es wurde auf Basis des 20B-Qwen-Image-Modells weiter trainiert und erweitert damit die einzigartigen Textrendering-Fähigkeiten von Qwen-Image erfolgreich auf Bearbeitungsaufgaben, wodurch eine präzise Textbearbeitung möglich wird. Darüber hinaus speist Qwen-Image-Edit das Eingabebild sowohl in Qwen2.5-VL (für die visuelle semantische Steuerung) als auch in den VAE Encoder (für die Steuerung des visuellen Erscheinungsbilds) ein und erreicht so eine doppelte Bearbeitung von Semantik und Erscheinungsbild. **Modellfunktionen** Zu den Funktionen gehören:

  * Präzise Textbearbeitung: Qwen-Image-Edit unterstützt die zweisprachige Textbearbeitung (Chinesisch und Englisch) und ermöglicht das direkte Hinzufügen, Löschen und Ändern von Text in Bildern, während die ursprüngliche Textgröße, Schriftart und der Stil beibehalten werden.
  * Doppelte Bearbeitung von Semantik und Erscheinungsbild: Qwen-Image-Edit unterstützt nicht nur die Bearbeitung des visuellen Erscheinungsbilds auf niedriger Ebene (wie Stilübertragung, Hinzufügen, Löschen, Ändern usw.), sondern auch die visuelle semantische Bearbeitung auf hoher Ebene (wie IP-Erstellung, Objektdrehung usw.).
  * Starke Leistung über Benchmarks hinweg: Auswertungen auf mehreren öffentlichen Benchmarks zeigen, dass Qwen-Image-Edit bei Bearbeitungsaufgaben SOTA erreicht und damit ein leistungsstarkes Grundlagenmodell für die Bilderzeugung ist.

**Offizielle Links** :

  * [GitHub-Repository](https://github.com/QwenLM/Qwen-Image)
  * [Hugging Face](https://huggingface.co/Qwen/Qwen-Image-Edit)
  * [ModelScope](https://modelscope.cn/models/qwen/Qwen-Image-Edit)



## ComfyOrg Qwen-Image-Edit Livestream

## Qwen-Image-Edit: Beispiel für einen nativen ComfyUI-Workflow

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

### Qwen Image Edit

Bearbeiten Sie Bilder mit präziser zweisprachiger Textbearbeitung sowie kombinierter semantischer Bearbeitung und Bearbeitung des Erscheinungsbilds mithilfe des 20B-MMDiT-Modells von Qwen-Image-Edit. ![Vorschau des Qwen-Image-Edit-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_image_edit-1.webp)

## Auf Comfy Cloud ausführen

Führen Sie diesen Workflow ohne Einrichtung auf Cloud-GPUs aus

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach “Qwen Image Edit”

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## image_qwen_image_edit_input_image.png

`LoadImage`-Node 78 · `image_qwen_image_edit_input_image.png`

![image_qwen_image_edit_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_qwen_image_edit_input_image.png)

**Beispielausgabe**

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_qwen_image_edit_input_image.png)![Beispielausgabe von Qwen-Image-Edit](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_qwen_image_edit.jpg)

### 1\. Workflow-Datei

### 2\. Modelle herunterladen

Alle Modelle finden Sie unter [Comfy-Org/Qwen-Image_ComfyUI](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main) oder [Comfy-Org/Qwen-Image-Edit_ComfyUI](https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI) **Diffusionsmodell**

  * [qwen_image_edit_fp8_e4m3fn.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_edit_fp8_e4m3fn.safetensors)

**LoRA**

  * [Qwen-Image-Lightning-4steps-V1.0.safetensors](https://huggingface.co/lightx2v/Qwen-Image-Lightning/blob/main/Qwen-Image-Lightning-4steps-V1.0.safetensors)

**Textencoder**

  * [qwen_2.5_vl_7b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors)

**VAE**

  * [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors)

Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── qwen_image_edit_fp8_e4m3fn.safetensors
    │   ├── 📂 loras/
    │   │   └── Qwen-Image-Lightning-4steps-V1.0.safetensors
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 text_encoders/
    │       └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    

### 3\. Den Schritten zum Abschließen des Workflows folgen

![Schrittübersicht](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/qwen/qwen_image_edit.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=98a706bfa8f1578a4dfd7f2a0a415926)

  1. Modelle laden 
     * Stellen Sie sicher, dass der `Load Diffusion Model`-Node `qwen_image_edit_fp8_e4m3fn.safetensors` lädt
     * Stellen Sie sicher, dass der `Load CLIP`-Node `qwen_2.5_vl_7b_fp8_scaled.safetensors` lädt
     * Stellen Sie sicher, dass der `Load VAE`-Node `qwen_image_vae.safetensors` lädt
  2. Bilder laden 
     * Stellen Sie sicher, dass Sie im `Load Image`-Node das zu bearbeitende Bild hochladen
  3. Prompt festlegen 
     * Legen Sie den Prompt im `CLIP Text Encoder`-Node fest
  4. Der Node `Scale Image to Total Pixels` skaliert Ihr Eingabebild auf insgesamt eine Million Pixel. 
     * Hauptsächlich, um Qualitätsverluste im Ausgabebild durch überdimensionierte Eingabebilder wie 2048x2048 zu vermeiden
     * Wenn Sie die Größe Ihres Eingabebilds kennen, können Sie diesen Node mit `Ctrl+B` umgehen
  5. Wenn Sie die 4-Schritt-Lighting-LoRA verwenden möchten, um die Bildgenerierung zu beschleunigen, können Sie den `LoraLoaderModelOnly`-Node auswählen und `Ctrl+B` drücken, um ihn zu aktivieren
  6. Für die Einstellungen `steps` und `cfg` des KSampler-Nodes haben wir unter dem Node einen Hinweis hinzugefügt, mit dem Sie die optimalen Parameter testen können
  7. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen



## Qwen Image Edit 2509

Qwen-Image-Edit-2509 ist die nächste Generation von Qwen-Image-Edit. Die präzise zweisprachige Textbearbeitung des ursprünglichen Modells bleibt erhalten, dazu kommen Mehrbild-Eingaben, konsistentere Bearbeitungen über eine Bildserie hinweg und ControlNet-Unterstützung. So bearbeiten Sie ein Bild und beziehen dabei andere Bilder als Referenz ein. ![Qwen Image Edit 2509 Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_image_edit_2509-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Qwen Image Edit 2509” suchen

**Eingabematerial** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## image_qwen_image_edit_2509_input_image.png

`LoadImage` node 78 · `image_qwen_image_edit_2509_input_image.png`

### Modelldownload

**Diffusionsmodell**

  * [qwen_image_edit_2509_fp8_e4m3fn.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_edit_2509_fp8_e4m3fn.safetensors)

**LoRA (optional, für die 4-Schritt-Lightning-Beschleunigung)**

  * [Qwen-Image-Edit-2509-Lightning-4steps-V1.0-bf16.safetensors](https://huggingface.co/lightx2v/Qwen-Image-Lightning/blob/main/Qwen-Image-Edit-2509/Qwen-Image-Edit-2509-Lightning-4steps-V1.0-bf16.safetensors)

**Text-Encoder**

  * [qwen_2.5_vl_7b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors)

**VAE**

  * [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors)

**Modellspeicherort**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── qwen_image_edit_2509_fp8_e4m3fn.safetensors
    │   ├── 📂 loras/
    │   │   └── Qwen-Image-Edit-2509-Lightning-4steps-V1.0-bf16.safetensors
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 text_encoders/
    │       └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/qwen/qwen-image-edit.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/qwen/qwen-image-edit)

[Qwen-Image-2512](https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-2512)[Qwen-Image-Edit-2511](https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-edit-2511)
