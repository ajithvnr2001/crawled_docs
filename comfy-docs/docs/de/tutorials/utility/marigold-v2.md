---
url: https://docs.comfy.org/de/tutorials/utility/marigold-v2/
title: Marigold V2 in ComfyUI: Tiefen-, Normal- und Albedo-Karten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:54.390453+00:00
---

# Marigold V2 in ComfyUI: Tiefen-, Normal- und Albedo-Karten - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/utility/marigold-v2/

## Auf dieser Seite

Nach oben

  * Modelle installieren
  * Tiefenschätzung
    * 1\. Schritte zum Ausführen
    * 2\. Modell-Downloads
  * Oberflächennormalen schätzen
    * 1\. Schritte zum Ausführen
    * 2\. Modell-Downloads
  * Albedo-Schätzung
    * 1\. Schritte zur Ausführung
    * 2\. Modelle herunterladen
  * Marigold V2 Post-Process Node



Tiefe & 3D

# Marigold V2 in ComfyUI: Tiefen-, Normal- und Albedo-Karten

Seite kopierenSeite kopieren

Tiefe, Oberflächennormalen und Albedo aus einem Bild in ComfyUI mit Marigold V2 schätzen: Diffusion-Transformer auf Qwen-Image-Edit-Basis mit eigenen LoRAs.

Seite kopierenSeite kopieren

