---
url: https://docs.comfy.org/de/tutorials/video/ltxv/
title: LTX-Video 0.9.5 in ComfyUI: Text zu Video, Bild zu Video, Multi-Frame-Steuerung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:55.719382+00:00
---

# LTX-Video 0.9.5 in ComfyUI: Text zu Video, Bild zu Video, Multi-Frame-Steuerung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/ltxv/

## Auf dieser Seite

Nach oben

  * Multi-Frame-Steuerung
  * Bild zu Video
    * LTXV: Bild zu Video
  * Text zu Video
    * LTXV: Text zu Video
  * Anforderungen



LTX

# LTX-Video 0.9.5 in ComfyUI: Text zu Video, Bild zu Video, Multi-Frame-Steuerung

Seite kopierenSeite kopieren

LTX-Video 0.9.5 in ComfyUI: Text zu Video, Bild zu Video und Multi-Frame-Steuerung über Start- und Endbild, inklusive Modell-Download und Einrichtung.

Seite kopierenSeite kopieren

[LTX-Video](https://huggingface.co/Lightricks/LTX-Video) ist ein sehr effizientes Videomodell von Lightricks. Entscheidend bei diesem Modell ist, ihm lange, beschreibende Prompts zu geben.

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

## Multi-Frame-Steuerung

Sie können das Video mit einer Reihe von Bildern steuern. Die Eingabebilder stehen zum Herunterladen bereit: [Startbild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/ltxv/multi-frame/house1.png) und [Endbild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/ltxv/multi-frame/house2.png). ![LTX-Video Multi-Frame-Steuerung](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/ltxv/multi-frame/workflow.webp)

Ziehen Sie das Video direkt in ComfyUI, um den Workflow auszuführen.

## Bild zu Video

### LTXV: Bild zu Video

Generieren Sie Videos aus Standbildern. ![LTXV Image to Video Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/ltxv_image_to_video-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “LTXV Image to Video” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## ltxv_image_to_video_input_image.jpg

`LoadImage`-Node 78 · `ltxv_image_to_video_input_image.jpg`

![ltxv_image_to_video_input_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/ltxv_image_to_video_input_image.jpg)

Ziehen Sie das Video direkt in ComfyUI, um den Workflow auszuführen.

## Text zu Video

### LTXV: Text zu Video

Generieren Sie Videos aus Text-Prompts. ![Vorschau des Workflows LTXV Text to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/ltxv_text_to_video-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „LTXV Text to Video“ suchen

Ziehen Sie das Video direkt in ComfyUI, um den Workflow auszuführen.

## Anforderungen

Laden Sie die folgenden Modelle herunter und platzieren Sie sie in den unten angegebenen Verzeichnissen:

## ltx-video-2b-v0.9.5.safetensors

Herunterladen und in ComfyUI/models/checkpoints/ ablegen

## t5xxl_fp16.safetensors

Herunterladen und in ComfyUI/models/text_encoders/ ablegen
    
    
    ├── checkpoints/
    │   └── ltx-video-2b-v0.9.5.safetensors
    └── text_encoders/
        └── t5xxl_fp16.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/ltxv.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/ltxv)

[LTX-2.0](https://docs.comfy.org/de/tutorials/video/ltx/ltx-2)[Wan Animate 2](https://docs.comfy.org/de/tutorials/video/wan/wan-animate-2)
