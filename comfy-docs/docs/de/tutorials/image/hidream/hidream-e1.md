---
url: https://docs.comfy.org/de/tutorials/image/hidream/hidream-e1/
title: HiDream-E1 und E1.1 in ComfyUI: Bildbearbeitung per Anweisung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:40.925664+00:00
---

# HiDream-E1 und E1.1 in ComfyUI: Bildbearbeitung per Anweisung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/hidream/hidream-e1/

## Auf dieser Seite

Nach oben

  * Zugehörige Modelle für die Workflows HiDream E1 und E1.1
  * Beispiel für den nativen ComfyUI-Workflow mit HiDream E1.1
    * Bildbearbeitung mit HiDream E1.1
    * 1\. HiDream E1.1 Workflow und zugehörige Materialien
    * 2\. Schritt-für-Schritt-Anleitung zum Ausführen des HiDream-e1-Workflows
    * 3\. Zusätzliche Hinweise zum Workflow
  * Beispiel für einen nativen ComfyUI-Workflow mit HiDream E1
    * HiDream E1 Bildbearbeitung
    * 1\. HiDream-e1-Workflow
    * 2\. HiDream-e1-Workflow Schritt für Schritt abschließen
    * Zusätzliche Hinweise zum ComfyUI-Workflow mit HiDream-e1



HiDream

# HiDream-E1 und E1.1 in ComfyUI: Bildbearbeitung per Anweisung

Seite kopierenSeite kopieren

Bilder mit natürlicher Sprache bearbeiten: HiDream-E1 und E1.1 in ComfyUI. E1.1 verbessert die Qualität und ergänzt die Text-zu-Bild-Generierung von HiDream-I1.

Seite kopierenSeite kopieren