Marigold V2 ist eine Familie monokularer Schätzmodelle aus dem Huawei Bayer Lab, die einen Diffusion Transformer (Qwen-Image Edit 2509) für die Geometrie- und Materialschätzung (intrinsic image estimation) nutzbar machen. Aus einem einzigen RGB-Bild sagen die Modelle eine Tiefenkarte, Oberflächennormalen oder Albedo vorher und führen damit das ursprüngliche Marigold (CVPR 2024) fort, das Stable Diffusion für dieselbe Aufgabe nutzbar machte. Die V2-Modelle werden als LoRAs auf einem gemeinsamen Basis-Diffusionsmodell ausgeliefert, wodurch jeder Download klein bleibt und die Workflow-Struktur über die drei Aufgaben hinweg identisch ist. Im Vergleich zu klassischen Tiefennetzen liefert der diffusionsbasierte Ansatz scharfe, kantenbewusste Vorhersagen und generalisiert auf offene Bilddomänen, ohne dass ein Neutraining erforderlich ist. Typische Anwendungen sind die tiefengesteuerte Kontrolle für die Bild- und Videogenerierung, Pipelines zur 3D-Szenenrekonstruktion, Relighting und Materialbearbeitung auf Basis des geschätzten Albedo. Marigold V2 wird in ComfyUI nativ unterstützt. Aktualisieren Sie vor dem Start auf die neueste Version von [ComfyUI](https://github.com/comfyanonymous/ComfyUI).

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

Jeder Workflow verwendet vier Dateien: das gemeinsam genutzte Basis-Diffusionsmodell sowie ein aufgabenspezifisches LoRA, ein VAE und ein Konditionierungs-Embedding. Die drei Aufgaben verwenden jeweils andere LoRA-, VAE- und Konditionierungsdateien, daher verlinkt jeder Workflow-Abschnitt unten genau die Dateien, die er benötigt. Das Basis-Diffusionsmodell wird von allen drei Workflows gemeinsam genutzt:

## Diffusionsmodell

qwen_image_edit_2509_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

Wenn Sie alle drei Aufgaben ausführen möchten, laden Sie die aufgabenspezifischen LoRAs, VAEs und Konditionierungs-Embeddings aus den Workflow-Abschnitten herunter und speichern Sie sie wie in den jeweiligen Abschnitten angegeben.

## Tiefenschätzung

Sagen Sie aus einem einzelnen Bild eine Tiefenkarte voraus. Die dekodierte Vorhersage wird so normalisiert, dass nahe Oberflächen hell erscheinen. ![Vorschau des Workflows zur Tiefenschätzung mit Marigold V2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_marigold_v2_depth_estimation-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Depth Estimation: Marigold V2” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## ev_suv_gold_desert_pavilion.png

`LoadImage`-Node · `ev_suv_gold_desert_pavilion.png`

### 1\. Schritte zum Ausführen

  1. Laden Sie Ihr Eingabebild im `LoadImage`-Node
  2. Stellen Sie den Workflow in die Warteschlange: Das Basismodell läuft mit dem Depth-LoRA, und der Node Marigold V2 Post-Process normalisiert die dekodierte Vorhersage
  3. Speichern Sie die resultierende Tiefenkarte oder sehen Sie sie in der Vorschau an



### 2\. Modell-Downloads

## Depth-LoRA

marigold_v2_depth_log_stage2.safetensors → ComfyUI/models/loras/

## Depth-VAE

marigold_v2_depth_log_stage2_vae.safetensors → ComfyUI/models/vae/

## Depth-Konditionierungs-Embedding

marigold_v2_depth_conditioning.safetensors → ComfyUI/models/embeddings/
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 loras/
    │   │   └── marigold_v2_depth_log_stage2.safetensors
    │   ├── 📂 vae/
    │   │   └── marigold_v2_depth_log_stage2_vae.safetensors
    │   └── 📂 embeddings/
    │       └── marigold_v2_depth_conditioning.safetensors
    

## Oberflächennormalen schätzen

Sagen Sie aus einem einzelnen Bild die Oberflächennormalen pro Pixel voraus. Die Ausgabe ordnet jedem Pixel die Richtung zu, in die die Oberfläche zeigt. Das ist nützlich für Relighting und Geometrieanalyse. ![Vorschau des Workflows zur Schätzung von Oberflächennormalen mit Marigold V2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_marigold_v2_surface_normal_estimation-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Surface Normal Estimation: Marigold V2” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## greek_statue_orange_cloth.png

`LoadImage`-Node · `greek_statue_orange_cloth.png`

### 1\. Schritte zum Ausführen

  1. Laden Sie Ihr Eingabebild im `LoadImage`-Node
  2. Stellen Sie den Workflow mit geladener Normals-LoRA in die Warteschlange
  3. Speichern Sie die resultierende Normal Map oder zeigen Sie sie in der Vorschau an



### 2\. Modell-Downloads

## Normals LoRA

marigold_v2_normals.safetensors → ComfyUI/models/loras/

## Normals VAE

marigold_v2_normals_vae.safetensors → ComfyUI/models/vae/

## Normals-Konditionierungs-Embedding

marigold_v2_normals_conditioning.safetensors → ComfyUI/models/embeddings/
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 loras/
    │   │   └── marigold_v2_normals.safetensors
    │   ├── 📂 vae/
    │   │   └── marigold_v2_normals_vae.safetensors
    │   └── 📂 embeddings/
    │       └── marigold_v2_normals_conditioning.safetensors
    

## Albedo-Schätzung

Schätzen Sie die Albedo (intrinsische Farbe) eines einzelnen Bildes und trennen Sie dabei die Materialfarbe von Beleuchtung und Schattierung. Die Ausgabe wird vom Node Marigold V2 Post-Process nach sRGB konvertiert. ![Vorschau des Marigold V2-Workflows zur Albedo-Schätzung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_marigold_v2_albedo_estimation-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Albedo Estimation: Marigold V2” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## flower_with_texture.png

`LoadImage`-Node · `flower_with_texture.png`

### 1\. Schritte zur Ausführung

  1. Laden Sie Ihr Eingabebild in den `LoadImage`-Node
  2. Stellen Sie den Workflow mit geladenem Albedo-LoRA in die Warteschlange
  3. Speichern Sie das resultierende Albedo-Bild oder rufen Sie die Vorschau auf



### 2\. Modelle herunterladen

## Albedo LoRA

marigold_v2_albedo.safetensors → ComfyUI/models/loras/

## Albedo VAE

marigold_v2_albedo_vae.safetensors → ComfyUI/models/vae/

## Albedo-Konditionierungs-Embedding

marigold_v2_albedo_conditioning.safetensors → ComfyUI/models/embeddings/
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 loras/
    │   │   └── marigold_v2_albedo.safetensors
    │   ├── 📂 vae/
    │   │   └── marigold_v2_albedo_vae.safetensors
    │   └── 📂 embeddings/
    │       └── marigold_v2_albedo_conditioning.safetensors
    

## Marigold V2 Post-Process Node

Jeder Workflow endet mit dem Node **Marigold V2 Post-Process** , der die roh dekodierte Vorhersage in ein darstellbares Bild umwandelt. Die Option **prediction** muss zur jeweiligen Aufgabe passen:

  * **depth** : normalisiert die Vorhersage so, dass nahe Oberflächen hell erscheinen
  * **normals** : rechnet Rohwerte in Einheits-Oberflächennormalen um
  * **albedo** : wandelt die Vorhersage in sRGB um



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/utility/marigold-v2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/utility/marigold-v2)

[SDPose Pose-Erkennung](https://docs.comfy.org/de/tutorials/utility/pose-detection-sdpose)[Depth Anything 3](https://docs.comfy.org/de/tutorials/utility/depth-anything-3)
