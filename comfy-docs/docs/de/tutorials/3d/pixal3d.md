---
url: https://docs.comfy.org/de/tutorials/3d/pixal3d/
title: Pixal3D in ComfyUI: Vom Einzelbild zu PBR-3D-Modellen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:38.511644+00:00
---

# Pixal3D in ComfyUI: Vom Einzelbild zu PBR-3D-Modellen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/3d/pixal3d/

## Auf dieser Seite

Nach oben

  * Pixal3D: Bild zu 3D-Modell
  * Pixal3D: Mehrere Ansichten zu 3D
  * So funktioniert es
  * Schritte zum Ausführen
  * Modelle herunterladen
    * Speicherort der Modelle



3D

# Pixal3D in ComfyUI: Vom Einzelbild zu PBR-3D-Modellen

Seite kopierenSeite kopieren

Pixal3D von Tencent ARC verwandelt ein Bild in ComfyUI in ein texturiertes 3D-Modell mit vollständigen PBR-Materialien.

Seite kopierenSeite kopieren

**Pixal3D** ist ein Open-Source-Image-to-3D-Modell von Tencent ARC, vorgestellt auf der SIGGRAPH 2026. Es verwandelt ein einzelnes Bild in ein detailgetreues 3D-Asset mit vollständigen PBR-Materialien. Die meisten 3D-nativen Generatoren synthetisieren Formen in einem kanonischen Raum und speisen Bildhinweise über Attention ein, wodurch die Zuordnung von Pixeln zu 3D mehrdeutig bleibt. Pixal3D setzt stattdessen auf pixelgenaue Generierung: Über Rückprojektion stellt es eine direkte Pixel-zu-3D-Korrespondenz her, sodass die Vorderseite des generierten Modells 1:1 zu Ihrem Eingabebild passt, ohne verzerrte oder falsch ausgerichtete Texturen.

### Pixal3D: Bild zu 3D-Modell

Laden Sie ein einzelnes Bild hoch. Generieren Sie ein detailgetreues 3D-Modell mit vollständigen PBR-Texturen, ausgerichtet an Ihrer Eingabeansicht. Dieser Workflow enthält außerdem die TRELLIS.2-Pipeline. Der Node `Boolean (Switch to Trellis2)` ist standardmäßig auf `false` gesetzt, wodurch die Pixal3D-Pipeline ausgeführt und das Pixal3D-Modell automatisch geladen wird. ![Vorschau des Pixal3D-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_pixal3d_trellis2_image_to_model-1.webp)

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

Führen Sie diesen Workflow sofort auf Comfy Cloud aus

## Workflow herunterladen

Laden Sie das JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Pixal3D & TRELLIS.2: Image to Model“

**Eingabematerialien** Laden Sie diese Datei in den Node `LoadImage` hoch:

## viking_wolf_rune_axe.png

Node `LoadImage` 122 · `viking_wolf_rune_axe.png`

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/viking_wolf_rune_axe.png)

### Pixal3D: Mehrere Ansichten zu 3D

Generieren Sie ein 3D-Modell aus einem Character-Turnaround-Sheet (Vorder-, Seiten- und Rückansicht auf einem Bild). Das Multiview-Modell nutzt die zusätzlichen Blickwinkel, um Geometrie zu rekonstruieren, die die Single-Image-Pipeline nicht erfassen kann, was präzisere Seiten- und Rückansichten ergibt. Verwenden Sie die Vorlage `Character Turnaround Sheet Generator` in der Vorlagenbibliothek, um das Turnaround-Sheet mit Nano Banana 2 zu erstellen, oder bereiten Sie ein eigenes Multiview-Bild vor, bei dem das Motiv vom Hintergrund getrennt ist. ![Vorschau des Pixal3D-Multi-Views-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_pixal3d_multi_views-1.webp)

## Auf Comfy Cloud ausführen

Führen Sie diesen Workflow sofort auf Comfy Cloud aus

## Workflow herunterladen

Laden Sie das JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Pixal3D: Multi Views to 3D“

**Eingabematerialien** Laden Sie diese Datei in den Node `LoadImage` hoch:

## character_turnaround_4view_sheet.png

Node `LoadImage` 364 · `character_turnaround_4view_sheet.png`

Der Workflow verwendet die unten aufgeführten Modelle. Laden Sie sie herunter und legen Sie sie in den entsprechenden Unterverzeichnissen von `models/` ab:

## Pixal3D Multiview UNet

pixal3d_multiview_int8_convrot.safetensors → ComfyUI/models/diffusion_models/

## Shape VAE

