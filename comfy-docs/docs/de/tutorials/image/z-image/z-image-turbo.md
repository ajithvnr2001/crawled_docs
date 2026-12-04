---
url: https://docs.comfy.org/de/tutorials/image/z-image/z-image-turbo/
title: Z-Image-Turbo in ComfyUI: Text zu Bild in 8 Schritten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:42.570086+00:00
---

# Z-Image-Turbo in ComfyUI: Text zu Bild in 8 Schritten - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/z-image/z-image-turbo/

## Auf dieser Seite

Nach oben

  * Z-Image-Turbo Text-zu-Bild-Workflow
    * Z-Image-Turbo: Text zu Bild
    * Z-Image-Turbo-Modelldownloads
    * Einstellungen vergleichen
  * Z-Image-Turbo Fun Union ControlNet Workflow
    * Z-Image-Turbo Fun Union ControlNet
    * Zusätzliches Modell für ControlNet



Z-Image

# Z-Image-Turbo in ComfyUI: Text zu Bild in 8 Schritten

Seite kopierenSeite kopieren

Ein destilliertes 6B-Text-zu-Bild-Modell mit 8-Schritt-Rendering auf 16 GB VRAM und präziser chinesischer und englischer Textwiedergabe in ComfyUI.

Seite kopierenSeite kopieren

**Z-Image (造相)** ist ein leistungsstarkes und hocheffizientes Modell zur Bilderzeugung mit **6B** Parametern, entwickelt vom Tongyi Lab von Alibaba. Es nutzt eine **Scalable Single-Stream DiT** -Architektur (S3-DiT), bei der Text, visuelle semantische Tokens und Bild-VAE-Tokens auf Sequenzebene verkettet werden und als ein einheitlicher Eingabestream dienen, wodurch die Parametereffizienz maximiert wird. **Modellvarianten** :

  * 🚀 **Z-Image-Turbo** : Eine destillierte Version, die mit nur **8 NFEs** (Number of Function Evaluations) führende Konkurrenten erreicht oder übertrifft. Sie bietet eine **Inferenzlatenz im Subsekundenbereich** auf H800-GPUs der Enterprise-Klasse und passt auf **Consumer-Geräte mit 16GB VRAM**.
  * 🧱 **Z-Image-Base** : Das nicht destillierte Basismodell für community-getriebenes Fine-Tuning und benutzerdefinierte Entwicklung.
  * ✍️ **Z-Image-Edit** : Eine für Bildbearbeitungsaufgaben feinabgestimmte Variante mit beeindruckender Fähigkeit, Anweisungen zu befolgen.

**Modell-Highlights** :

  * **Fotorealistische Qualität** : Liefert eine starke fotorealistische Bilderzeugung und bewahrt dabei eine hervorragende ästhetische Qualität
  * **Genaue zweisprachige Textdarstellung** : Zeichnet sich durch die präzise Darstellung komplexer chinesischer und englischer Texte aus
  * **Prompt-Erweiterung und Reasoning** : Der Prompt Enhancer verleiht dem Modell Reasoning-Fähigkeiten
  * **Inferenz im Subsekundenbereich** : Erreicht auf unterstützter Hardware eine schnelle Generierungsgeschwindigkeit

**Relevante Links** :

  * [GitHub](https://github.com/Tongyi-MAI/Z-Image)
  * [Hugging Face](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo)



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

## Z-Image-Turbo Text-zu-Bild-Workflow

### Z-Image-Turbo: Text zu Bild

Ein effizientes Grundmodell zur Bilderzeugung mit Single-Stream-Diffusion-Transformer, das Englisch und Chinesisch unterstützt. ![Vorschau des Z-Image-Turbo Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_z_image_turbo-1.webp)

## Run on Comfy Cloud

Diesen Workflow direkt auf Comfy Cloud ausführen

## Download Workflow

Workflow-JSON-Datei für Z-Image-Turbo Text zu Bild herunterladen

**Beispielausgabe** ![Z-Image-Turbo Beispielausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_z_image_turbo.png)

### Z-Image-Turbo-Modelldownloads

## qwen_3_4b.safetensors

Text-Encoder für Z-Image-Turbo.

## z_image_turbo_bf16.safetensors

Diffusionsmodell für Z-Image-Turbo.

## ae.safetensors

VAE für Z-Image-Turbo.

**Speicherort der Z-Image-Turbo-Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── qwen_3_4b.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── z_image_turbo_bf16.safetensors
    │   └── 📂 vae/
    │          └── ae.safetensors
    

### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und denselben Seed bei unterschiedlichen CFG-Werten und Schrittanzahlen, wobei Sampler und Scheduler auf res_multistep und simple festgelegt sind. Das umrandete Bild verwendet die Standardeinstellungen der Vorlage. Lesen Sie eine Zeile entlang, um zu sehen, was sich durch den CFG ändert, und eine Spalte hinunter, um zu sehen, was mehr Schritte bewirken. ![Z-Image-Turbo mit CFG 1 bis 10 und vier Schrittanzahlen, mit res_multistep und simple. Die Standardeinstellung der Vorlage ist umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/z-image-turbo.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=ecb759c36fcd038d6227af70a3bdbf67) Das vollständige Raster auf dem Comfy Hub enthält jede Kombination aus CFG, Schritten, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um dessen Workflow mit diesen Einstellungen zu laden.

## Open the full settings grid

4.400 Bilder dieses Workflows auf dem Comfy Hub, ein Prompt und ein Seed.

## Z-Image-Turbo Fun Union ControlNet Workflow

### Z-Image-Turbo Fun Union ControlNet

Multi-Control-ControlNet für Z-Image-Turbo mit Unterstützung für Canny, HED, Depth, Pose und MLSD. ![Z-Image-Turbo Fun Union ControlNet Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_z_image_turbo_fun_union_controlnet-1.webp)

## Run on Comfy Cloud

Diesen Workflow direkt auf Comfy Cloud ausführen

## Download Workflow

Workflow-JSON-Datei für Z-Image-Turbo Fun Union ControlNet herunterladen

**Eingabematerial** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## image_z_image_turbo_fun_union_controlnet_input_image.png

`LoadImage` node 58 · `image_z_image_turbo_fun_union_controlnet_input_image.png`

![image_z_image_turbo_fun_union_controlnet_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_z_image_turbo_fun_union_controlnet_input_image.png)

### Zusätzliches Modell für ControlNet

## Z-Image-Turbo-Fun-Controlnet-Union.safetensors

ControlNet-Modell-Patch für Z-Image-Turbo.

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── qwen_3_4b.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── z_image_turbo_bf16.safetensors
    │   ├── 📂 vae/
    │   │      └── ae.safetensors
    │   └── 📂 model_patches/
    │          └── Z-Image-Turbo-Fun-Controlnet-Union.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/z-image/z-image-turbo.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/z-image/z-image-turbo)

[Z-Image](https://docs.comfy.org/de/tutorials/image/z-image/z-image)[Boogu-Image-0.1](https://docs.comfy.org/de/tutorials/image/boogu/boogu-image-0.1)
