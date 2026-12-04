---
url: https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-edit-2511/
title: Qwen-Image-Edit-2511 in ComfyUI: Konsistente Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:42.169519+00:00
---

# Qwen-Image-Edit-2511 in ComfyUI: Konsistente Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-edit-2511/

## Auf dieser Seite

Nach oben

  * Beispiel für einen nativen ComfyUI-Workflow mit Qwen-Image-Edit-2511
    * Qwen Image Edit 2511: Materialaustausch
    * 1\. Workflow-Datei
    * 2\. Modelle herunterladen
    * Mehrere Blickwinkel mit Qwen-Image-Edit-2511 und dem 3D Camera-Node
    * Kamerawinkel-Steuerung



Qwen

# Qwen-Image-Edit-2511 in ComfyUI: Konsistente Bildbearbeitung

Seite kopierenSeite kopieren

Bilder mit Qwen-Image-Edit-2511 in ComfyUI bearbeiten: bessere Charakter- und Mehrpersonen-Konsistenz, integrierte LoRAs, Materialaustausch.

Seite kopierenSeite kopieren

**Qwen-Image-Edit-2511** ist eine verbesserte Version von Qwen-Image-Edit-2509 mit mehreren Neuerungen, darunter eine deutlich bessere Konsistenz. Dieses Modell überträgt die einzigartigen Text-Rendering-Fähigkeiten von Qwen-Image auf Bearbeitungsaufgaben und ermöglicht präzise Textbearbeitung mit kombinierter semantischer und auf das Erscheinungsbild bezogener Bearbeitung. **Wichtigste Verbesserungen in Qwen-Image-Edit-2511** :

  * **Bilddrift verringern** : Verbesserte Stabilität bei Bearbeitungsvorgängen
  * **Verbesserte Charakter-Konsistenz** : Bessere Bewahrung von Identität und visuellen Merkmalen bei fantasievollen Bearbeitungen
  * **Mehrpersonen-Konsistenz** : Hochpräzise Fusion mehrerer Personenbilder zu stimmigen Gruppenaufnahmen
  * **Integrierte LoRA-Fähigkeiten** : Beliebte Community-LoRAs sind direkt im Basismodell enthalten
  * **Verbesserte Generierung von Industriedesign** : Bessere Unterstützung für industrielles Produktdesign in Serie und Materialaustausch
  * **Gestärktes geometrisches Reasoning** : Direkte Generierung von Hilfskonstruktionslinien für Design oder Annotation

