---
url: https://docs.comfy.org/de/tutorials/3d/trellis2/
title: TRELLIS.2 in ComfyUI: 3D-Modelle aus Bildern mit PBR-Texturen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:38.452453+00:00
---

# TRELLIS.2 in ComfyUI: 3D-Modelle aus Bildern mit PBR-Texturen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/3d/trellis2/

## Auf dieser Seite

Nach oben

  * TRELLIS.2: Bild zu 3D-Modell
  * Funktionsweise
  * Schritte zum Ausführen
  * Modelle herunterladen
    * Speicherort der Modelle



3D

# TRELLIS.2 in ComfyUI: 3D-Modelle aus Bildern mit PBR-Texturen

Seite kopierenSeite kopieren

Erzeugen Sie in ComfyUI aus einem Bild ein texturiertes 3D-Modell mit Microsofts offenem TRELLIS.2 (4B Parameter), gebündelt mit Pixal3D in einem Workflow.

Seite kopierenSeite kopieren

**TRELLIS.2** ist ein quelloffenes Image-to-3D-Modell von Microsoft Research und der Nachfolger von TRELLIS. Es ist ein Modell mit 4 Mrd. Parametern, das auf nativen 3D-VAEs mit 16-facher räumlicher Kompression und einer spärlichen Voxel-Repräsentation namens O-Voxel aufbaut und aus einem einzigen Bild detaillierte 3D-Assets mit vollständigen PBR-Materialien erzeugt. TRELLIS.2 teilt seine Basisarchitektur mit Pixal3D: Beide nutzen denselben DINOv3-Bildencoder, dieselben Form- und Textur-VAEs und dieselben Stufen zur Struktur-, Form- und Texturgenerierung. Nur das Hauptdiffusionsmodell und das Format der Konditionierung unterscheiden sich. Wenn Sie den [Pixal3D-Workflow](https://docs.comfy.org/de/tutorials/3d/pixal3d) bereits ausgeführt haben, ist die Einrichtung des Modells nahezu identisch.

### TRELLIS.2: Bild zu 3D-Modell

Laden Sie ein einzelnes Bild hoch. Generieren Sie mit TRELLIS.2 ein hochpräzises 3D-Modell mit vollständigen PBR-Texturen. Dieser Workflow enthält auch die Pixal3D-Pipeline. Um TRELLIS.2 auszuführen, setzen Sie den Node `Boolean (Switch to Trellis2)` auf `true`. Der Workflow wechselt automatisch zum TRELLIS.2-Modell und dessen Konditionierung. ![TRELLIS.2 Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_pixal3d_trellis2_image_to_model-1.webp)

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

Diesen Workflow direkt auf Comfy Cloud ausführen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Pixal3D & TRELLIS.2: Image to Model“ suchen

**Eingabematerialien** Laden Sie diese Datei in den Node `LoadImage` hoch:

## viking_wolf_rune_axe.png

Node `LoadImage` 122 · `viking_wolf_rune_axe.png`

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/viking_wolf_rune_axe.png)

## Funktionsweise

TRELLIS.2 erzeugt ein 3D-Asset in drei Diffusionsstufen und führt anschließend eine vollständige Mesh-Nachbearbeitungspipeline aus:

  1. **Hintergrundentfernung** : BiRefNet entfernt den Hintergrund aus dem Eingabebild, und der Workflow schneidet das Motiv auf einen zentrierten Canvas zu. Mit einem Schalter können Sie die Hintergrundentfernung überspringen
  2. **Strukturerzeugung** : Ein Latent für die sparse Struktur wird gesampelt und zu Voxeln dekodiert und dann in ein grobes Mesh umgewandelt
  3. **Formverfeinerung** : Die Formstufe und die Upsampling-Stufe verfeinern das Mesh bis zur Zielauflösung (1536)
  4. **Texturerzeugung** : Eine Textur-Diffusionsstufe erzeugt PBR-Materialvoxel (Basisfarbe, Metallic, Rauheit)
  5. **Nachbearbeitung** : DC-Remesh, QEM-Dezimierung, UV-Unwrapping und das Backen von Maps für Basisfarbe, Normalen und Ambient Occlusion in das finale texturierte Mesh



## Schritte zum Ausführen

  1. **Ein Bild laden** : Verwenden Sie den Node `LoadImage`, um ein einzelnes Bild des Objekts zu laden
  2. **Zur TRELLIS.2-Pipeline wechseln** : Setzen Sie `Boolean (Switch to Trellis2)` auf `true`. Der Workflow lädt den TRELLIS.2-Checkpoint automatisch
  3. **Workflow in die Warteschlange stellen** : Drücken Sie Strg (Cmd unter macOS) + Eingabetaste
  4. **Auf die Pipeline warten** : Die Phasen Struktur, Form und Textur laufen nacheinander ab, danach folgt die Nachbearbeitung
  5. **Ergebnis anzeigen** : Prüfen Sie das Mesh im Node `Preview3DAdvanced`. Das 3D-Modell wird unter `ComfyUI/output/3d/ComfyUI/` gespeichert



## Modelle herunterladen

Laden Sie die von diesem Workflow verwendeten Modelle herunter. Beide Diffusions-Checkpoints sind erforderlich: Der Schalter legt fest, welcher davon läuft. Legen Sie sie in den jeweiligen `models/`-Unterordnern ab.

## TRELLIS.2 UNet

trellis_2_int8_convrot.safetensors: TRELLIS.2-Diffusionsmodell, geladen, wenn der Schalter auf `true` steht

## Pixal3D UNet

pixal3d_int8_convrot.safetensors: Pixal3D-Diffusionsmodell, standardmäßig geladen

## Shape VAE

trellis_2_shape_vae_bf16.safetensors: VAE für die Struktur- und Formdekodierung

## Texture VAE

trellis_2_texture_vae_bf16.safetensors: VAE für die Texturdekodierung

## DINOv3 CLIP Vision

dino_v3_L_naf_fp32.safetensors: CLIP-Vision-Encoder für die Bildkonditionierung. Der entsprechende dino_v3_vit_l.safetensors aus dem TRELLIS.2-Repo funktioniert ebenfalls

## BiRefNet Hintergrundentfernung

birefnet.safetensors: Modell zur Hintergrundentfernung für die Vorverarbeitung

### Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │      ├── trellis_2_int8_convrot.safetensors
    │   │      └── pixal3d_int8_convrot.safetensors
    │   ├── 📂 vae/
    │   │      ├── trellis_2_shape_vae_bf16.safetensors
    │   │      └── trellis_2_texture_vae_bf16.safetensors
    │   ├── 📂 clip_vision/
    │   │      └── dino_v3_L_naf_fp32.safetensors
    │   └── 📂 background_removal/
    │          └── birefnet.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/3d/trellis2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/3d/trellis2)

[Pixal3D](https://docs.comfy.org/de/tutorials/3d/pixal3d)[TripoSplat](https://docs.comfy.org/de/tutorials/3d/triposplat)
