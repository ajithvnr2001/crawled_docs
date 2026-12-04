---
url: https://docs.comfy.org/de/tutorials/3d/hunyuan3D-2/
title: Hunyuan3D 2.0 und 2.1 in ComfyUI: Image-zu-3D-Mesh-Workflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:38.257105+00:00
---

# Hunyuan3D 2.0 und 2.1 in ComfyUI: Image-zu-3D-Mesh-Workflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/3d/hunyuan3D-2/

## Auf dieser Seite

Nach oben

  * Einführung in Hunyuan3D 2.0
  * ComfyUI Hunyuan3D-2mv Workflow-Beispiel
    * HY 3D 2.0 MV
    * 1\. Workflow
    * 2\. Manuelle Modellinstallation
    * 3\. Schritte zum Ausführen des Workflows
  * Hunyuan3D-2mv-turbo Workflow
    * HY 3D 2.0 MV Turbo
    * 1\. Workflow
    * 2\. Manuelle Modellinstallation
    * 3\. Schritte zum Ausführen des Workflows
  * Hunyuan3D-2 Single-View-Workflow
    * HY 3D 2.0
    * 1\. Workflow
    * 2\. Modelle manuell installieren
    * 3\. Workflow ausführen
  * Hunyuan3D 2.1 Single View Workflow
    * HY 3D 2.1
    * 1\. Manuelle Modellinstallation
    * 2\. Schritte zum Ausführen des Workflows
  * Community-Ressourcen
  * Open-Source-Modellreihe Hunyuan3D 2.0



3D

# Hunyuan3D 2.0 und 2.1 in ComfyUI: Image-zu-3D-Mesh-Workflows

Seite kopierenSeite kopieren

Generieren Sie 3D-Meshes in ComfyUI aus einem einzigen Bild oder vier konsistenten Ansichten mit Tencents Open-Source-Modellen Hunyuan3D 2.0, 2.1 und Turbo.

Seite kopierenSeite kopieren

# Einführung in Hunyuan3D 2.0