**Offizielle Links** :

  * [GitHub Repository](https://github.com/QwenLM/Qwen-Image)
  * [Hugging Face](https://huggingface.co/Qwen/Qwen-Image-Edit-2511)
  * [ModelScope](https://modelscope.cn/models/Qwen/Qwen-Image-Edit-2511)
  * [Tech Report](https://qianwen-res.oss-cn-beijing.aliyuncs.com/Qwen-Image/Qwen_Image.pdf)
  * [Blog](https://qwen.ai/blog?id=qwen-image-edit-2511)



## Beispiel für einen nativen ComfyUI-Workflow mit Qwen-Image-Edit-2511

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

### Qwen Image Edit 2511: Materialaustausch

Ersetzen Sie Materialien in Objekten (zum Beispiel bei Möbeln), indem Sie Referenzbilder mit Qwen-Image-Edit-2511 kombinieren. ![Vorschau des Qwen-Image-Edit-2511-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_image_edit_2511-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Qwen Image Edit 2511 - Material Replacement” suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## leather_sofa.png

`LoadImage`-Node 41 · `leather_sofa.png`

## texture_fur.png

`LoadImage`-Node 83 · `texture_fur.png`

![leather_sofa.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/leather_sofa.png)![texture_fur.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/texture_fur.png)

**Beispielausgabe**

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/leather_sofa.png)![Beispielausgabe von Qwen-Image-Edit-2511](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_qwen_image_edit_2511.png)

### 1\. Workflow-Datei

Nachdem Sie ComfyUI aktualisiert haben, finden Sie die Workflow-Datei in den Vorlagen, oder Sie ziehen die Workflow-Vorschau oben in ComfyUI, um sie zu laden.

### 2\. Modelle herunterladen

**Text-Encoder**

  * [qwen_2.5_vl_7b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/HunyuanVideo_1.5_repackaged/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors)

**LoRA (optional: für die 4-Schritte-Beschleunigung mit Lightning)**

  * [Qwen-Image-Edit-2511-Lightning-4steps-V1.0-bf16.safetensors](https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning/blob/main/Qwen-Image-Edit-2511-Lightning-4steps-V1.0-bf16.safetensors)

**Diffusionsmodelle**

  * [qwen_image_edit_2511_bf16.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_edit_2511_bf16.safetensors)

**VAE**

  * [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors)

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   ├── 📂 loras/
    │   │      └── Qwen-Image-Edit-2511-Lightning-4steps-V1.0-bf16.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── qwen_image_edit_2511_bf16.safetensors
    │   └── 📂 vae/
    │          └── qwen_image_vae.safetensors
    

### Mehrere Blickwinkel mit Qwen-Image-Edit-2511 und dem 3D Camera-Node

Laden Sie ein Foto, kreisen Sie mit einer 3D-Kamera um das Motiv, und Qwen-Image-Edit-2511 rendert dasselbe Motiv aus dem von Ihnen gewählten Winkel. Die Vorlage kombiniert das Edit-Modell mit dem Multiple-Angles-LoRA, sodass Sie ein Eingabebild aus jedem beliebigen Winkel neu aufnehmen können. ![Vorschau des Qwen-Image-Edit-2511-Workflows für mehrere Blickwinkel](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_qwen_multiangle.app-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Generate Multiple Angles with 3D Camera Node” suchen

**Eingabematerial** Laden Sie diese Datei in den `LoadImage`-Node hoch:

## cyber_genesis.png

`LoadImage`-Node 1

#### Kamerawinkel-Steuerung

Der Node **Kamerawinkel-Prompt erstellen** fügt oberhalb seiner Winkelfelder ein 3D-Viewport hinzu. Wählen Sie im Viewport einen Blickpunkt, und der Node schreibt eine Aufnahmebeschreibung wie `front view eye-level shot medium shot` in den Workflow-Prompt, sodass Sie sie nicht von Hand eingeben müssen. Die Winkelfelder folgen mit, während Sie sich bewegen.

  * **Kamera / Objekt** : **Kamera** bewegt Sie um das Motiv herum, **Objekt** blickt durch die Linse und dreht stattdessen das Motiv.
  * **Horizontaler Winkel, Vertikaler Winkel, Aufnahmegröße** : benannte Positionen: acht rund um das Motiv von `Front` bis `Front left`, vier Höhenstufen von Untersicht bis Draufsicht und drei Aufnahmegrößen von Totale bis Nahaufnahme. Ziehen im 3D-Viewport setzt dieselben Werte.
  * **Vorschau** : fügt ein Bild-in-Bild-Fenster hinzu, das zeigt, was der Kameraausschnitt enthält.

Verbinden Sie ein Bild mit dem optionalen Bild-Eingang des Nodes, um es auf der Vorderseite des Motivs anzuzeigen; so sind links und rechts beim Umkreisen eindeutig erkennbar. Der Turbo-Modus (`enable_turbo_mode`, eine Steuerung am Subgraph-Node) ist standardmäßig aktiviert: 4 Schritte, CFG 1 und das 4-Schritte-Lightning-LoRA. Schalten Sie ihn aus, um den Durchlauf mit 40 Schritten und CFG 4 ohne das Lightning-LoRA zu verwenden. **Modell-Downloads für diesen Workflow**

## Diffusionsmodell: qwen_image_edit_2511_int8_convrot

Nach `ComfyUI/models/diffusion_models/` legen

## Text-Encoder: qwen_2.5_vl_7b_fp8_scaled

Nach `ComfyUI/models/text_encoders/` legen

## VAE: qwen_image_vae

Nach `ComfyUI/models/vae/` legen

## LoRA: Multiple-Angles

qwen-image-edit-2511-multiple-angles-lora.safetensors gehört nach `ComfyUI/models/loras/`

## LoRA: Lightning 4-Schritte

Nach `ComfyUI/models/loras/` legen

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── qwen_image_edit_2511_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 loras/
    │       ├── qwen-image-edit-2511-multiple-angles-lora.safetensors
    │       └── Qwen-Image-Edit-2511-Lightning-4steps-V1.0-bf16.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/qwen/qwen-image-edit-2511.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/qwen/qwen-image-edit-2511)

[Qwen-Image-Edit](https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-edit)[Qwen-Image-Layered](https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-layered)
