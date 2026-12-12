---
url: https://docs.comfy.org/de/tutorials/image/chroma/chroma1/
title: Chroma1-HD und Chroma1 Radiance in ComfyUI: offenes Text zu Bild auf FLUX-Basis - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:22.480368+00:00
---

# Chroma1-HD und Chroma1 Radiance in ComfyUI: offenes Text zu Bild auf FLUX-Basis - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/chroma/chroma1/

## Auf dieser Seite

Nach oben

  * Chroma1-HD Text zu Bild
  * Chroma1 Radiance Text zu Bild
  * Modelle herunterladen



Chroma1

# Chroma1-HD und Chroma1 Radiance in ComfyUI: offenes Text zu Bild auf FLUX-Basis

Seite kopierenSeite kopieren

Die Vorlagen Chroma1-HD und Chroma1 Radiance in ComfyUI nutzen: Modelle, benötigte Dateien und Speicherort.

Seite kopierenSeite kopieren

Chroma1 ist eine Open-Weight-Familie für Text zu Bild, veröffentlicht unter Apache 2.0. Beide Modelle basieren auf der FLUX.1-Architektur und nutzen einen gemeinsamen T5-XXL-Textencoder. Sie laden den Encoder daher nur einmal herunter und verwenden ihn für beide Vorlagen erneut.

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

## Chroma1-HD Text zu Bild

Chroma1-HD ist ein Modell mit 8.9B Parametern auf Basis von FLUX.1-schnell, das als Basis-Checkpoint für Finetuning veröffentlicht wurde und nicht als fertig ausgearbeiteter Stil. ![Vorschau des Chroma1-HD-Workflows für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_chroma_text_to_image-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Chroma: Text to Image” suchen

Geben Sie einen Prompt ein und führen Sie ihn aus. Die Vorlage generiert mit 1024x1024 und akzeptiert einen negativen Prompt, den Sie bearbeiten können, ohne den Rest des Node-Graphen anzufassen.

## Chroma1 Radiance Text zu Bild

Chroma1 Radiance generiert im Pixelraum statt in komprimierten Latents und dekodiert daher ohne VAE-Datei. Das Modell ist experimentell: Der veröffentlichte Checkpoint wird noch trainiert, daher ist mit Detailartefakten zu rechnen, die spätere Releases entfernen sollten. ![Vorschau des Chroma1 Radiance Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_chroma1_radiance_text_to_image-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Chroma1 Radiance Text to Image“ suchen

Der Workflow ist ein einzelner Subgraph. Öffnen Sie ihn, um auf den Prompt, die Ausgabegröße und die Anzahl der Scheduler-Schritte zuzugreifen.

## Modelle herunterladen

**Chroma1-HD**

## Diffusion-Modell: Chroma1-HD-fp8mixed

Ablegen unter `ComfyUI/models/diffusion_models/`

## VAE: ae.safetensors

Ablegen unter `ComfyUI/models/vae/`

**Chroma1 Radiance**

## Diffusion-Modell: chroma-radiance-x0

Ablegen unter `ComfyUI/models/diffusion_models/`

**Textencoder für beide Vorlagen**

## Textencoder: t5xxl_fp8_e4m3fn_scaled

Ablegen unter `ComfyUI/models/text_encoders/`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/chroma/chroma1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/chroma/chroma1)

[Ming Image 0.2](https://docs.comfy.org/de/tutorials/image/ming-image/ming-image-0-1-design)[Cosmos-Predict2](https://docs.comfy.org/de/tutorials/image/cosmos/cosmos-predict2-t2i)
