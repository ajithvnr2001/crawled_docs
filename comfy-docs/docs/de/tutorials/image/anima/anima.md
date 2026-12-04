---
url: https://docs.comfy.org/de/tutorials/image/anima/anima/
title: Anima Base v1: Beispiel-Workflow f\u00fcr ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:40.377264+00:00
---

# Anima Base v1: Beispiel-Workflow für ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/anima/anima/

## Auf dieser Seite

Nach oben

  * Verfügbare Workflows
    * Anima Base v1: Text zu Bild
    * Loslegen
    * Einstellungen vergleichen
    * Anima Preview: Anime-Text-zu-Bild-Generierung
    * Loslegen
    * Einstellungen vergleichen
  * Anima: Modelldownload
    * Preview-Modell
  * Einschränkungen



Anima

# Anima Base v1: Beispiel-Workflow für ComfyUI

Seite kopierenSeite kopieren

Anima ist ein Text-zu-Bild-Modell mit 2 Mrd. Parametern von CircleStone Labs / Comfy Org, optimiert für Anime- und nicht-fotorealistische Illustrationen.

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

**Anima** ist ein offenes Text-zu-Bild-Modell von [CircleStone Labs](https://huggingface.co/circlestone-labs/Anima) in Partnerschaft mit Comfy Org. Mit **2 Milliarden** Parametern ist es darauf ausgelegt, hochwertige **Anime- und nicht-fotorealistische** Bilder zu generieren, ideal für Charaktere, Szenen und Concept Art. **Modell-Highlights** :

  * **Fokus auf Anime und künstlerische Illustration** : abgestimmt auf nicht-fotorealistische Kunststile
  * **Native Unterstützung in ComfyUI** : geladen mit den Standard-Nodes UNETLoader, CLIPLoader und VAELoader
  * **Qwen-3 0.6B Textencoder** : bietet starkes Sprachverständnis und hohe Prompt-Treue
  * **Kein Eingabebild erforderlich** : reine Text-zu-Bild-Generierung
  * **Kompakte Größe** : 2B-Diffusionsmodell, läuft problemlos auf Consumer-GPUs

**Verwandte Links** :

  * [Hugging Face (Anima)](https://huggingface.co/circlestone-labs/Anima)



## Verfügbare Workflows

Anima bietet zwei Workflows: die Basisversion für die Standardnutzung und eine Vorschauversion für den frühen Zugang. Beide Workflows verwenden einen **Subgraph** -Node, um die Text-zu-Bild-Generierungspipeline zu verwalten. Sie können den Subgraph öffnen, um die internen Nodes zu prüfen oder anzupassen.

## Mehr über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für eine modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

### Anima Base v1: Text zu Bild

Geben Sie einen Text-Prompt ein, der eine Anime- oder künstlerische Illustration beschreibt. Generieren Sie ein nicht fotorealistisches Bild, das sich auf Anime-Konzepte, -Charaktere oder -Stile konzentriert. ![Vorschau des Text-zu-Bild-Workflows Anima Base v1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_anima_base_v1-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Anima Base v1: Text to Image” suchen

**Beispielausgabe** ![Beispielausgabe von Anima Base v1](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_anima_base_v1.png)

#### Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version oder verwenden Sie [Comfy Cloud](https://cloud.comfy.org/?template=image_anima_base_v1&utm_source=docs&utm_medium=referral&utm_campaign=anima)
  2. Gehen Sie zu **Vorlage** und suchen Sie nach **Anima Base v1**
  3. Wählen Sie den Workflow **Anima Base v1: Text zu Bild** aus
  4. Laden Sie fehlende Modelle herunter (siehe Modelldownloads), geben Sie Ihren Prompt ein und klicken Sie auf **Queue**



#### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und Seed mit unterschiedlichen CFG-Werten und Step-Anzahlen, wobei Sampler und Scheduler auf er_sde und simple festgelegt sind. Das umrandete Bild verwendet die Standardeinstellungen der Vorlage. Vergleichen Sie innerhalb einer Zeile, wie sich Änderungen am CFG auswirken, und innerhalb einer Spalte, wie sich mehr Steps auswirken. ![Anima Base v1 bei CFG 1 bis 10 und vier Step-Anzahlen, mit er_sde und simple. Die Standardeinstellungen der Vorlage sind umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/anima-base.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=be8761f00fc2c4ad3637a075d579e84d) Das vollständige Raster auf dem Comfy Hub enthält jede Kombination aus CFG, Steps, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um den zugehörigen Workflow mit diesen Einstellungen zu laden.

## Vollständiges Einstellungsraster öffnen

4.400 Bilder dieses Workflows auf dem Comfy Hub, ein Prompt und ein Seed.

### Anima Preview: Anime-Text-zu-Bild-Generierung

Geben Sie einen Text-Prompt ein, um mit dem Anima-Modell ein Bild im Anime-Stil zu generieren. Konfigurieren Sie Einstellungen wie Steps und CFG-Scale, um die Ausgabe zu steuern. ![Vorschau des Text-zu-Bild-Workflows Anima Preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_anima_preview-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Anima Anime Text-to-Image Generation” suchen

**Beispielausgabe** ![Beispielausgabe von Anima Preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_anima_preview.png)

#### Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version oder verwenden Sie [Comfy Cloud](https://cloud.comfy.org/?template=image_anima_preview&utm_source=docs&utm_medium=referral&utm_campaign=anima)
  2. Gehen Sie zu **Vorlage** und suchen Sie nach **Anima Preview**
  3. Wählen Sie den Workflow **Anima Anime Text-zu-Bild-Generierung** aus
  4. Laden Sie fehlende Modelle herunter (siehe Modelldownloads), geben Sie Ihren Prompt ein und klicken Sie auf **Queue**



#### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und Seed mit unterschiedlichen CFG-Werten und Step-Anzahlen, wobei Sampler und Scheduler auf er_sde und simple festgelegt sind. Das umrandete Bild verwendet die Standardeinstellungen der Vorlage. Vergleichen Sie innerhalb einer Zeile, wie sich Änderungen am CFG auswirken, und innerhalb einer Spalte, wie sich mehr Steps auswirken. ![Anima Preview bei CFG 1 bis 10 und vier Step-Anzahlen, mit er_sde und simple. Die Standardeinstellungen der Vorlage sind umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/anima.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=4333939175bac90701ee2c60b3fe7ede) Das vollständige Raster auf dem Comfy Hub enthält jede Kombination aus CFG, Steps, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um den zugehörigen Workflow mit diesen Einstellungen zu laden.

## Vollständiges Einstellungsraster öffnen

4.400 Bilder dieses Workflows auf dem Comfy Hub, ein Prompt und ein Seed.

## Anima: Modelldownload

Alle Modelldateien finden Sie in [circlestone-labs/Anima](https://huggingface.co/circlestone-labs/Anima) auf Hugging Face.

## anima-base-v1.0.safetensors

Diffusionsmodell (2B) für Anima Base v1.

## qwen_3_06b_base.safetensors

Text-Encoder (Qwen-3 0.6B), von beiden Workflows gemeinsam genutzt.

## qwen_image_vae.safetensors

VAE, von beiden Workflows gemeinsam genutzt.

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── anima-base-v1.0.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen_3_06b_base.safetensors
    │   └── 📂 vae/
    │       └── qwen_image_vae.safetensors
    

### Preview-Modell

Wenn Sie den Preview-Workflow verwenden, laden Sie stattdessen das Preview-Diffusionsmodell herunter:

## anima-preview3-base.safetensors

Diffusionsmodell (2B) für Anima Preview.

**Speicherort des Preview-Modells**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 diffusion_models/
    │       └── anima-preview3-base.safetensors
    

## Einschränkungen

  * **Kein Realismus** : Das Modell ist bewusst für Anime- und Illustrationsstile ausgelegt; realistische Darstellungen sind nicht vorgesehen
  * **Schwache Textwiedergabe** : Hochauflösender Text und komplexe Typografie werden möglicherweise nicht klar wiedergegeben
  * **Schlichte Gestaltung** : Das Basismodell erzeugt einfachere Kompositionen; erweiterte künstlerische Stile erfordern möglicherweise eine Verfeinerung oder ein Fine-Tuning



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/anima/anima.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/anima/anima)

[ERNIE-Image](https://docs.comfy.org/de/tutorials/image/ernie-image/ernie-image)[Lens](https://docs.comfy.org/de/tutorials/image/lens/lens)
