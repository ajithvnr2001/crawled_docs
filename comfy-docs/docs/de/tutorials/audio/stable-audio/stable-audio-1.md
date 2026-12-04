---
url: https://docs.comfy.org/de/tutorials/audio/stable-audio/stable-audio-1/
title: Stable Audio 1.0 in ComfyUI: Text-zu-Audio-Workflow - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:38.751135+00:00
---

# Stable Audio 1.0 in ComfyUI: Text-zu-Audio-Workflow - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/audio/stable-audio/stable-audio-1/

## Auf dieser Seite

Nach oben

  * Workflow
    * Stable Audio 1.0: Text zu Audio
  * Modell herunterladen
    * Checkpoint
    * Text-Encoder



Stable Audio

# Stable Audio 1.0 in ComfyUI: Text-zu-Audio-Workflow

Seite kopierenSeite kopieren

Erzeugen Sie Audioclips aus Text-Prompts in ComfyUI mit Stable Audio 1.0 von Stability AI, geladen als Checkpoint zusammen mit dem t5-base-Textencoder.

Seite kopierenSeite kopieren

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

**Stable Audio 1.0** ist das erste Open-Source-Modell von Stability AI zur Audiogenerierung. Es nimmt einen Text-Prompt entgegen und erzeugt einen Audioclip. In ComfyUI funktioniert es wie eine Standard-Pipeline für Text zu Audio: CLIP kodiert den Prompt, ein KSampler entrauscht das Latent, und das VAE dekodiert es zu Audio. **Verwandte Links** :

  * [Hugging Face (stabilityai/stable-audio-open-1.0)](https://huggingface.co/stabilityai/stable-audio-open-1.0)



## Workflow

### Stable Audio 1.0: Text zu Audio

Generieren Sie Audio aus Text-Prompts mit Stable Audio. ![Vorschau des Workflows Stable Audio 1.0: Text zu Audio](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_stable_audio_example-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach “Stable Audio 1.0: Text to Audio”

Der Workflow verwendet **Standard-Nodes von ComfyUI** : Es sind keine Custom Nodes erforderlich. Er lädt den Checkpoint von Stable Audio 1.0, kodiert Ihren Prompt über einen CLIP-Textencoder (t5-base), entrauscht das Latent-Audio mit einem KSampler und dekodiert es über das VAE des Modells zu Audio. **Verwendung** :

  1. **Load Checkpoint** : Der Node `CheckpointLoaderSimple` verwendet `stable-audio-open-1.0.safetensors`
  2. **Prompt schreiben** : Geben Sie Ihre Beschreibung im Node `CLIPTextEncode` ein (z. B. „heaven church electronic dance music“)
  3. **Dauer festlegen** : Passen Sie den Wert für die Länge im Node `EmptyLatentAudio` an (Standard: 47.6 Sekunden)
  4. Klicken Sie auf **Run** (`Ctrl/Cmd + Enter`), um zu generieren. Das Audio wird unter `ComfyUI/output/audio/` gespeichert.



## Modell herunterladen

Beim Laden des Workflows zeigt ComfyUI Ihnen Download-Links für alle fehlenden Modelle an. Für die manuelle Einrichtung laden Sie die unten aufgeführten Dateien herunter und legen sie in den richtigen Ordnern ab.

### Checkpoint

## stable-audio-open-1.0.safetensors

2.3GB. In models/checkpoints/ ablegen.

Legen Sie den Checkpoint hier ab:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 checkpoints/
    │       └── stable-audio-open-1.0.safetensors
    

### Text-Encoder

## t5-base.safetensors

Text-Encoder für die Prompt-Konditionierung. In models/text_encoders/ ablegen.

Legen Sie den Text-Encoder hier ab:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 text_encoders/
    │       └── t5-base.safetensors
    

Nachdem Sie die Dateien abgelegt haben, drücken Sie in ComfyUI **R** , um die Nodes zu aktualisieren und die neuesten Modelle zu laden.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/audio/stable-audio/stable-audio-1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/audio/stable-audio/stable-audio-1)

[MiniMax Music 3](https://docs.comfy.org/de/tutorials/audio/minimax/minimax-music-3)[Stable Audio 3](https://docs.comfy.org/de/tutorials/audio/stable-audio/stable-audio-3)
