---
url: https://docs.comfy.org/de/tutorials/image/lens/lens/
title: Lens in ComfyUI: offenes 3.8B-Text-zu-Bild-Modell - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:41.278204+00:00
---

# Lens in ComfyUI: offenes 3.8B-Text-zu-Bild-Modell - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/lens/lens/

## Auf dieser Seite

Nach oben

  * Lens-Workflow für Text zu Bild
    * Lens: Text zu Bild
    * Loslegen
    * Lens Turbo: Text zu Bild
    * Loslegen
  * Lens: Modelldownload
  * Verfügbare Modelle



Lens

# Lens in ComfyUI: offenes 3.8B-Text-zu-Bild-Modell

Seite kopierenSeite kopieren

Microsofts offenes 3.8B-Lens-Modell für Text zu Bild in ComfyUI: Standard- und Turbo-Workflows mit Dual-Stream-MMDiT und semantischem FLUX.2-VAE.

Seite kopierenSeite kopieren

**Lens** ist ein offenes Text-zu-Bild-Modell von **Microsoft** , lizenziert unter der MIT-Lizenz. Mit **3.8 Milliarden** Parametern nutzt es eine **Dual-Stream-MMDiT** -Architektur mit Text-Encoder-Features von **GPT-OSS-20B** und dem **semantischen FLUX.2-VAE** , um eine wettbewerbsfähige Bildqualität mit deutlich weniger Rechenaufwand für das Training als größere T2I-Modelle zu liefern. **Wichtigste Modellmerkmale** :

  * **Dual-Stream-MMDiT-Architektur** : gemeinsame Bild-Text-Verarbeitung für kohärente Generierung
  * **Mehrschichtige Text-Features von GPT-OSS-20B** : reichhaltiges Textverständnis für präzise Prompt-Befolgung
  * **Semantischer FLUX.2-VAE** : hochgetreue Latent-Repräsentation
  * **Training mit gemischten Auflösungen** : unterstützt verschiedene Seitenverhältnisse ohne Zuschneiden
  * **Kompakte 3.8B-Größe** : läuft auf Consumer-GPUs mit 24 GB VRAM

**Weitere Links** :

  * [Paper (arXiv)](https://arxiv.org/abs/2605.21573)
  * [GitHub](https://github.com/microsoft/Lens)
  * [Hugging Face (Microsoft)](https://huggingface.co/microsoft/Lens)
  * [Hugging Face (Comfy-Org)](https://huggingface.co/Comfy-Org/Lens)



## Lens-Workflow für Text zu Bild

Sowohl die Standard- als auch die Turbo-Variante verwenden einen **Subgraph** -Node, um die Pipeline zur Text-zu-Bild-Generierung zu verwalten. Sie können den Subgraph öffnen, um die internen Nodes zu prüfen oder anzupassen.

## Mehr über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

### Lens: Text zu Bild

Geben Sie einen Text-Prompt ein und wählen Sie Auflösung und Seitenverhältnis. Generieren Sie ein hochwertiges Bild mit dem effizienten Lens-Text-zu-Bild-Modell. ![Vorschau des Lens-Workflows für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_lens_t2i-1.webp)

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Lens: Text to Image“

**Beispielausgabe** ![Beispielausgabe des Lens-Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_lens_t2i.png)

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

#### Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Gehen Sie zu **Vorlagen** und suchen Sie nach **Lens**
  3. Wählen Sie den Workflow **Lens**
  4. Laden Sie fehlende Modelle herunter (siehe Modelldownloads), geben Sie Ihren Prompt ein und klicken Sie auf **Queue**



### Lens Turbo: Text zu Bild

Geben Sie einen Text-Prompt ein und wählen Sie Auflösung, Seitenverhältnis und Inferenzschritte. Generieren Sie ein hochwertiges Bild mit dem Lens-Text-zu-Bild-Modell. ![Vorschau des Lens-Turbo-Workflows für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_lens_turbo_t2i-1.webp)

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Lens Turbo: Text to Image“

**Beispielausgabe** ![Beispielausgabe des Lens-Turbo-Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_lens_turbo_t2i.png)

#### Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Gehen Sie zu **Vorlagen** und suchen Sie nach **Lens Turbo**
  3. Wählen Sie den Workflow **Lens Turbo**
  4. Laden Sie fehlende Modelle herunter (siehe Modelldownloads), geben Sie Ihren Prompt ein und klicken Sie auf **Queue**



## Lens: Modelldownload

Alle Modelldateien finden Sie in [Comfy-Org/Lens](https://huggingface.co/Comfy-Org/Lens) auf Hugging Face.

## lens_bf16.safetensors

Diffusionsmodell für Lens (BF16).

## lens_turbo_bf16.safetensors

Diffusionsmodell für Lens Turbo (BF16).

## gpt_oss_20b_nvfp4.safetensors

Text-Encoder (GPT-OSS-20B), gemeinsam von Lens und Lens Turbo genutzt.

## flux2-vae.safetensors

VAE (FLUX.2), gemeinsam von Lens und Lens Turbo genutzt.

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   ├── lens_bf16.safetensors (or lens_mxfp8.safetensors)
    │   │   └── lens_turbo_bf16.safetensors (or lens_turbo_mxfp8.safetensors)
    │   ├── 📂 text_encoders/
    │   │   └── gpt_oss_20b_nvfp4.safetensors
    │   └── 📂 vae/
    │       └── flux2-vae.safetensors
    

## Verfügbare Modelle

Modell| Beschreibung| Inferenzschritte| Link  
---|---|---|---  
Lens| Standardmodell mit 3.8B Parametern: höhere Qualität, mehr Schritte| ~50| [Hugging Face](https://huggingface.co/microsoft/Lens)  
Lens Turbo| Destillierte Variante: schnellere Generierung mit weniger Schritten| ~8| [Hugging Face](https://huggingface.co/microsoft/Lens)  
  
War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/lens/lens.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/lens/lens)

[Anima Base v1](https://docs.comfy.org/de/tutorials/image/anima/anima)[PixelDiT](https://docs.comfy.org/de/tutorials/image/pixeldit/pixeldit)
