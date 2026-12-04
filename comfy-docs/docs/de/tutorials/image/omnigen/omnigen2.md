---
url: https://docs.comfy.org/de/tutorials/image/omnigen/omnigen2/
title: OmniGen2 in ComfyUI: Text zu Bild und instruktionsbasierte Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:41.742508+00:00
---

# OmniGen2 in ComfyUI: Text zu Bild und instruktionsbasierte Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/omnigen/omnigen2/

## Auf dieser Seite

Nach oben

  * OmniGen2-Modell herunterladen
  * ComfyUI OmniGen2 Text-zu-Bild-Workflow
    * OmniGen2: Text zu Bild
    * 1\. Workflow-Datei herunterladen
    * 2\. Den Workflow Schritt für Schritt durchführen
  * ComfyUI OmniGen2 Workflow zur Bildbearbeitung
    * OmniGen2 Bildbearbeitung
    * 1\. Workflow-Datei herunterladen
    * 2\. Workflow Schritt für Schritt abschließen
    * 3\. Weitere Hinweise zum Workflow



Bild

# OmniGen2 in ComfyUI: Text zu Bild und instruktionsbasierte Bildbearbeitung

Seite kopierenSeite kopieren

OmniGen2 in ComfyUI für Text zu Bild und instruktionsbasierte Bildbearbeitung: 3B-Qwen2.5-VL-Encoder trifft auf 4B-Diffusion-Transformer.

Seite kopierenSeite kopieren

