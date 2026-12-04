---
url: https://docs.comfy.org/de/tutorials/3d/idol/
title: Idol in ComfyUI: Bild zu 3D-Gaussian-Splat - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:38.394585+00:00
---

# Idol in ComfyUI: Bild zu 3D-Gaussian-Splat - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/3d/idol/

## Auf dieser Seite

Nach oben

  * Idol: Bild zu Gaussian Splat
  * Was Sie ändern können
  * Bevor Sie starten
  * Modelle herunterladen



3D

# Idol in ComfyUI: Bild zu 3D-Gaussian-Splat

Seite kopierenSeite kopieren

Idol ist Comfy-Orgs TripoSplat-Fine-Tune: ein Bild wird zum 3D-Gaussian-Splat, mit BiRefNet für den Hintergrund und Exporten als SPZ, GLB und Video.

Seite kopierenSeite kopieren

**Idol** ist Comfy-Orgs Fine-Tune von TripoSplat. Ein Bild eines Motivs hinein, ein 3D-Gaussian-Splat kommt heraus, und stilisierte Charaktere und Requisiten wirken schärfer als beim Basismodell. Der Workflow verwendet dieselben Nodes wie [TripoSplat](https://docs.comfy.org/de/tutorials/3d/triposplat): Es ändern sich nur die Checkpoints, daher gelten die dort erklärten Einstellungen auch hier. Er erfordert ComfyUI 0.23.0 oder neuer.

## Idol: Bild zu Gaussian Splat

Laden Sie ein einzelnes Motiv auf einem sauberen Hintergrund und starten Sie dann die Warteschlange. Drei Zweige laufen gleichzeitig und schreiben ein Orbit-Video, einen `.spz`-Splat und ein `.glb`-Mesh. ![Idol verwandelt ein Foto eines Polarbären, der Bass spielt, in einen 3D-Gaussian-Splat](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_idol_image_to_gaussian_splat-1.webp)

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

## Download Workflow

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach “Idol: Image to Gaussian Splat”

**Eingabematerial**

## polar_bear_bass_player.png

`LoadImage` Node 99

## Was Sie ändern können

  * **Image to Gaussian Splat** -Subgraph: `auto_remove_background` führt BiRefNet auf der Eingabe aus. Schalten Sie es daher aus, wenn das Bild bereits einen Alpha-Kanal besitzt. `num_gaussians` ist standardmäßig 262144, was dem Punktbudget der Vorlage entspricht; ein größerer Wert überabtastet lediglich dieselbe Oberfläche und kostet VRAM und Zeit.
  * **seed** ist auf 46 festgelegt. Ändern Sie ihn für Varianten des Oberflächendetails. Die Silhouette stammt immer aus dem Bild.
  * Die Modellauswahl lädt die Idol-Checkpoints. Tauschen Sie die mitgelieferten TripoSplat-Dateien ein, um die beiden Modelle anhand desselben Bildes zu vergleichen.



## Bevor Sie starten

  * Eine Ansicht als Eingabe, eine Ansicht als Ausgabe. Die Vorderansicht wird gut erfasst, die Seiten und die Rückseite werden dagegen abgeleitet, sodass dünne Teile wie Schienen, Schnüre oder Fellsträhnen ausdünnen oder Farbe vom entfernten Hintergrund annehmen.
  * Die GLB-Verzweigung führt SplatToMesh mit Auflösung 384 aus und gibt ein Mesh mit mehreren Millionen Dreiecken zurück. Sie ist langsam und ressourcenintensiv, daher sollten Sie sie überspringen, wenn das Splat das gewünschte Ergebnis ist.



## Modelle herunterladen

Fünf Dateien, insgesamt 3.52 GB.

## Diffusionsmodell: idol_fp16.safetensors

Idol-Checkpoint, 707 MB. In `ComfyUI/models/diffusion_models/` ablegen

## VAE: idol_decoder_fp16.safetensors

Splat-Decoder, 550 MB. In `ComfyUI/models/vae/` ablegen

## VAE: flux2-vae.safetensors

FLUX.2 VAE für Bild-Latents, 321 MB. In `ComfyUI/models/vae/` ablegen

## Vision-Encoder: dino_v3_vit_h_bf16.safetensors

DINOv3-Bildencoder, 1.57 GB. In `ComfyUI/models/clip_vision/` ablegen

## Hintergrundentfernung: birefnet.safetensors

BiRefNet-Maske, 424 MB. In `ComfyUI/models/background_removal/` ablegen

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── idol_fp16.safetensors
    │   ├── 📂 vae/
    │   │   ├── idol_decoder_fp16.safetensors
    │   │   └── flux2-vae.safetensors
    │   ├── 📂 clip_vision/
    │   │   └── dino_v3_vit_h_bf16.safetensors
    │   └── 📂 background_removal/
    │       └── birefnet.safetensors
    

Gewichte: [Comfy-Org/Idol](https://huggingface.co/Comfy-Org/Idol) oder der [ModelScope-Spiegel](https://modelscope.cn/models/Comfy-Org/Idol). Upstream-Modell: [speridlabs/idol](https://huggingface.co/speridlabs/idol). Basismodell: [VAST-AI-Research/TripoSplat](https://github.com/VAST-AI-Research/TripoSplat), [arXiv:2605.16355](https://arxiv.org/abs/2605.16355).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/3d/idol.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/3d/idol)

[OmniGen2](https://docs.comfy.org/de/tutorials/image/omnigen/omnigen2)[UltraTex](https://docs.comfy.org/de/tutorials/3d/ultratex)
