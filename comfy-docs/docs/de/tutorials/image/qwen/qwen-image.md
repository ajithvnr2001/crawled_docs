---
url: https://docs.comfy.org/de/tutorials/image/qwen/qwen-image/
title: Qwen-Image in ComfyUI: Bildgenerierung und ControlNet-Workflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:42.317706+00:00
---

# Qwen-Image in ComfyUI: Bildgenerierung und ControlNet-Workflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/qwen/qwen-image/

## Auf dieser Seite

Nach oben

  * ComfyOrg Qwen-Image-Livestream
  * Beispiel für einen nativen Qwen-Image-Workflow
    * Qwen-Image: Text zu Bild
    * 1\. Workflow-Datei
    * 2\. Modelle herunterladen
    * 3\. Anweisungen zum Workflow
    * 4\. Einstellungen vergleichen
  * Qwen Image InstantX ControlNet Workflow
    * Qwen-Image InstantX Union ControlNet
  * 1\. Workflow und Eingabebilder
    * 2\. Modell-Links
    * 3\. Workflow-Anweisungen
  * Workflow für Modell-Patches mit Qwen Image ControlNet DiffSynth-ControlNets
    * Qwen-Image ControlNet Modell-Patch
    * 1\. Workflow und Eingabebilder
    * 2\. Modell-Links
    * 3\. Anweisungen zur Nutzung des Workflows
  * Qwen Image Union ControlNet LoRA Workflow
    * Qwen-Image Union Control
    * 1\. Workflow und Eingabebilder
    * 2\. Modell-Links
    * 3\. Anweisungen zum Workflow



Qwen

# Qwen-Image in ComfyUI: Bildgenerierung und ControlNet-Workflows

Seite kopierenSeite kopieren

Mit Qwen-Image in ComfyUI mehrsprachigen Text in generierten Bildern wiedergeben, dazu ControlNet-Workflows für Canny, Depth, Pose und Inpainting.

Seite kopierenSeite kopieren

**Qwen-Image** ist das erste Foundation-Modell zur Bildgenerierung, das vom Qwen-Team von Alibaba veröffentlicht wurde. Es ist ein MMDiT-Modell (Multimodal Diffusion Transformer) mit 20 Mrd. Parametern, das unter der Apache-2.0-Lizenz als Open Source bereitgestellt wird. Das Modell erzielt bedeutende Fortschritte bei der **komplexen Textdarstellung** und der **präzisen Bildbearbeitung** und liefert hochpräzise Ergebnisse für mehrere Sprachen, darunter Englisch und Chinesisch. **Modell-Highlights** :

  * **Hervorragende mehrsprachige Textdarstellung** : Unterstützt hochpräzise Textgenerierung in mehreren Sprachen, darunter Englisch, Chinesisch, Koreanisch und Japanisch, und behält dabei Schriftdetails sowie Layoutkonsistenz bei
  * **Vielfältige künstlerische Stile** : Von fotorealistischen Szenen bis zu impressionistischen Gemälden, von Anime-Ästhetik bis zu minimalistischem Design: passt sich flexibel an verschiedene kreative Prompts an

