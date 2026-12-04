---
url: https://docs.comfy.org/de/tutorials/utility/depth-anything-3/
title: Depth Anything 3 in ComfyUI: Tiefe, Pose und 3D-Rekonstruktion - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:53.835015+00:00
---

# Depth Anything 3 in ComfyUI: Tiefe, Pose und 3D-Rekonstruktion - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/utility/depth-anything-3/

## Auf dieser Seite

Nach oben

  * Einführung in ComfyUI Depth Anything 3
  * Modelle installieren
  * Beispiel-Workflows
    * Depth Anything 3: Bildtiefenschätzung
    * Schritte zum Ausführen
    * Depth Anything 3: Videotiefenschätzung
    * Schritte zum Ausführen
  * Modellvarianten
  * Community-Ressourcen



Tiefe & 3D

# Depth Anything 3 in ComfyUI: Tiefe, Pose und 3D-Rekonstruktion

Seite kopierenSeite kopieren

Depth Anything 3 in ComfyUI für Mono- und Multi-View-Tiefenschätzung, Kameraposen-Schätzung und 3D-Rekonstruktion aus Bildern und Videos.

Seite kopierenSeite kopieren

# Einführung in ComfyUI Depth Anything 3

[Depth Anything 3 (DA3)](https://github.com/ByteDance-Seed/Depth-Anything-3) von ByteDance Seed ist ein Vision Transformer, der aus beliebigen visuellen Eingaben räumlich konsistente Geometrie rekonstruiert, mit oder ohne bekannte Kameraposen. Ein einzelner reiner DINO-Encoder und eine einheitliche Depth-Ray-Repräsentation ermöglichen es, dass eine einzige Modellfamilie monokulare Tiefe, Multi-View-Tiefe, Kameraposenschätzung und 3D-Rekonstruktion abdeckt. Wichtigste Funktionen:

  * **Einheitliche monokulare und Multi-View-Tiefe** : Tiefe aus einem einzelnen Bild oder aus mehreren Ansichten schätzen
  * **Kameraposenschätzung** : Kamerapositionen aus ungeordneten Bildsätzen rekonstruieren
  * **3D-Rekonstruktion** aus Multi-View-Eingaben
  * **Video-Tiefenschätzung** : Tiefensequenzen pro Frame für Videoeingaben
  * **Mehrere Modellvarianten** : Small, Base, Mono/Metric Large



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

ComfyUI unterstützt die Depth Anything 3 Nodes jetzt nativ. Stellen Sie sicher, dass Sie auf die neueste Version von [ComfyUI](https://github.com/Comfy-Org/ComfyUI) aktualisiert haben, bevor Sie beginnen.

## Modelle installieren

Laden Sie die Checkpoints von Depth Anything 3 herunter und speichern Sie sie im entsprechenden ComfyUI-Ordner:

  * **Small** ([depth_anything_3_small.safetensors](https://huggingface.co/Comfy-Org/Depth-Anything-3/blob/main/geometry_estimation/depth_anything_3_small.safetensors)): leichtgewichtig, schnelle Inferenz
  * **Base** ([depth_anything_3_base.safetensors](https://huggingface.co/Comfy-Org/Depth-Anything-3/blob/main/geometry_estimation/depth_anything_3_base.safetensors)): ausgewogene Leistung
  * **Mono-Large** ([depth_anything_3_mono_large.safetensors](https://huggingface.co/Comfy-Org/Depth-Anything-3/blob/main/geometry_estimation/depth_anything_3_mono_large.safetensors)): am besten für monokulare Tiefe, inklusive Himmelserkennung
  * **Metric-Large** ([depth_anything_3_metric_large.safetensors](https://huggingface.co/Comfy-Org/Depth-Anything-3/blob/main/geometry_estimation/depth_anything_3_metric_large.safetensors)): metrische Tiefe in Metern, inklusive Himmelserkennung


    
    
    ComfyUI/
    ├── models/
    │   ├── geometry_estimation/
    │   │   ├── depth_anything_3_small.safetensors
    │   │   ├── depth_anything_3_base.safetensors
    │   │   ├── depth_anything_3_mono_large.safetensors
    │   │   └── depth_anything_3_metric_large.safetensors
    

## Beispiel-Workflows

### Depth Anything 3: Bildtiefenschätzung

Laden Sie ein Bild hoch und generieren Sie mit Depth Anything 3 eine Tiefenkarte. Betrachten Sie Originalbild und Tiefenausgabe im direkten Vergleich nebeneinander. ![Vorschau des Workflows zur Bildtiefenschätzung mit Depth Anything 3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_depth_anything3_image_depth_estimation-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Depth Anything 3: Image Depth Estimation“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## retro_futuristic_home.png

`LoadImage`-Node 85 · `retro_futuristic_home.png`

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/retro_futuristic_home.png)

### Schritte zum Ausführen

  1. **LoadImage** : Laden Sie Ihr Eingabebild.
  2. **LoadDA3Model** : Wählen Sie eine Variante von Depth Anything 3 aus.
  3. **Ausführen** : Klicken Sie auf Queue oder verwenden Sie `Cmd+Enter`.
  4. Der Workflow gibt eine Tiefenkarte und einen direkten Vergleich aus.



## Über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

### Depth Anything 3: Videotiefenschätzung

Laden Sie ein Video hoch, um eine Tiefensequenz für jedes Einzelbild zu generieren. Innerhalb des Subgraph teilt **GetVideoComponents** das eingegebene Video in Einzelbilder auf, **LoadDA3Model** lädt das Modell und **SetVideoComponents** setzt die Tiefenbilder wieder zu einer Videoausgabe zusammen. ![Vorschau des Workflows zur Videotiefenschätzung mit Depth Anything 3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_depth_anything3_video_depth_estimation-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Depth Anything 3: Video Depth Estimation“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadVideo`-Node hoch:

## empty_room_assembly.mp4

`LoadVideo`-Node 87 · `empty_room_assembly.mp4`

### Schritte zum Ausführen

  1. **LoadVideo** : Laden Sie Ihr Eingabevideo.
  2. **Modell auswählen** : Wählen Sie zwischen **Small** , **Base** , **Mono-Large** oder **Metric-Large**.
  3. **Ausführen** : Klicken Sie auf Queue oder verwenden Sie `Cmd+Enter`.
  4. Der Workflow gibt ein Video mit Tiefenkarten pro Einzelbild aus.



## Über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

## Modellvarianten

Variante| head_type| has_sky| has_confidence| camera_decoder| Geeignet für  
---|---|---|---|---|---  
**Small**|  dualdpt| ❌| ✅| ✅| Schnelle Inferenz, Mobilgeräte/Edge  
**Base**|  dualdpt| ❌| ✅| ✅| Ausgewogene Leistung  
**Mono-Large**|  dpt| ✅| ❌| ❌| Monokulare Tiefe mit Himmelserkennung  
**Metric-Large**|  dpt| ✅| ❌| ❌| Physikalische metrische Tiefe in Metern  
  
  * **Small** und **Base** verwenden den `dualdpt`-Head-Typ mit Konfidenzschätzung und Kamera-Decoder-Support für Multi-View-Anwendungen.
  * **Mono-Large** und **Metric-Large** verwenden den `dpt`-Head-Typ mit Himmelserkennung. Metric-Large gibt die Roh-Tiefe in Metern aus.



## Community-Ressourcen

  * [Depth Anything 3 GitHub (ByteDance-Seed)](https://github.com/ByteDance-Seed/Depth-Anything-3): Forschungsarbeit und Code
  * [Comfy-Org/Depth-Anything-3](https://huggingface.co/Comfy-Org/Depth-Anything-3): Offizielle Modellgewichte für ComfyUI



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/utility/depth-anything-3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/utility/depth-anything-3)

[Marigold V2](https://docs.comfy.org/de/tutorials/utility/marigold-v2)[MoGe](https://docs.comfy.org/de/tutorials/utility/moge)