OmniGen2 ist ein einheitliches multimodales Open-Source-Generierungsmodell des Forschungsteams von [VectorSpaceLab](https://github.com/VectorSpaceLab/OmniGen2). Ein einziger Gewichtssatz übernimmt die Text-zu-Bild-Generierung, anweisungsgesteuerte Bildbearbeitung und subjektgesteuerte In-Context-Generierung. ComfyUI unterstützt OmniGen2 nativ, sodass alle drei Aufgaben lokal über die offiziellen Beispiel-Workflows ausgeführt werden. Das Modell kombiniert ein eingefrorenes 3B-Vision-Language-Modell Qwen2.5-VL mit einem separaten 4B-Diffusionstransformer und kommt insgesamt auf etwa 7B Parameter. Das Vision-Language-Modell liest Ihre Referenzbilder und Ihre schriftlichen Anweisungen, und der Diffusionstransformer wandelt dieses Verständnis in Pixel um. Da beide Pfade ihre eigenen Parameter und ihren eigenen Bild-Tokenizer behalten, bewahrt OmniGen2 seine Fähigkeit zum visuellen Verständnis und hält die Bildqualität hoch. ComfyUI enthält zwei offizielle Workflows für das Modell: Text zu Bild sowie Bildbearbeitung anhand von Anweisungen in natürlicher Sprache wie „Ändern Sie das Kleid in Blau“. Der Workflow zur Bildbearbeitung übernimmt außerdem die Komposition mehrerer Bilder und kombiniert Personen, Referenzobjekte und Szenen aus mehreren Eingabebildern.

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

**Modell-Highlights** :

  * **Visuelles Verständnis** : Liest und analysiert Bildinhalte mithilfe des Qwen2.5-VL-Basismodells
  * **Text-zu-Bild-Generierung** : Erzeugt hochgetreue Bilder aus Text-Prompts
  * **Anweisungsgesteuerte Bildbearbeitung** : Nimmt komplexe Bearbeitungen anhand von Anweisungen in natürlicher Sprache vor
  * **In-Context-Generierung** : Kombiniert Personen, Referenzobjekte und Szenen aus mehreren Eingaben zu neuen Bildern

**Technische Merkmale** :

  * **Zweipfad-Architektur** : 3B-Textmodell Qwen2.5-VL sowie ein unabhängiger 4B-Diffusionstransformer
  * **Omni-RoPE-Positionskodierung** : Räumliche Positionierung mehrerer Bilder und Unterscheidung ihrer Identitäten
  * **Entkopplung der Parameter** : Verhindert, dass die autoregressive Textgenerierung die Bildqualität beeinträchtigt
  * **Text im Bild** : Erzeugt lesbaren Textinhalt im generierten Bild



## OmniGen2-Modell herunterladen

Da dieser Artikel verschiedene Workflows behandelt, sind die zugehörigen Modelldateien und Speicherorte im Folgenden aufgeführt. Die Informationen zum Herunterladen der Modelldateien sind ebenfalls in den entsprechenden Workflows enthalten: **Diffusionsmodelle**

  * [omnigen2_fp16.safetensors](https://huggingface.co/Comfy-Org/Omnigen2_ComfyUI_repackaged/blob/main/split_files/diffusion_models/omnigen2_fp16.safetensors)

**VAE**

  * [ae.safetensors](https://huggingface.co/Comfy-Org/Lumina_Image_2.0_Repackaged/blob/main/split_files/vae/ae.safetensors)

**Text-Encoder**

  * [qwen_2.5_vl_fp16.safetensors](https://huggingface.co/Comfy-Org/Omnigen2_ComfyUI_repackaged/blob/main/split_files/text_encoders/qwen_2.5_vl_fp16.safetensors)

Speicherort der Dateien:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── omnigen2_fp16.safetensors
    │   ├── 📂 vae/
    │   │   └── ae.safetensors
    │   └── 📂 text_encoders/
    │       └── qwen_2.5_vl_fp16.safetensors
    

## ComfyUI OmniGen2 Text-zu-Bild-Workflow

### OmniGen2: Text zu Bild

Erzeugen Sie hochwertige Bilder aus Text-Prompts mit dem einheitlichen multimodalen 7B-Modell von OmniGen2 mit Dual-Path-Architektur. ![Vorschau des OmniGen2 Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_omnigen2_t2i-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow direkt in Comfy Cloud öffnen und ausführen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “OmniGen2: Text to Image” suchen

**Beispielausgabe** ![Beispielausgabe von OmniGen2 für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_omnigen2_t2i.png)

### 1\. Workflow-Datei herunterladen

### 2\. Den Workflow Schritt für Schritt durchführen

![Anleitung zum Workflow in Schritten](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/omnigen/omnigen2_t2i_step_guide.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=0811f0f5d6dbe974749752b85fa7e3b9) Bitte folgen Sie den nummerierten Schritten im Bild, um jeden Schritt einzeln zu bestätigen und einen reibungslosen Ablauf des entsprechenden Workflows sicherzustellen:

  1. **Hauptmodell laden** : Stellen Sie sicher, dass der Node `Load Diffusion Model` `omnigen2_fp16.safetensors` lädt
  2. **Text-Encoder laden** : Stellen Sie sicher, dass der Node `Load CLIP` `qwen_2.5_vl_fp16.safetensors` lädt
  3. **VAE laden** : Stellen Sie sicher, dass der Node `Load VAE` `ae.safetensors` lädt
  4. **Bildabmessungen festlegen** : Legen Sie die Abmessungen des generierten Bildes im Node `EmptySD3LatentImage` fest (empfohlen: 1024x1024)
  5. **Prompts eingeben** : 
     * Geben Sie den positiven Prompt im ersten Node `CLipTextEncode` ein (Inhalt, der im Bild erscheinen soll)
     * Geben Sie den negativen Prompt im zweiten Node `CLipTextEncode` ein (Inhalt, der nicht im Bild erscheinen soll)
  6. **Generierung starten** : Klicken Sie auf die Schaltfläche `Queue Prompt` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Text-zu-Bild-Generierung auszuführen
  7. **Ergebnisse ansehen** : Nach Abschluss der Generierung werden die entsprechenden Bilder automatisch im Verzeichnis `ComfyUI/output/` gespeichert, und Sie können sie auch im Node `SaveImage` in der Vorschau ansehen



## ComfyUI OmniGen2 Workflow zur Bildbearbeitung

OmniGen2 bietet umfangreiche Möglichkeiten zur Bildbearbeitung und unterstützt das Hinzufügen von Text zu Bildern.

### OmniGen2 Bildbearbeitung

Bearbeiten Sie Bilder mit Anweisungen in natürlicher Sprache. Nutzen Sie dabei die erweiterten Bildbearbeitungsfunktionen und die Unterstützung für Textdarstellung von OmniGen2. ![Vorschau des OmniGen2-Workflows zur Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_omnigen2_image_edit-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow direkt in Comfy Cloud öffnen und ausführen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „OmniGen2 Image Edit“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## image_omnigen2_image_edit_input_image.png

`LoadImage`-Node 16 · `image_omnigen2_image_edit_input_image.png`

![image_omnigen2_image_edit_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_omnigen2_image_edit_input_image.png)

**Beispielausgabe**

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_omnigen2_image_edit_input_image.png)![Beispielausgabe der OmniGen2-Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_omnigen2_image_edit.png)

### 1\. Workflow-Datei herunterladen

### 2\. Workflow Schritt für Schritt abschließen

![Leitfaden zu den Workflow-Schritten](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/omnigen/omnigen2_image_edit_step_guide.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=09899794b2d041a8c0e0775da557684a)

  1. **Hauptmodell laden** : Stellen Sie sicher, dass der Node `Load Diffusion Model` die Datei `omnigen2_fp16.safetensors` lädt
  2. **Text-Encoder laden** : Stellen Sie sicher, dass der Node `Load CLIP` die Datei `qwen_2.5_vl_fp16.safetensors` lädt
  3. **VAE laden** : Stellen Sie sicher, dass der Node `Load VAE` die Datei `ae.safetensors` lädt
  4. **Bild hochladen** : Laden Sie das bereitgestellte Bild im Node `Load Image` hoch
  5. **Prompts eingeben** : 
     * Geben Sie die positiven Prompts im ersten Node `CLipTextEncode` ein (Inhalte, die im Bild erscheinen sollen)
     * Geben Sie die negativen Prompts im zweiten Node `CLipTextEncode` ein (Inhalte, die nicht im Bild erscheinen sollen)
  6. **Generierung starten** : Klicken Sie auf die Schaltfläche `Queue Prompt` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Text-zu-Bild-Generierung auszuführen
  7. **Ergebnisse anzeigen** : Nach Abschluss der Generierung werden die entsprechenden Bilder automatisch im Verzeichnis `ComfyUI/output/` gespeichert. Sie können sie sich auch im Node `SaveImage` als Vorschau ansehen



### 3\. Weitere Hinweise zum Workflow

  * Wenn Sie die zweite Bildeingabe aktivieren möchten, können Sie mit der Tastenkombination **Ctrl + B** die entsprechenden Node-Eingänge für Nodes aktivieren, die im Workflow rosa/lila dargestellt sind
  * Wenn Sie die Abmessungen anpassen möchten, können Sie den mit dem Node `EmptySD3LatentImage` verknüpften Node `Get image size` löschen und benutzerdefinierte Abmessungen eingeben



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/omnigen/omnigen2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/omnigen/omnigen2)

[Cosmos-Predict2](https://docs.comfy.org/de/tutorials/image/cosmos/cosmos-predict2-t2i)[Idol](https://docs.comfy.org/de/tutorials/3d/idol)