**Weiterführende Links** :

  * [GitHub](https://github.com/QwenLM/Qwen-Image)
  * [Hugging Face](https://huggingface.co/Qwen/Qwen-Image)
  * [ModelScope](https://modelscope.cn/models/qwen/Qwen-Image)

Derzeit sind für Qwen-Image mehrere ControlNet-Optionen verfügbar:

  * [Qwen-Image-DiffSynth-ControlNets/model_patches](https://huggingface.co/Comfy-Org/Qwen-Image-DiffSynth-ControlNets/tree/main/split_files/model_patches): Enthält Modelle für Canny, Tiefe und Inpainting
  * [qwen_image_union_diffsynth_lora.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-DiffSynth-ControlNets/blob/main/split_files/loras/qwen_image_union_diffsynth_lora.safetensors): LoRA zur Steuerung der Bildstruktur, unterstützt Canny, Tiefe, Pose, Linienzeichnung, Softedge, Normal und OpenPose
  * InstantX ControlNet: Aktualisierung folgt



## ComfyOrg Qwen-Image-Livestream

**Qwen-Image in ComfyUI - Lightning & LoRAs**

**Qwen-Image ControlNet in ComfyUI - DiffSynth**

## Beispiel für einen nativen Qwen-Image-Workflow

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

### Qwen-Image: Text zu Bild

Generieren Sie Bilder mit herausragender mehrsprachiger Textwiedergabe und Bearbeitungsfunktionen mithilfe des 20B-MMDiT-Modells von Qwen-Image. ![Vorschau des Qwen-Image Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_image-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Qwen-Image: Text to Image” suchen

**Beispielausgabe** ![Beispielausgabe von Qwen-Image](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_qwen_image.png) In dem zu diesem Dokument gehörenden Workflow werden drei verschiedene Modelle verwendet:

  1. Qwen-Image Originalmodell fp8_e4m3fn
  2. Beschleunigte 8-Schritte-Version: Qwen-Image Originalmodell fp8_e4m3fn mit lightx2v 8-Schritte-LoRA
  3. Destillierte Version: Qwen-Image destilliertes Modell fp8_e4m3fn

**Referenz zur VRAM-Nutzung** GPU: RTX4090D 24GB

Verwendetes Modell| VRAM-Nutzung| Erste Generierung| Zweite Generierung  
---|---|---|---  
fp8_e4m3fn| 86%| ≈ 94s| ≈ 71s  
fp8_e4m3fn mit lightx2v 8-Schritte-LoRA| 86%| ≈ 55s| ≈ 34s  
Destilliertes fp8_e4m3fn| 86%| ≈ 69s| ≈ 36s  
  
### 1\. Workflow-Datei

Nachdem Sie ComfyUI aktualisiert haben, finden Sie die Workflow-Datei in den Vorlagen. Alternativ können Sie den unten stehenden Workflow in ComfyUI ziehen, um ihn zu laden. ![Qwen-Image Text-zu-Bild-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/image/qwen/qwen-image.png) Destillierte Version

## Workflow für das destillierte Modell herunterladen

JSON-Workflow herunterladen

### 2\. Modelle herunterladen

**Verfügbare Modelle in ComfyUI**

  * Qwen-Image_bf16 (40.9 GB)
  * Qwen-Image_fp8 (20.4 GB)
  * Destillierte Versionen (inoffiziell, erfordern nur 15 Schritte)

Alle Modelle sind auf [Huggingface](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/tree/main) und [Modelscope](https://modelscope.cn/models/Comfy-Org/Qwen-Image_ComfyUI/files) verfügbar. **Diffusionsmodell**

  * [qwen_image_fp8_e4m3fn.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_fp8_e4m3fn.safetensors)

Qwen_image_distill

  * [qwen_image_distill_full_fp8_e4m3fn.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/non_official/diffusion_models/qwen_image_distill_full_fp8_e4m3fn.safetensors)
  * [qwen_image_distill_full_bf16.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/non_official/diffusion_models/qwen_image_distill_full_bf16.safetensors)



  * Der Originalautor der destillierten Version empfiehlt 15 Schritte mit cfg 1.0.
  * Tests zufolge erzielt diese destillierte Version auch mit 10 Schritten bei cfg 1.0 gute Ergebnisse. Je nach gewünschtem Bildtyp können Sie euler oder res_multistep wählen.



**LoRA**

  * [Qwen-Image-Lightning-8steps-V1.0.safetensors](https://huggingface.co/lightx2v/Qwen-Image-Lightning/blob/main/Qwen-Image-Lightning-8steps-V1.0.safetensors)

**Text-Encoder**

  * [qwen_2.5_vl_7b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors)

**VAE** [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors) **Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   ├── qwen_image_fp8_e4m3fn.safetensors
    │   │   └── qwen_image_distill_full_fp8_e4m3fn.safetensors ## Destillierte Version
    │   ├── 📂 loras/
    │   │   └── Qwen-Image-Lightning-8steps-V1.0.safetensors   ## 8-Schritte-Beschleunigungs-LoRA
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 text_encoders/
    │       └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    

### 3\. Anweisungen zum Workflow

![Schritt-für-Schritt-Anleitung](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/qwen/image_qwen_image-guide.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=123e11f9be1c31a9e3a3c0ff1df299da)

  1. Stellen Sie sicher, dass im Node `Load Diffusion Model` die Datei `qwen_image_fp8_e4m3fn.safetensors` geladen ist.
  2. Stellen Sie sicher, dass im Node `Load CLIP` die Datei `qwen_2.5_vl_7b_fp8_scaled.safetensors` geladen ist.
  3. Stellen Sie sicher, dass im Node `Load VAE` die Datei `qwen_image_vae.safetensors` geladen ist.
  4. Stellen Sie sicher, dass der Node `EmptySD3LatentImage` mit den korrekten Bildabmessungen eingestellt ist.
  5. Legen Sie Ihren Prompt im Node `CLIP Text Encoder` fest; derzeit werden mindestens Englisch, Chinesisch, Koreanisch, Japanisch, Italienisch usw. unterstützt.
  6. Wenn Sie das 8-Schritte-Beschleunigungs-LoRA von lightx2v aktivieren möchten, wählen Sie den Node aus und aktivieren Sie ihn mit `Ctrl + B`, und ändern Sie die KSampler-Einstellungen wie in Schritt 8 beschrieben.
  7. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen.
  8. Passen Sie die KSampler-Parameter je nach Modellversion und Workflow entsprechend an.



Das destillierte Modell und das 8-Schritte-Beschleunigungs-LoRA von lightx2v scheinen nicht für die gleichzeitige Verwendung kompatibel zu sein. Sie können verschiedene Kombinationen ausprobieren, um zu prüfen, ob sie zusammen verwendet werden können.

### 4\. Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und denselben Seed mit unterschiedlichen CFG-Werten und Schrittanzahlen, wobei Sampler und Scheduler fest auf euler und simple eingestellt sind. Die Vorlage lädt das Qwen-Image-Lightning-8-Step-LoRA, dieses Raster läuft jedoch ohne dieses LoRA, sodass keines dieser Bilder die Standardeinstellungen der Vorlage verwendet. Lesen Sie eine Zeile von links nach rechts, um zu sehen, was sich durch den CFG-Wert ändert, und eine Spalte von oben nach unten, um zu sehen, was mehr Schritte bewirken. ![Qwen-Image mit CFG 1 bis 10 und vier Schrittanzahlen, mit euler und simple.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/qwen-image.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=d2f08706230b30618d790ef1edd01456) Das vollständige Raster auf dem Comfy Hub enthält jede Kombination aus CFG, Schritten, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest, und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um dessen Workflow mit diesen Einstellungen zu laden.

## Vollständiges Einstellungsraster öffnen

4.400 Bilder dieses Workflows auf dem Comfy Hub, ein Prompt und ein Seed.

## Qwen Image InstantX ControlNet Workflow

Dies ist ein ControlNet-Modell, Sie können es also wie ein normales ControlNet verwenden.

### Qwen-Image InstantX Union ControlNet

Generieren Sie Bilder mit Qwen-Image InstantX ControlNet, unterstützt werden canny, soft edge, depth und pose. ![Vorschau des Qwen-Image InstantX ControlNet Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_image_instantx_controlnet-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Qwen-Image InstantX Union ControlNet“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## image_qwen_image_instantx_controlnet_input_image.jpg

`LoadImage`-Node 71 · `image_qwen_image_instantx_controlnet_input_image.jpg`

![image_qwen_image_instantx_controlnet_input_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_qwen_image_instantx_controlnet_input_image.jpg)

## 1\. Workflow und Eingabebilder

### 2\. Modell-Links

  1. InstantX Controlnet

Laden Sie [Qwen-Image-InstantX-ControlNet-Union.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-InstantX-ControlNets/blob/main/split_files/controlnet/Qwen-Image-InstantX-ControlNet-Union.safetensors) herunter und speichern Sie die Datei im Ordner `ComfyUI/models/controlnet/`.

  2. **Lotus Depth-Modell**

Wir verwenden dieses Modell, um die Tiefenkarte des Bildes zu generieren. Die folgenden beiden Modelle müssen heruntergeladen werden: **Diffusionsmodell**

  * [lotus-depth-d-v1-1.safetensors](https://huggingface.co/Comfy-Org/lotus/blob/main/lotus-depth-d-v1-1.safetensors)

**VAE-Modell**

  * [vae-ft-mse-840000-ema-pruned.safetensors](https://huggingface.co/stabilityai/sd-vae-ft-mse-original/blob/main/vae-ft-mse-840000-ema-pruned.safetensors) oder ein beliebiges SD1.5-VAE


    
    
    ComfyUI/
    ├── models/
    │   ├── diffusion_models/
    │   │   └─── lotus-depth-d-v1-1.safetensors
    │   └── vae/
    │       └──  lvae-ft-mse-840000-ema-pruned.safetensors
    

> Sie können auch Custom Nodes wie [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux) verwenden, um eine Tiefenkarte zu generieren.

### 3\. Workflow-Anweisungen

![Prozessanweisungen](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/qwen/image_qwen_image_instantx_controlnet.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=a73a3f375691a80eb87a6cec12c48ad9)

  1. Stellen Sie sicher, dass der Node `Load ControlNet Model` das Modell `Qwen-Image-InstantX-ControlNet-Union.safetensors` korrekt lädt.
  2. Laden Sie das Eingabebild hoch.
  3. Dieser Subgraph verwendet das Modell Lotus Depth. Sie finden es in den Vorlagen, oder Sie können den Subgraph bearbeiten, um mehr zu erfahren. Stellen Sie sicher, dass alle Modelle korrekt geladen sind.
  4. Klicken Sie auf die Schaltfläche `Run`, oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen.



## Workflow für Modell-Patches mit Qwen Image ControlNet DiffSynth-ControlNets

### Qwen-Image ControlNet Modell-Patch

Steuern Sie die Bilderzeugung mit Qwen-Image-ControlNet-Modellen. Unterstützt Canny-, Depth- und Inpainting-Steuerung über Modell-Patching. ![Vorschau des Workflows für den Qwen-Image-ControlNet-Modell-Patch](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_image_controlnet_patch-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Qwen-Image ControlNet Model Patch” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## image_qwen_image_controlnet_patch_input_image.png

`LoadImage`-Node 71 · `image_qwen_image_controlnet_patch_input_image.png`

![image_qwen_image_controlnet_patch_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_qwen_image_controlnet_patch_input_image.png)

### 1\. Workflow und Eingabebilder

Nach dem Aktualisieren von ComfyUI finden Sie die Workflow-Datei in den Vorlagen, oder Sie ziehen die obige Workflow-Vorschau in ComfyUI, um sie zu laden.

### 2\. Modell-Links

Die übrigen Modelle sind dieselben wie im Basis-Workflow für Qwen-Image. Sie müssen nur die folgenden Modelle herunterladen und im Ordner `ComfyUI/models/model_patches` speichern:

  * [qwen_image_canny_diffsynth_controlnet.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-DiffSynth-ControlNets/blob/main/split_files/model_patches/qwen_image_canny_diffsynth_controlnet.safetensors)
  * [qwen_image_depth_diffsynth_controlnet.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-DiffSynth-ControlNets/blob/main/split_files/model_patches/qwen_image_depth_diffsynth_controlnet.safetensors)
  * [qwen_image_inpaint_diffsynth_controlnet.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-DiffSynth-ControlNets/blob/main/split_files/model_patches/qwen_image_inpaint_diffsynth_controlnet.safetensors)



### 3\. Anweisungen zur Nutzung des Workflows

Derzeit gibt es bei diffsynth drei Patch-Modelle: Canny, Depth und Inpaint. Wenn Sie zum ersten Mal ControlNet-bezogene Workflows verwenden, sollten Sie wissen, dass Steuerungsbilder erst in unterstützte Bildformate vorverarbeitet werden müssen, bevor das Modell sie verwenden und erkennen kann. ![Diagramm der Eingabetypen](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/qwen/controlnet_input_types.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=3459806aaf59d27e2e1554c4bd2d0de7)

  * Canny: Aufbereitete Canny-Kanten, Konturen der Linienkunst
  * Depth: Vorverarbeitete Tiefenkarte, die die räumlichen Beziehungen zeigt
  * Inpaint: Erfordert eine Maskierung, um die Bereiche zu markieren, die neu gezeichnet werden müssen

Da dieser Patch auf drei verschiedene Modelle aufgeteilt ist, müssen Sie bei der Eingabe den richtigen Vorverarbeitungstyp auswählen, damit die Bilder korrekt vorverarbeitet werden. **Anweisungen zur Nutzung des Canny-Modells mit ControlNet** ![Canny-Workflow](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/qwen/image_qwen_image_controlnet_patch-canny.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=ca49f6ba72d3897cb14614314bc0d3c8)

  1. Stellen Sie sicher, dass `qwen_image_canny_diffsynth_controlnet.safetensors` geladen ist
  2. Laden Sie das Eingabebild für die weitere Verarbeitung hoch
  3. Der Canny-Node ist ein nativer Vorverarbeitungs-Node, der das Eingabebild gemäß Ihren Parametern vorverarbeitet und so die Generierung steuert
  4. Bei Bedarf können Sie den Wert `strength` im Node `QwenImageDiffsynthControlnet` ändern, um die Intensität der Steuerung durch die Linienkunst anzupassen
  5. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen



> Um `qwen_image_depth_diffsynth_controlnet.safetensors` zu verwenden, müssen Sie das Bild zu einer Tiefenkarte vorverarbeiten und den Teil `image processing` ersetzen. Hinweise zu dieser Nutzung finden Sie in diesem Dokument unter der InstantX-Methode. Die übrigen Teile ähneln der Verwendung des Canny-Modells.

**Anweisungen zur Nutzung des Inpaint-Modells mit ControlNet** ![Inpaint-Workflow](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/qwen/image_qwen_image_controlnet_patch-inpaint.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=c3a3493ab00a11eba1e634624b40a2c1) Für das Inpaint-Modell müssen Sie im [Maskeneditor](https://docs.comfy.org/de/interface/maskeditor) eine Maskierung zeichnen und diese als Eingabe-Steuerungsbedingung verwenden.

  1. Stellen Sie sicher, dass `ModelPatchLoader` das Modell `qwen_image_inpaint_diffsynth_controlnet.safetensors` lädt
  2. Laden Sie das Bild hoch und zeichnen Sie im [Maskeneditor](https://docs.comfy.org/de/interface/maskeditor) eine Maskierung. Sie müssen den Ausgang `mask` des entsprechenden `Load Image`-Nodes mit dem Eingang `mask` von `QwenImageDiffsynthControlnet` verbinden, damit die passende Maskierung geladen wird
  3. Setzen Sie den ursprünglichen Canny-Node im Workflow mit der Tastenkombination `Ctrl-B` in den Umgehungsmodus, sodass die Verarbeitung durch den Canny-Node unwirksam wird
  4. Geben Sie im `CLIP Text Encoder` ein, was im maskierten Bereich stehen soll
  5. Bei Bedarf können Sie den Wert `strength` im Node `QwenImageDiffsynthControlnet` ändern, um die Intensität der Steuerung anzupassen
  6. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen



## Qwen Image Union ControlNet LoRA Workflow

### Qwen-Image Union Control

Generieren Sie Bilder mit präziser struktureller Steuerung mithilfe des einheitlichen ControlNet-LoRA von Qwen-Image. Unterstützt mehrere Steuerungstypen, darunter canny, depth, lineart, softedge, normal und openpose. ![Qwen-Image Union Control Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_image_union_control_lora-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Qwen-Image Union Control” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## image_qwen_image_union_control_lora_input_image.png

`LoadImage`-Node 73 · `image_qwen_image_union_control_lora_input_image.png`

![image_qwen_image_union_control_lora_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_qwen_image_union_control_lora_input_image.png)

**Beispielausgabe**

![Input image](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_qwen_image_union_control_lora_input_image.png)![Qwen-Image Union Control Beispielausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_qwen_image_union_control_lora.png)

Ursprüngliche Modelladresse: [DiffSynth-Studio/Qwen-Image-In-Context-Control-Union](https://www.modelscope.cn/models/DiffSynth-Studio/Qwen-Image-In-Context-Control-Union/) Rehost-Adresse von Comfy Org: [qwen_image_union_diffsynth_lora.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-DiffSynth-ControlNets/blob/main/split_files/loras/qwen_image_union_diffsynth_lora.safetensors): LoRA zur Steuerung der Bildstruktur, unterstützt canny, depth, pose, lineart, softedge, normal, openpose

### 1\. Workflow und Eingabebilder

Nachdem Sie ComfyUI aktualisiert haben, finden Sie die Workflow-Datei in den Vorlagen, oder ziehen Sie die obige Workflow-Vorschau in ComfyUI, um sie zu laden.

### 2\. Modell-Links

Laden Sie das folgende Modell herunter. Da es sich um ein LoRA-Modell handelt, muss es im Ordner `ComfyUI/models/loras/` gespeichert werden

  * [qwen_image_union_diffsynth_lora.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-DiffSynth-ControlNets/blob/main/split_files/loras/qwen_image_union_diffsynth_lora.safetensors): LoRA zur Steuerung der Bildstruktur, unterstützt canny, depth, pose, lineart, softedge, normal, openpose



### 3\. Anweisungen zum Workflow

Dieses Modell ist ein einheitliches Steuerungs-LoRA, das die Steuerungen canny, depth, pose, lineart, softedge, normal und openpose unterstützt. Da viele native Nodes zur Bildvorverarbeitung nicht vollständig unterstützt werden, sollten Sie etwas wie [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux) verwenden, um die übrige Bildvorverarbeitung durchzuführen. ![Union Control LoRA](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/qwen/image_qwen_image_union_control_lora.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=428cafa03e7759a771c9f1e63d759dd0)

  1. Stellen Sie sicher, dass `LoraLoaderModelOnly` das Modell `qwen_image_union_diffsynth_lora.safetensors` korrekt lädt
  2. Laden Sie das Eingabebild hoch
  3. Bei Bedarf können Sie die Parameter des `Canny`-Nodes anpassen. Da verschiedene Eingabebilder unterschiedliche Parametereinstellungen erfordern, um bessere Ergebnisse bei der Bildvorverarbeitung zu erzielen, können Sie versuchen, die entsprechenden Parameterwerte anzupassen, um mehr oder weniger Details zu erhalten
  4. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen



> Für andere Steuerungstypen müssen Sie auch den Teil der Bildverarbeitung ersetzen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/qwen/qwen-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/qwen/qwen-image)

[Qwen-Image-2.1](https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-2-1)[Qwen-Image-2512](https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-2512)