![HiDream-E1 Demo](https://raw.githubusercontent.com/HiDream-ai/HiDream-E1/refs/heads/main/assets/demo.jpg) HiDream-E1 ist ein interaktives großes Modell zur Bildbearbeitung, das von HiDream-ai offiziell als Open Source veröffentlicht wurde und auf HiDream-I1 basiert. Mit HiDream-E1 können Sie Bilder in natürlicher Sprache bearbeiten. Das Modell ist unter der [MIT-Lizenz](https://github.com/HiDream-ai/HiDream-E1?tab=MIT-1-ov-file) veröffentlicht und kann in persönlichen Projekten, der wissenschaftlichen Forschung und kommerziellen Anwendungen eingesetzt werden. In Kombination mit dem zuvor veröffentlichten [hidream-i1](https://docs.comfy.org/de/tutorials/image/hidream/hidream-i1) ermöglicht es **kreative Fähigkeiten von der Bilderzeugung bis zur Bildbearbeitung**.

Name| Aktualisierungsdatum| Inferenzschritte| Auflösung| HuggingFace Repository  
---|---|---|---|---  
HiDream-E1-Full| 2025-4-28| 28| 768x768| 🤗 [HiDream-E1-Full](https://huggingface.co/HiDream-ai/HiDream-E1-Full)  
HiDream-E1.1| 2025-7-16| 28| Dynamisch (1 Megapixel)| 🤗 [HiDream-E1.1](https://huggingface.co/HiDream-ai/HiDream-E1-1)  
  
[HiDream E1 auf GitHub](https://github.com/HiDream-ai/HiDream-E1)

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

## Zugehörige Modelle für die Workflows HiDream E1 und E1.1

Alle Modelle, die in dieser Anleitung vorkommen, finden Sie [hier](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/tree/main/split_files). Mit Ausnahme des Diffusion-Modells verwenden E1 und E1.1 dieselben Modelle. Die zugehörigen Workflow-Dateien enthalten ebenfalls die relevanten Modellinformationen. Sie können die Modelle manuell herunterladen und speichern oder nach dem Laden des Workflows den Hinweisen im Workflow folgen, um sie herunterzuladen. Es wird empfohlen, E1.1 zu verwenden. Dieses Modell benötigt sehr viel VRAM zum Ausführen. Die konkreten VRAM-Anforderungen entnehmen Sie bitte den entsprechenden Abschnitten. **Diffusion-Modell** Sie müssen nicht beide Modelle herunterladen. Da E1.1 eine iterative Version auf Basis von E1 ist, zeigen unsere Tests, dass Qualität und Leistung im Vergleich zu E1 deutlich verbessert sind.

  * [hidream_e1_1_bf16.safetensors (empfohlen)](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/diffusion_models/hidream_e1_1_bf16.safetensors) 34.2GB
  * [hidream_e1_full_bf16.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/diffusion_models/hidream_e1_full_bf16.safetensors) 34.2GB

**Text-Encoder** :

  * [clip_l_hidream.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/text_encoders/clip_l_hidream.safetensors) 236.12MB
  * [clip_g_hidream.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/text_encoders/clip_g_hidream.safetensors) 1.29GB
  * [t5xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/text_encoders/t5xxl_fp8_e4m3fn_scaled.safetensors) 4.8GB
  * [llama_3.1_8b_instruct_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/text_encoders/llama_3.1_8b_instruct_fp8_scaled.safetensors) 8.46GB

**VAE**

  * [ae.safetensors](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/blob/main/split_files/vae/ae.safetensors) 319.77MB



> Dies ist das VAE-Modell für FLUX. Wenn Sie bereits mit dem FLUX-Workflow gearbeitet haben, haben Sie diese Datei möglicherweise schon heruntergeladen.

Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │   ├─── clip_l_hidream.safetensors
    │   │   ├─── clip_g_hidream.safetensors
    │   │   ├─── t5xxl_fp8_e4m3fn_scaled.safetensors
    │   │   └─── llama_3.1_8b_instruct_fp8_scaled.safetensors
    │   └── 📂 vae/
    │   │   └── ae.safetensors
    │   └── 📂 diffusion_models/
    │       ├── hidream_e1_1_bf16.safetensors
    │       └── hidream_e1_full_bf16.safetensors
    

## Beispiel für den nativen ComfyUI-Workflow mit HiDream E1.1

### Bildbearbeitung mit HiDream E1.1

Bearbeiten Sie Bilder mit HiDream E1.1. Höhere Bildqualität und Bearbeitungsgenauigkeit als bei HiDream-E1-Full. ![Vorschau des Bildbearbeitungs-Workflows für HiDream E1.1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/hidream_e1_1-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “HiDream E1.1 Image Editing” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## hidream_e1_1_input_image.jpg

`LoadImage`-Node 13 · `hidream_e1_1_input_image.jpg`

![hidream_e1_1_input_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/hidream_e1_1_input_image.jpg)

### 1\. HiDream E1.1 Workflow und zugehörige Materialien

Laden Sie das folgende Bild herunter und ziehen Sie es in ComfyUI, während der entsprechende Workflow und die Modelle geladen sind: ![HiDream E1.1 Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/image/hidream/e1.1/hidream_e1_1.png) Laden Sie das folgende Bild als Eingabe herunter: ![Eingabebild für den HiDream E1.1 Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/image/hidream/e1.1/input.webp)

### 2\. Schritt-für-Schritt-Anleitung zum Ausführen des HiDream-e1-Workflows

![hidream_e1_1_guide](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/hidream/hidream-e1-1-guide.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=7cb0e9f7bd4629121f484f14e68e2841) Führen Sie die folgenden Schritte aus, um den Workflow auszuführen:

  1. Stellen Sie sicher, dass der Node `Load Diffusion Model` das Modell `hidream_e1_1_bf16.safetensors` lädt.
  2. Stellen Sie sicher, dass die vier entsprechenden Text-Encoder in `QuadrupleCLIPLoader` korrekt geladen sind: 
     * clip_l_hidream.safetensors
     * clip_g_hidream.safetensors
     * t5xxl_fp8_e4m3fn_scaled.safetensors
     * llama_3.1_8b_instruct_fp8_scaled.safetensors
  3. Stellen Sie sicher, dass der Node `Load VAE` die Datei `ae.safetensors` verwendet.
  4. Laden Sie im Node `Load Image` die bereitgestellte Eingabe oder ein Bild Ihrer Wahl.
  5. Geben Sie im Node `Empty Text Encoder(Positive)` **die Änderungen ein, die Sie am Bild vornehmen möchten**.
  6. Geben Sie im Node `Empty Text Encoder(Negative)` **die Inhalte ein, die nicht im Bild erscheinen sollen**.
  7. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Bildgenerierung auszuführen.



### 3\. Zusätzliche Hinweise zum Workflow

  * Da HiDream E1.1 dynamische Eingaben mit insgesamt 1 Million Pixeln unterstützt, verarbeitet der Workflow alle Eingabebilder mit `Scale Image to Total Pixels` und konvertiert sie, wodurch das Seitenverhältnis vom ursprünglichen Eingabebild abweichen kann.
  * Bei Verwendung der fp16-Version des Modells ging in tatsächlichen Tests bei der Vollversion sowohl auf einer A100 40GB als auch auf einer 4090D 24GB der Arbeitsspeicher aus, daher ist im Workflow standardmäßig `fp8_e4m3fn_fast` für die Inferenz eingestellt.



## Beispiel für einen nativen ComfyUI-Workflow mit HiDream E1

### HiDream E1 Bildbearbeitung

Bearbeiten Sie Bilder mit HiDream E1. Ein professionelles Modell zur Bildbearbeitung mit natürlicher Sprache. ![Vorschau des HiDream E1 Workflows zur Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/hidream_e1_full-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “HiDream E1 Image Edit” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## hidream_e1_full_input_image.jpg

`LoadImage`-Node 13 · `hidream_e1_full_input_image.jpg`

![hidream_e1_full_input_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/hidream_e1_full_input_image.jpg)

**Beispielausgabe**

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/hidream_e1_full_input_image.jpg)![Beispielausgabe von HiDream E1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/hidream_e1_full.png)

E1 ist ein Modell, das am 28. April 2025 veröffentlicht wurde.

Als Referenz: Dieser Workflow benötigt beim ersten Lauf etwa 500s und beim zweiten Lauf etwa 370s mit 28 Sampling-Schritten auf einem Google Colab L4 mit 22.5GB VRAM.

### 1\. HiDream-e1-Workflow

Bitte laden Sie das untenstehende Bild herunter und ziehen Sie es in ComfyUI. Der Workflow enthält bereits die Downloadinformationen für die Modelle, und nach dem Laden werden Sie aufgefordert, die entsprechenden Modelle herunterzuladen. ![Nativer ComfyUI-Workflow für HiDream-e1](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/hidream_e1/hidream_e1_full.png) Laden Sie das untenstehende Bild als Eingabe herunter: ![Eingabebild für den nativen ComfyUI-Workflow HiDream-e1](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/hidream_e1/input.webp)

### 2\. HiDream-e1-Workflow Schritt für Schritt abschließen

![hidream_e1_full_step_guide](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/advanced/hidream/hidream_e1_full_step_guide.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=c218858bea510e5fd5ab71f7885cd7db) Gehen Sie zum Abschließen des Workflows wie folgt vor:

  1. Stellen Sie sicher, dass der Node `Load Diffusion Model` das Modell `hidream_e1_full_bf16.safetensors` geladen hat.
  2. Stellen Sie sicher, dass die vier zugehörigen Text Encoder im Node `QuadrupleCLIPLoader` korrekt geladen sind: 
     * clip_l_hidream.safetensors
     * clip_g_hidream.safetensors
     * t5xxl_fp8_e4m3fn_scaled.safetensors
     * llama_3.1_8b_instruct_fp8_scaled.safetensors
  3. Stellen Sie sicher, dass der Node `Load VAE` die Datei `ae.safetensors` verwendet.
  4. Laden Sie das zuvor heruntergeladene Eingabebild im Node `Load Image`.
  5. (Wichtig) Geben Sie im Node `Empty Text Encoder(Positive)` **den Prompt dafür ein, wie Sie das Bild ändern möchten**.
  6. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren.



### Zusätzliche Hinweise zum ComfyUI-Workflow mit HiDream-e1

  * Möglicherweise müssen Sie den Prompt mehrmals ändern oder mehrere Generierungen durchführen, um bessere Ergebnisse zu erzielen.
  * Dieses Modell hat Schwierigkeiten, die Konsistenz beim Ändern von Bildstilen zu wahren, daher sollten Sie Ihre Prompts so vollständig wie möglich formulieren.
  * Da das Modell eine Auflösung von 768*768 unterstützt, ist die Bildqualität in tatsächlichen Tests mit anderen Abmessungen schlecht oder weicht sogar deutlich von diesen ab.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/hidream/hidream-e1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/hidream/hidream-e1)

[HiDream-I1](https://docs.comfy.org/de/tutorials/image/hidream/hidream-i1)[HiDream-O1-Image](https://docs.comfy.org/de/tutorials/image/hidream/hidream-o1)
