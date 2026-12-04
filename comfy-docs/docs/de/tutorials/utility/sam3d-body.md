---
url: https://docs.comfy.org/de/tutorials/utility/sam3d-body/
title: SAM 3D Body: 3D-Mesh eines Menschen aus Video in ComfyUI extrahieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:54.627807+00:00
---

# SAM 3D Body: 3D-Mesh eines Menschen aus Video in ComfyUI extrahieren - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/utility/sam3d-body/

## Auf dieser Seite

Nach oben

  * SAM 3D Body: 3D-Mesh des menschlichen Körpers aus einem Video extrahieren
  * So funktioniert es
  * Schritte zum Ausführen
  * Modelldownload
    * Speicherort der Modelle



Posen & Erkennung

# SAM 3D Body: 3D-Mesh eines Menschen aus Video in ComfyUI extrahieren

Seite kopierenSeite kopieren

Extrahieren Sie mit SAM 3D Body ein Ganzkörper-3D-Mesh aus einem Video, inklusive Pose- und Form-Schätzung, Mimik und gerendertem Mesh-Overlay-Video.

Seite kopierenSeite kopieren

**SAM 3D Body** ist ein Open-Source-Modell, das aus einem einzelnen Video ein Ganzkörper-3D-Mesh des Menschen rekonstruiert. Es kombiniert Video-Tracking, Personenerkennung und Mesh-Vorhersage, um den menschlichen Körper mit Pose, Form und Gesichtsausdrücken zu rekonstruieren, und rendert das wiederhergestellte Rig anschließend zurück auf das Video. Der Workflow eignet sich für das Prototyping von Motion Capture, biomechanische Analysen und die Previsualisierung von Charakteranimationen.

### SAM 3D Body: 3D-Mesh des menschlichen Körpers aus einem Video extrahieren

Laden Sie ein Video einer Person. Extrahieren Sie ein Ganzkörper-3D-Mesh des Menschen mit Pose, Form und Gesichtsausdrücken, das als Overlay-Video gerendert wird. ![Vorschau des SAM 3D Body-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_sam3d_body-1.webp)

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

## Auf Comfy Cloud ausführen

Diesen Workflow sofort auf Comfy Cloud ausführen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „SAM 3D Body: 3D Human Mesh Extraction From Video“ suchen

**Eingabematerialien** Laden Sie diese Datei in den `LoadVideo`-Node hoch:

## woman_holding_water_glass.mp4

`LoadVideo`-Node 85 · `woman_holding_water_glass.mp4`

## So funktioniert es

  1. **Video-Tracking** : SAM3 verfolgt die Person über die Videoframes hinweg. Tracking ist praktisch erforderlich, wenn mehrere Personen im Clip auftauchen, und verbessert die Erkennungsgenauigkeit im Allgemeinen
  2. **Personenerkennung** : RT-DETR erkennt die Begrenzungsrahmen der Person, gesteuert durch den Text-Prompt (`person`)
  3. **Mesh-Vorhersage** : SAM 3D Body sagt das 3D-Mesh des gesamten Körpers aus den getrackten Frames voraus, mit optionalem MoGe-Kamera-Sichtfeld für eine genauere Ausrichtung am Quellvideo
  4. **Gesichtsausdrücke** : ein MediaPipe-basierter Schritt ergänzt Gesichtsausdrücke, die das Basismodell nicht erkennt
  5. **Glättung** : die Mesh-Sequenz wird über die Zeit geglättet
  6. **Rendering** : eine Pose-Datei (GLB) wird erstellt und das Mesh zurück auf das Video gerendert und anschließend als Ausgabevideo gespeichert



## Schritte zum Ausführen

  1. **Video laden** : Verwenden Sie den Node `LoadVideo`, um ein Video einer Person zu laden.
  2. **Workflow in die Warteschlange stellen** : Drücken Sie Strg (unter macOS Cmd) + Eingabetaste.
  3. **Auf die Pipeline warten** : Tracking, Erkennung, Mesh-Vorhersage und Rendering laufen nacheinander ab.
  4. **Ergebnis anzeigen** : Prüfen Sie das Mesh im Node `Preview3D`. Das Überlagerungsvideo wird unter `ComfyUI/output/video/SAM3D_body/` gespeichert.



## Modelldownload

Laden Sie das Modell SAM 3D Body und die erforderlichen Dateien herunter. Legen Sie sie in den jeweiligen `models/`-Unterordnern ab.

## SAM3 multiplex checkpoint

sam3.1_multiplex_fp16.safetensors: SAM3-Multiplex-Checkpoint für Video-Tracking

## SAM 3D Body detection

sam_3d_body_dinov3_bf16.safetensors: Erkennungsmodell für SAM 3D Body (DINOv3-Backbone)

## MoGe geometry

moge_2_vitl_normal_fp16.safetensors: optionale Kamera-FOV-Schätzung für die Ausrichtung

## RT-DETR person detector

rt_detr_v4-x-hgnet_fp32.safetensors: RT-DETR-Modell zur Personenerkennung

### Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │      └── sam3.1_multiplex_fp16.safetensors
    │   ├── 📂 detection/
    │   │      └── sam_3d_body_dinov3_bf16.safetensors
    │   ├── 📂 geometry_estimation/
    │   │      └── moge_2_vitl_normal_fp16.safetensors
    │   └── 📂 diffusion_models/
    │          └── rt_detr_v4-x-hgnet_fp32.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/utility/sam3d-body.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/utility/sam3d-body)

[RMBG 3.0](https://docs.comfy.org/de/tutorials/utility/rmbg-3-0)[MediaPipe Gesichtserkennung](https://docs.comfy.org/de/tutorials/utility/face-detection/mediapipe)
