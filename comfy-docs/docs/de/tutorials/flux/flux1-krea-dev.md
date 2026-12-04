---
url: https://docs.comfy.org/de/tutorials/flux/flux1-krea-dev/
title: FLUX.1 Krea Dev in ComfyUI: Text-zu-Bild-Generierung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:40.316590+00:00
---

# FLUX.1 Krea Dev in ComfyUI: Text-zu-Bild-Generierung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/flux/flux1-krea-dev/

## Auf dieser Seite

Nach oben

  * FLUX.1 Krea Dev ComfyUI Workflow
    * FLUX.1 Krea Dev
    * 1\. Workflow-Dateien
    * 2\. Modelle manuell installieren
    * 3\. Schrittweise Prüfung, damit der Workflow korrekt läuft



FLUX

# FLUX.1 Krea Dev in ComfyUI: Text-zu-Bild-Generierung

Seite kopierenSeite kopieren

Bilder mit dem Open-Source-Modell FLUX.1 Krea Dev in ComfyUI generieren: natürliche Details und eigenständige Ästhetik von Black Forest Labs und Krea.

Seite kopierenSeite kopieren

![FLUX.1 Krea Dev Plakat](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flux_1_krea_dev_poster.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=79640b1911971da78cf2bedb7b3b75ca) [FLUX.1 Krea Dev](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev) ist ein fortschrittliches Text-zu-Bild-Modell, das in Zusammenarbeit von Black Forest Labs (BFL) und Krea entwickelt wurde. Es ist derzeit das beste Open-Source-FLUX-Modell und speziell für die Text-zu-Bild-Generierung konzipiert. **Modellfunktionen**

  * **Einzigartiger ästhetischer Stil** : Fokussiert sich auf die Generierung von Bildern mit eigenständiger Ästhetik und vermeidet das typische „KI-Aussehen“
  * **Natürliche Details** : Erzeugt keine ausgebrannten Lichter und bewahrt eine natürliche Detailwiedergabe
  * **Außergewöhnlicher Realismus** : Bietet herausragenden Realismus und hervorragende Bildqualität
  * **Vollständig kompatible Architektur** : Architekturdesign, das vollständig mit FLUX.1 [dev] kompatibel ist

**Modelllizenz** Dieses Modell wird unter der [flux-1-dev-non-commercial-license](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev/blob/main/LICENSE.md) veröffentlicht.

## FLUX.1 Krea Dev ComfyUI Workflow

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

### FLUX.1 Krea Dev

Ein feinabgestimmtes FLUX-Modell, das den Fotorealismus an die Grenze treibt. ![FLUX.1 Krea Dev Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/flux1_krea_dev-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow auf Comfy Cloud ausführen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Flux.1 Krea Dev“ suchen

**Beispielausgabe** ![FLUX.1 Krea Dev Beispielausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/flux1_krea_dev.png)

#### 1\. Workflow-Dateien

#### 2\. Modelle manuell installieren

Bitte laden Sie die folgenden Modelldateien herunter: **Diffusionsmodell**

  * [flux1-krea-dev_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/FLUX.1-Krea-dev_ComfyUI/blob/main/split_files/diffusion_models/flux1-krea-dev_fp8_scaled.safetensors)

Wenn Sie eine höhere Qualität anstreben und über ausreichend VRAM verfügen, können Sie die ursprünglichen Modellgewichte ausprobieren

  * [flux1-krea-dev.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev/blob/main/flux1-krea-dev.safetensors)



Für die Datei `flux1-dev.safetensors` müssen Sie vor dem Herunterladen über den Browser der Vereinbarung [black-forest-labs/FLUX.1-Krea-dev](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev/) zustimmen.

Wenn Sie bereits FLUX-bezogene Workflows verwendet haben, sind die folgenden Modelle identisch und müssen nicht erneut heruntergeladen werden **Text-Encoder**

  * [clip_l.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/clip_l.safetensors?download=true)
  * [t5xxl_fp16.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors?download=true) Empfohlen, wenn Ihr VRAM größer als 32 GB ist.
  * [t5xxl_fp8_e4m3fn.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp8_e4m3fn.safetensors) Für wenig VRAM

**VAE**

  * [ae.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-schnell/blob/main/ae.safetensors?download=true)

Speicherort der Dateien:
    
    
    ComfyUI/
    ├── models/
    │   ├── diffusion_models/
    │   │   └── flux1-krea-dev_fp8_scaled.safetensors or flux1-krea-dev.safetensors
    │   ├── text_encoders/
    │   │   ├── clip_l.safetensors
    │   │   └── t5xxl_fp16.safetensors or t5xxl_fp8_e4m3fn.safetensors
    │   ├── vae/
    │   │   └── ae.safetensors
    
    

#### 3\. Schrittweise Prüfung, damit der Workflow korrekt läuft

Wenn Sie nur über wenig VRAM verfügen, läuft dieses Modell auf Ihrem Gerät möglicherweise nicht flüssig. Sie können abwarten, bis die Community eine FP8- oder GGUF-Version bereitstellt.

Bitte prüfen Sie anhand des folgenden Bildes, ob alle Modelldateien korrekt geladen wurden ![ComfyUI FLUX Krea Dev-Workflow](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flux_1_krea_dev_guide.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=8475817d518de939bb6c5aabf8c1770e)

  1. Stellen Sie sicher, dass `flux1-krea-dev_fp8_scaled.safetensors` oder `flux1-krea-dev.safetensors` im Node `Load Diffusion Model` geladen ist 
     * `flux1-krea-dev_fp8_scaled.safetensors` wird für Anwender mit wenig VRAM empfohlen
     * `flux1-krea-dev.safetensors` sind die ursprünglichen Gewichte. Wenn Sie über ausreichend VRAM verfügen, etwa 24 GB, können Sie diese für bessere Qualität verwenden
  2. Stellen Sie sicher, dass die folgenden Modelle im Node `DualCLIPLoader` geladen sind: 
     * clip_name1: t5xxl_fp16.safetensors oder t5xxl_fp8_e4m3fn.safetensors
     * clip_name2: clip_l.safetensors
  3. Stellen Sie sicher, dass `ae.safetensors` im Node `Load VAE` geladen ist
  4. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/flux/flux1-krea-dev.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/flux/flux1-krea-dev)

[FLUX.2 Klein](https://docs.comfy.org/de/tutorials/flux/flux-2-klein)[FLUX.1 Kontext Dev](https://docs.comfy.org/de/tutorials/flux/flux-1-kontext-dev)