![Hunyuan 3D 2](https://raw.githubusercontent.com/Tencent/Hunyuan3D-2/main/assets/images/e2e-1.gif) ![Hunyuan 3D 2](https://raw.githubusercontent.com/Tencent/Hunyuan3D-2/main/assets/images/e2e-2.gif) [Hunyuan3D 2.0](https://github.com/Tencent/Hunyuan3D-2) ist ein von Tencent veröffentlichtes Open-Source-Modell zur Generierung von 3D-Assets, das aus Text oder Bildern hochauflösende 3D-Modelle mit hochauflösenden Texturkarten erzeugen kann. Hunyuan3D 2.0 verwendet einen zweistufigen Generierungsansatz: Zuerst wird ein Geometriemodell ohne Texturen erzeugt, anschließend werden hochauflösende Texturkarten synthetisiert. Dadurch wird die Komplexität der Form- und Texturgenerierung wirksam getrennt. Im Folgenden die beiden Kernkomponenten von Hunyuan3D 2.0:

  1. **Geometrie-Generierungsmodell (Hunyuan3D-DiT)** : Basierend auf einer Flow-Diffusion-Transformer-Architektur erzeugt es untexturierte geometrische Modelle, die exakt zu den Eingabebedingungen passen.
  2. **Textur-Generierungsmodell (Hunyuan3D-Paint)** : Kombiniert geometrische Bedingungen und Multi-View-Diffusion-Techniken, um Modelle mit hochauflösenden Texturen zu versehen, und unterstützt PBR-Materialien.

**Wichtigste Vorteile**

  * **Hochpräzise Generierung** : Scharfe geometrische Strukturen, satte Texturfarben, Unterstützung der Generierung von PBR-Materialien und nahezu realistische Lichteffekte.
  * **Vielfältige Nutzungsmöglichkeiten** : Bietet Code-Aufrufe, Blender-Plugins, Gradio-Anwendungen und eine Online-Erfahrung über die offizielle Website und eignet sich damit für unterschiedliche Benutzeranforderungen.
  * **Leichtgewichtig und kompatibel** : Das Modell Hunyuan3D-2mini benötigt nur 5 GB VRAM, die Standardversion benötigt 6 GB VRAM für die Formgenerierung, und der vollständige Prozess (Form + Textur) benötigt nur 12 GB VRAM.

Seit Kurzem (18. März 2025) führt Hunyuan3D 2.0 außerdem ein Multi-View-Formgenerierungsmodell (Hunyuan3D-2mv) ein, das detailliertere geometrische Strukturen aus Eingaben unterschiedlicher Blickwinkel erzeugen kann. Dieses Beispiel enthält vier Workflows:

  * Hunyuan3D-2mv mit mehreren Ansichten als Eingabe verwenden, um 3D-Modelle zu generieren
  * Hunyuan3D-2mv-turbo mit mehreren Ansichten als Eingabe verwenden, um 3D-Modelle zu generieren
  * Hunyuan3D-2 mit einer einzelnen Ansicht als Eingabe verwenden, um 3D-Modelle zu generieren
  * Hunyuan3D 2.1 mit einer einzelnen Ansicht als Eingabe verwenden, um 3D-Modelle zu generieren



ComfyUI unterstützt Hunyuan3D-2mv inzwischen nativ, aber noch keine Textur- und Materialgenerierung. Bitte stellen Sie sicher, dass Sie auf die neueste Version von [ComfyUI](https://github.com/Comfy-Org/ComfyUI) aktualisiert haben, bevor Sie beginnen.Die Workflow-Beispielbilder im PNG-Format in dieser Anleitung enthalten die Workflow-JSON in ihren Metadaten:

  * Sie können sie direkt in ComfyUI ziehen
  * Oder Sie verwenden das Menü `Workflows` -> `Open (ctrl+o)`

Dadurch wird der entsprechende Workflow geladen und Sie werden aufgefordert, die erforderlichen Modelle herunterzuladen. Die generierten Modelle im `.glb`-Format werden im Ordner `ComfyUI/output/mesh` ausgegeben.

## ComfyUI Hunyuan3D-2mv Workflow-Beispiel

Im Hunyuan3D-2mv-Workflow verwenden wir Multi-View-Bilder, um ein 3D-Modell zu generieren. Beachten Sie, dass mehrere Ansichtsbilder in diesem Workflow nicht zwingend erforderlich sind: Sie können auch nur das Bild der Ansicht `front` verwenden, um ein 3D-Modell zu generieren.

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

### HY 3D 2.0 MV

Generieren Sie 3D-Modelle aus mehreren Ansichten mit Hunyuan3D 2.0 MV. ![Vorschau des Workflows HY 3D 2.0 MV](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_hunyuan3d_multiview_to_model-1.webp)

## Auf Comfy Cloud ausführen

Führen Sie diesen Workflow sofort auf Comfy Cloud aus

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach “HY 3D 2.0 MV”

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## 3d_hunyuan3d_multiview_to_model_front_image.png

`LoadImage`-Node 56 · Vorderansicht

## 3d_hunyuan3d_multiview_to_model_left_image.png

`LoadImage`-Node 78 · linke Ansicht

## 3d_hunyuan3d_multiview_to_model_back_image.png

`LoadImage`-Node 80 · Rückansicht

## 3d_hunyuan3d_multiview_to_model_right_image.png

`LoadImage`-Node 87 · rechte Ansicht

### 1\. Workflow

Bitte laden Sie die unten stehenden Bilder herunter und ziehen Sie sie in ComfyUI, um den Workflow zu laden. ![Hunyuan3D-2mv-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_elf/hunyuan-3d-multiview-elf.webp) Laden Sie die unten stehenden Bilder herunter, wir verwenden sie als Eingabebilder. ![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_elf/front.png) ![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_elf/left.png) ![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_elf/back.png)

In diesem Beispiel wurden die Eingabebilder bereits vorverarbeitet, um überschüssigen Hintergrund zu entfernen. In der Praxis können Sie Custom Nodes wie [ComfyUI_essentials](https://github.com/cubiq/ComfyUI_essentials) verwenden, um überschüssigen Hintergrund automatisch zu entfernen.

### 2\. Manuelle Modellinstallation

Laden Sie das unten stehende Modell herunter und speichern Sie es im entsprechenden ComfyUI-Ordner

  * hunyuan3d-dit-v2-mv: [model.fp16.safetensors](https://huggingface.co/tencent/Hunyuan3D-2mv/blob/main/hunyuan3d-dit-v2-mv/model.fp16.safetensors?download=true): Nach dem Herunterladen können Sie die Datei in `hunyuan3d-dit-v2-mv.safetensors` umbenennen


    
    
    ComfyUI/
    ├── models/
    │   ├── checkpoints/
    │   │   └── hunyuan3d-dit-v2-mv.safetensors  // umbenannte Datei
    

### 3\. Schritte zum Ausführen des Workflows

![ComfyUI hunyuan3d_2mv](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/3d/hunyuan3d-2mv/hunyuan3d_2mv.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=17e6ac738f0e0133536bceb6e3ea1b56)

  1. Stellen Sie sicher, dass der Image Only Checkpoint Loader (img2vid model) unser heruntergeladenes und umbenanntes Modell `hunyuan3d-dit-v2-mv.safetensors` geladen hat
  2. Laden Sie die entsprechenden Ansichtsbilder in den jeweiligen `Load Image`-Nodes
  3. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen

Wenn Sie weitere Ansichten hinzufügen möchten, laden Sie die weiteren Ansichtsbilder im Node `Hunyuan3Dv2ConditioningMultiView` und stellen Sie sicher, dass Sie die entsprechenden Ansichtsbilder in den `Load Image`-Nodes laden.

## Hunyuan3D-2mv-turbo Workflow

Im Hunyuan3D-2mv-turbo-Workflow wird das Modell Hunyuan3D-2mv-turbo verwendet, um 3D-Modelle zu generieren. Dieses Modell ist eine Step-Distillation-Version von Hunyuan3D-2mv und ermöglicht eine schnellere Generierung von 3D-Modellen. In dieser Version des Workflows wird `cfg` auf 1.0 gesetzt und ein `flux guidance`-Node hinzugefügt, um die Generierung mit `distilled cfg` zu steuern.

### HY 3D 2.0 MV Turbo

Generieren Sie mit Hunyuan3D 2.0 MV Turbo 3D-Modelle aus mehreren Ansichten. ![Vorschau des Workflows HY 3D 2.0 MV Turbo](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_hunyuan3d_multiview_to_model_turbo-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow sofort auf Comfy Cloud ausführen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “HY 3D 2.0 MV Turbo” suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## 3d_hunyuan3d_multiview_to_model_turbo_front_view.png

`LoadImage`-Node 56 · Vorne

## 3d_hunyuan3d_multiview_to_model_turbo_back_view.png

`LoadImage`-Node 82 · Hinten

## 3d_hunyuan3d_multiview_to_model_turbo_left_view.png

`LoadImage`-Node 85 · Links

## 3d_hunyuan3d_multiview_to_model_turbo_right_view.png

`LoadImage`-Node 87 · Rechts

### 1\. Workflow

Bitte laden Sie die untenstehenden Bilder herunter und ziehen Sie sie in ComfyUI, um den Workflow zu laden. ![Hunyuan3D-2mv-turbo Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_turbo/hunyuan-3d-turbo.webp) Laden Sie die untenstehenden Bilder herunter, sie werden als Eingabebilder verwendet. ![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_turbo/front.png) ![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d_2mv_turbo/right.png)

### 2\. Manuelle Modellinstallation

Laden Sie das untenstehende Modell herunter und speichern Sie es im entsprechenden ComfyUI-Ordner

  * hunyuan3d-dit-v2-mv-turbo: [model.fp16.safetensors](https://huggingface.co/tencent/Hunyuan3D-2mv/blob/main/hunyuan3d-dit-v2-mv-turbo/model.fp16.safetensors?download=true) \- nach dem Herunterladen können Sie die Datei in `hunyuan3d-dit-v2-mv-turbo.safetensors` umbenennen


    
    
    ComfyUI/
    ├── models/
    │   ├── checkpoints/
    │   │   └── hunyuan3d-dit-v2-mv-turbo.safetensors  // umbenannte Datei
    

### 3\. Schritte zum Ausführen des Workflows

![ComfyUI hunyuan3d_2mv_turbo](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/3d/hunyuan3d-2mv/hunyuan3d_2mv_turbo.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=33bb861fd695fd4b10a53345f004d2cc)

  1. Stellen Sie sicher, dass im Node `Image Only Checkpoint Loader(img2vid model)` das umbenannte Modell `hunyuan3d-dit-v2-mv-turbo.safetensors` geladen ist
  2. Laden Sie in jedem der `Load Image`-Nodes die passenden Ansichtsbilder
  3. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen



## Hunyuan3D-2 Single-View-Workflow

Im Hunyuan3D-2-Workflow verwenden wir das Modell Hunyuan3D-2, um 3D-Modelle zu generieren. Dieses Modell ist kein Multi-View-Modell. In diesem Workflow verwenden wir den Node `Hunyuan3Dv2Conditioning` anstelle des Nodes `Hunyuan3Dv2ConditioningMultiView`.

### HY 3D 2.0

Generieren Sie 3D-Modelle aus einzelnen Bildern mit Hunyuan3D 2.0. ![HY 3D 2.0 Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_hunyuan3d_image_to_model-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow sofort auf Comfy Cloud ausführen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „HY 3D 2.0“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## 3d_hunyuan3d_image_to_model_input_image.png

`LoadImage`-Node 56 · `3d_hunyuan3d_image_to_model_input_image.png`

### 1\. Workflow

Bitte laden Sie das Bild unten herunter und ziehen Sie es in ComfyUI, um den Workflow zu laden. ![Hunyuan3D-2-Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan3d-non-multiview-train.webp) Laden Sie das folgende Bild herunter. Wir verwenden es als Eingabebild. ![ComfyUI Hunyuan 3D 2 Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/3d/hunyuan3d-2/hunyuan_3d_v2_non_multiview_train.png)

### 2\. Modelle manuell installieren

Laden Sie das folgende Modell herunter und speichern Sie es im entsprechenden ComfyUI-Ordner:

  * hunyuan3d-dit-v2-0: [model.fp16.safetensors](https://huggingface.co/tencent/Hunyuan3D-2/blob/main/hunyuan3d-dit-v2-0/model.fp16.safetensors?download=true). Nach dem Herunterladen können Sie es in `hunyuan3d-dit-v2.safetensors` umbenennen.


    
    
    ComfyUI/
    ├── models/
    │   ├── checkpoints/
    │   │   └── hunyuan3d-dit-v2.safetensors  // umbenannte Datei
    

### 3\. Workflow ausführen

![ComfyUI hunyuan3d_2](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/tutorial/3d/hunyuan3d-2mv/hunyuan3d_2_non_multiview.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=33c158fcfb133560674aa56bfdb5087d)

  1. Stellen Sie sicher, dass der Node `Image Only Checkpoint Loader(img2vid model)` unser umbenanntes Modell `hunyuan3d-dit-v2.safetensors` geladen hat.
  2. Laden Sie das Bild im Node `Load Image`.
  3. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen.



## Hunyuan3D 2.1 Single View Workflow

Hunyuan3D 2.1 ist das Nachfolgemodell von Tencent für die Formgenerierung und wurde im Juni 2025 veröffentlicht. Es verbessert die Geometriequalität von Hunyuan3D 2.0, und der ComfyUI-Checkpoint packt die gesamte Shape-Pipeline in eine einzige Datei, sodass dieser Workflow nur einen Modelldownload benötigt statt separater DiT- und VAE-Dateien. Wie die anderen Workflows auf dieser Seite gibt er ein untexturiertes Mesh aus.

### HY 3D 2.1

Generieren Sie ein 3D-Mesh aus einem einzelnen Bild mit Hunyuan3D 2.1. ![Vorschau des Workflows HY 3D 2.1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_hunyuan3d-v2.1-1.webp)

## Auf Comfy Cloud ausführen

Führen Sie diesen Workflow direkt auf Comfy Cloud aus

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach “HY 3D 2.1: Single View to Model”

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## 3d_hunyuan3d-v2.1_input_image.png

`LoadImage`-Node 2 · `3d_hunyuan3d-v2.1_input_image.png`

### 1\. Manuelle Modellinstallation

Laden Sie den folgenden Checkpoint herunter und speichern Sie ihn im Ordner `checkpoints`:

## hunyuan_3d_v2.1.safetensors

Nach `ComfyUI/models/checkpoints/` legen
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 checkpoints/
    │       └── hunyuan_3d_v2.1.safetensors
    

Die Datei ist etwa 7,4 GB groß.

### 2\. Schritte zum Ausführen des Workflows

  1. Stellen Sie sicher, dass der Node `Image Only Checkpoint Loader(img2vid model)` die Datei `hunyuan_3d_v2.1.safetensors` geladen hat
  2. Laden Sie Ihr Referenzbild im Node `Load Image`
  3. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen

Das generierte `.glb`-Mesh wird unter `ComfyUI/output/mesh/` gespeichert.

## Community-Ressourcen

Nachfolgend finden Sie Community-Ressourcen von ComfyUI zu Hunyuan3D-2:

  * [ComfyUI-Hunyuan3DWrapper](https://github.com/kijai/ComfyUI-Hunyuan3DWrapper)
  * [Kijai/Hunyuan3D-2_safetensors](https://huggingface.co/Kijai/Hunyuan3D-2_safetensors/tree/main)
  * [ComfyUI-3D-Pack](https://github.com/MrForExample/ComfyUI-3D-Pack)



## Open-Source-Modellreihe Hunyuan3D 2.0

Derzeit hat Hunyuan3D 2.0 mehrere Modelle als Open Source veröffentlicht, die den vollständigen 3D-Generierungsprozess abdecken. Weitere Informationen finden Sie unter [Hunyuan3D-2](https://github.com/Tencent/Hunyuan3D-2). **Hunyuan3D-2mini-Serie**

Modell| Beschreibung| Datum| Parameter| Huggingface  
---|---|---|---|---  
Hunyuan3D-DiT-v2-mini| Mini-Modell für Bild zu Form| 2025-03-18| 0,6B| [Besuchen](https://huggingface.co/tencent/Hunyuan3D-2mini/tree/main/hunyuan3d-dit-v2-mini)  
  
**Hunyuan3D-2mv-Serie**

Modell| Beschreibung| Datum| Parameter| Huggingface  
---|---|---|---|---  
Hunyuan3D-DiT-v2-mv-Fast| Guidance-Distillation-Version, kann die DIT-Inferenzzeit halbieren| 2025-03-18| 1,1B| [Besuchen](https://huggingface.co/tencent/Hunyuan3D-2mv/tree/main/hunyuan3d-dit-v2-mv-fast)  
Hunyuan3D-DiT-v2-mv| Multi-View-Bild-zu-Form-Modell, geeignet für 3D-Erstellung, die mehrere Blickwinkel zum Verstehen der Szene erfordert| 2025-03-18| 1,1B| [Besuchen](https://huggingface.co/tencent/Hunyuan3D-2mv/tree/main/hunyuan3d-dit-v2-mv)  
  
**Hunyuan3D-2-Serie**

Modell| Beschreibung| Datum| Parameter| Huggingface  
---|---|---|---|---  
Hunyuan3D-DiT-v2-0-Fast| Guidance-Distillation-Modell| 2025-02-03| 1,1B| [Besuchen](https://huggingface.co/tencent/Hunyuan3D-2/tree/main/hunyuan3d-dit-v2-0-fast)  
Hunyuan3D-DiT-v2-0| Bild-zu-Form-Modell| 2025-01-21| 1,1B| [Besuchen](https://huggingface.co/tencent/Hunyuan3D-2/tree/main/hunyuan3d-dit-v2-0)  
Hunyuan3D-Paint-v2-0| Texturgenerierungsmodell| 2025-01-21| 1,3B| [Besuchen](https://huggingface.co/tencent/Hunyuan3D-2/tree/main/hunyuan3d-paint-v2-0)  
Hunyuan3D-Delight-v2-0| Image-Delight-Modell| 2025-01-21| 1,3B| [Besuchen](https://huggingface.co/tencent/Hunyuan3D-2/tree/main/hunyuan3d-delight-v2-0)  
  
War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/3d/hunyuan3D-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/3d/hunyuan3D-2)

[TripoSplat](https://docs.comfy.org/de/tutorials/3d/triposplat)[Gemma 4](https://docs.comfy.org/de/tutorials/llm/gemma4/gemma4)
