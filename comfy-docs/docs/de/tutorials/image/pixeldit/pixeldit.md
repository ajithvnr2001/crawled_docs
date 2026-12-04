---
url: https://docs.comfy.org/de/tutorials/image/pixeldit/pixeldit/
title: PixelDiT in ComfyUI: Text zu Bild im Pixelraum von NVIDIA - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:41.868841+00:00
---

# PixelDiT in ComfyUI: Text zu Bild im Pixelraum von NVIDIA - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/pixeldit/pixeldit/

## Auf dieser Seite

Nach oben

  * PixelDiT-Workflow für Text zu Bild
    * Steuerelemente des Workflows
  * Modelldownload
    * Speicherort der Modelle



PixelDiT

# PixelDiT in ComfyUI: Text zu Bild im Pixelraum von NVIDIA

Seite kopierenSeite kopieren

PixelDiT in ComfyUI für 1024px Text zu Bild direkt im Pixelraum, ohne VAE kodieren oder dekodieren.

Seite kopierenSeite kopieren

**PixelDiT** ist NVIDIAs Diffusion-Transformer im Pixelraum für die Text-zu-Bild-Generierung mit 1024px. Anders als traditionelle Diffusionsmodelle, die im Latent-Raum arbeiten, erzeugt PixelDiT Bilder direkt im Pixelraum mit einer Dual-Level-DiT-Architektur: ein Patch-Level-DiT kombiniert mit einem Pixel-Level-DiT, dazu MM-DiT-Fusion für gemeinsame Attention zwischen Text- und Bild-Tokens. **Modell-Highlights** :

  * **VAE-frei** : erzeugt direkt im Pixelraum; kein traditionelles VAE-Kodieren/Dekodieren
  * **Dual-Level-DiT** : Patch-Level-DiT + Pixel-Level-DiT für hochwertige Generierung
  * **Mehrere Seitenverhältnisse** : Basisauflösung von 1024px mit Unterstützung für mehrere Seitenverhältnisse
  * **~1.3 Mrd. Parameter** : effizient genug für Consumer-GPUs
  * **Lizenz** : NSCLv1 (nur nicht-kommerzielle Forschung/Evaluierung)

**Verwandte Links** :

  * [Offizielles Modell auf Hugging Face](https://huggingface.co/nvidia/PixelDiT-1300M-1024px)
  * [Comfy-Org/PixelDiT](https://huggingface.co/Comfy-Org/PixelDiT)



## PixelDiT-Workflow für Text zu Bild

![PixelDiT-Workflow für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_pixeldit_t2i-1.webp)

## Workflow herunterladen

Laden Sie JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „PixelDiT: Text to Image“.

## Auf Comfy Cloud ausführen

In Cloud öffnen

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

Der Workflow besteht aus drei Haupt-Nodes:

  1. **ResolutionSelector** : Wählen Sie die gewünschte Ausgabeauflösung.
  2. **Text to Image (PixelDiT) Subgraph** : der zentrale Node für die Generierung mit sichtbaren Steuerelementen für Prompt, Seed, Modellauswahl und Auflösung.
  3. **SaveImage** : speichert das generierte Bild.



## Mehr über Subgraphs erfahren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. Lesen Sie die Subgraph-Dokumentation, um zu erfahren, wie Sie den Workflow anpassen und erweitern.

### Steuerelemente des Workflows

Die sichtbaren Steuerelemente des Subgraph-Nodes **Text to Image (PixelDiT)** umfassen:

Steuerelement| Beschreibung  
---|---  
**Positive Prompt**|  Der Text-Prompt, der beschreibt, welches Bild Sie generieren möchten  
**Negative Prompt**|  Text, der beschreibt, was im generierten Bild vermieden werden soll  
**Seed**|  Zufälliger Seed für die Reproduzierbarkeit  
**UNet Model**|  Auswahl des PixelDiT-Modell-Checkpoints  
**CLIP Model**|  Auswahl des Text-Encoder-Modells  
  
## Modelldownload

PixelDiT verwendet zwei Modelldateien: einen Text-Encoder und das Diffusionsmodell.

## Text Encoder

gemma_2_2b_it_elm_bf16.safetensors: Gemma-2-2B-IT Text-Encoder

## Diffusion Model

pixeldit_1300m_1024px_bf16.safetensors: PixelDiT 1300M 1024px Diffusionsmodell

### Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── gemma_2_2b_it_elm_bf16.safetensors
    │   └── 📂 diffusion_models/
    │          └── pixeldit_1300m_1024px_bf16.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/pixeldit/pixeldit.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/pixeldit/pixeldit)

[Lens](https://docs.comfy.org/de/tutorials/image/lens/lens)[PiD Latent-Upscale](https://docs.comfy.org/de/tutorials/image/nvidia/pid-latent-upscale)
