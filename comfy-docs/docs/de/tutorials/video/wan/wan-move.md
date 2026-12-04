---
url: https://docs.comfy.org/de/tutorials/video/wan/wan-move/
title: ComfyUI Wan-Move Workflow-Beispiel - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:56.998229+00:00
---

# ComfyUI Wan-Move Workflow-Beispiel - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan-move/

## Auf dieser Seite

Nach oben

  * Wan-Move Workflow für Bild zu Video
  * Modell-Links



Wan2.1

# ComfyUI Wan-Move Workflow-Beispiel

Seite kopierenSeite kopieren

Erzeugen Sie bewegungssteuerbare Videos mit Wan-Move in ComfyUI: Steuern Sie die Objektbewegung über Punkt-Trajektorien für präzise Bild-zu-Video-Generierung.

Seite kopierenSeite kopieren

**Wan-Move** ist ein bewegungssteuerbares Framework zur Videogenerierung, das von Alibabas Tongyi Lab entwickelt wurde. Es ermöglicht Ihnen, die Bewegung von Objekten in generierten Videos zu steuern, indem Sie Punkttrajektorien auf dem Eingabebild festlegen. Dadurch wird die Bild-zu-Video-Generierung präziser und besser kontrollierbar. **Wichtigste Funktionen** :

  * **Hochwertige Bewegungssteuerung in 5 s bei 480p** : Generiert 5-sekündige Videos in 480p mit feingranularer Bewegungssteuerung
  * **Latent Trajectory Guidance** : Stellt Bewegungsbedingungen dar, indem Merkmale des ersten Frames entlang der Trajektorien propagiert werden
  * **Feingranulare Steuerung auf Punktebene** : Objektbewegungen werden durch dichte Punkttrajektorien dargestellt, was eine präzise Steuerung auf Regionsebene ermöglicht
  * **Keine Änderungen an der Architektur** : Fügt sich nahtlos in Wan-I2V-14B ein, ohne zusätzliche Bewegungsmodule

**Weiterführende Links** :

  * [GitHub](https://github.com/ali-vilab/Wan-Move)
  * [Hugging Face](https://huggingface.co/Ruihang/Wan-Move-14B-480P)
  * [Paper](https://arxiv.org/abs/2512.08765)



## Wan-Move Workflow für Bild zu Video

Vorschau der Workflow-Ausgabe: ![Wan-Move Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wanmove_480p-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan-Move Motion-Control Image to Video“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## snowboard_rush.png

`LoadImage`-Node · `snowboard_rush.png`

![snowboard_rush.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/snowboard_rush.png)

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

## Modell-Links

## Checkpoint: Wan21-WanMove

In `ComfyUI/models/diffusion_models/` ablegen

## LoRA: LightX2V Distilled

In `ComfyUI/models/loras/` ablegen

## Text Encoder: umt5

In `ComfyUI/models/text_encoders/` ablegen

## CLIP Vision: clip_vision_h

In `ComfyUI/models/clip_vision/` ablegen

## VAE: wan_2.1_vae

In `ComfyUI/models/vae/` ablegen

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── 📂 clip_vision/
    │   │      └── clip_vision_h.safetensors
    │   ├── 📂 loras/
    │   │      └── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── Wan21-WanMove_fp8_scaled_e4m3fn_KJ.safetensors
    │   └── 📂 vae/
    │          └── wan_2.1_vae.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan-move.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan-move)

[Wan2.1 VACE](https://docs.comfy.org/de/tutorials/video/wan/vace)[Wan-Alpha](https://docs.comfy.org/de/tutorials/video/wan/wan-alpha)