trellis_2_shape_vae_bf16.safetensors → ComfyUI/models/vae/

## Texture VAE

trellis_2_texture_vae_bf16.safetensors → ComfyUI/models/vae/

## DINOv3 CLIP vision

dino_v3_L_naf_fp32.safetensors → ComfyUI/models/clip_vision/

## BiRefNet Hintergrundentfernung

birefnet.safetensors → ComfyUI/models/background_removal/

## So funktioniert es

Pixal3D kombiniert kamerabewusste, pixelgenaue Generierung mit einer vollständigen Nachbearbeitungspipeline für Meshes:

  1. **Hintergrundentfernung** : BiRefNet entfernt den Hintergrund aus dem Eingabebild, und der Workflow schneidet das Motiv auf einen zentrierten Canvas zu. Ein Schalter ermöglicht das Überspringen der Hintergrundentfernung
  2. **Kameraschätzung** : MoGe schätzt die Geometrie und das Sichtfeld (FOV) der Kamera aus dem Bild. Das FOV steuert die pixelgenaue Konditionierung
  3. **Strukturgenerierung** : Ein spärliches Struktur-Latent wird gesampelt und zu Voxeln dekodiert und anschließend in ein grobes Mesh umgewandelt
  4. **Formverfeinerung** : Die Formstufe und die Upsampling-Stufe verfeinern das Mesh bis zur Zielauflösung (1536)
  5. **Texturgenerierung** : Eine Textur-Diffusionsstufe erzeugt PBR-Material-Voxel (Grundfarbe, Metallic, Roughness)
  6. **Nachbearbeitung** : DC-Remesh, QEM-Dezimation, UV-Unwrapping und Backen von Grundfarb-, Normal- und Ambient-Occlusion-Maps in das finale texturierte Mesh



## Schritte zum Ausführen

  1. **Bild laden** : Verwenden Sie den Node `LoadImage`, um ein einzelnes Bild des Objekts zu laden.
  2. **Workflow in die Warteschlange stellen** : Drücken Sie Strg (unter macOS Cmd) + Enter.
  3. **Auf die Pipeline warten** : Die Stufen Struktur, Form und Textur werden nacheinander ausgeführt, gefolgt von der Nachbearbeitung.
  4. **Ergebnis anzeigen** : Prüfen Sie das Mesh im Node `Preview3DAdvanced`. Das 3D-Modell wird unter `ComfyUI/output/3d/ComfyUI/` gespeichert.



## Modelle herunterladen

Laden Sie die von diesem Workflow verwendeten Modelle herunter. Beide Diffusions-Checkpoints sind erforderlich: Der Schalter legt fest, welcher davon läuft. Legen Sie sie in den jeweiligen `models/`-Unterordnern ab.

## Pixal3D UNet

pixal3d_int8_convrot.safetensors: Pixal3D-Diffusionsmodell, standardmäßig geladen

## TRELLIS.2 UNet

trellis_2_int8_convrot.safetensors: TRELLIS.2-Diffusionsmodell, geladen, wenn der Schalter auf `true` steht

## Shape VAE

trellis_2_shape_vae_bf16.safetensors: VAE für die Struktur- und Formdekodierung

## Texture VAE

trellis_2_texture_vae_bf16.safetensors: VAE für die Texturdekodierung

## DINOv3 CLIP Vision

dino_v3_L_naf_fp32.safetensors: CLIP-Vision-Encoder für die Bildkonditionierung

## MoGe Geometrie

moge_2_vitl_normal_fp16.safetensors: Tiefen- und Kameramodell für die pixelgenaue Konditionierung

## BiRefNet Hintergrundentfernung

birefnet.safetensors: Modell zur Hintergrundentfernung für die Vorverarbeitung

### Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │      ├── pixal3d_int8_convrot.safetensors
    │   │      └── trellis_2_int8_convrot.safetensors
    │   ├── 📂 vae/
    │   │      ├── trellis_2_shape_vae_bf16.safetensors
    │   │      └── trellis_2_texture_vae_bf16.safetensors
    │   ├── 📂 clip_vision/
    │   │      └── dino_v3_L_naf_fp32.safetensors
    │   ├── 📂 geometry_estimation/
    │   │      └── moge_2_vitl_normal_fp16.safetensors
    │   └── 📂 background_removal/
    │          └── birefnet.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/3d/pixal3d.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/3d/pixal3d)

[UltraTex](https://docs.comfy.org/de/tutorials/3d/ultratex)[TRELLIS.2](https://docs.comfy.org/de/tutorials/3d/trellis2)
