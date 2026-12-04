---
url: https://docs.comfy.org/de/tutorials/image/z-image/z-image/
title: Z-Image in ComfyUI: 6B-Text-zu-Bild-Grundlagenmodell - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:42.511280+00:00
---

# Z-Image in ComfyUI: 6B-Text-zu-Bild-Grundlagenmodell - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/z-image/z-image/

## Auf dieser Seite

Nach oben

  * Z-Image-Workflow für Text zu Bild
    * Z-Image: Text zu Bild
    * Einstellungen vergleichen
  * Z-Image-Modelldownloads



Z-Image

# Z-Image in ComfyUI: 6B-Text-zu-Bild-Grundlagenmodell

Seite kopierenSeite kopieren

Erzeugen Sie fotorealistische Bilder in ComfyUI mit Z-Image (造相) von Tongyi Lab: 6B-Parameter, präzise Textwiedergabe auf Chinesisch und Englisch.

Seite kopierenSeite kopieren

**Z-Image (造相)** ist ein leistungsstarkes und hocheffizientes Bildgenerierungsmodell mit **6B** Parametern, entwickelt von Tongyi Lab von Alibaba. Es verwendet eine **Scalable Single-Stream DiT** -Architektur (S3-DiT), bei der Text, visuelle semantische Tokens und Bild-VAE-Tokens auf Sequenzebene verkettet werden und als einheitlicher Eingabestream dienen, was die Parametereffizienz maximiert. Z-Image (Base) ist das nicht destillierte Basismodell, das für community-getriebenes Fine-Tuning und benutzerdefinierte Entwicklung konzipiert ist. **Modell-Highlights** :

  * **Fotorealistische Qualität** : Liefert eine starke fotorealistische Bildgenerierung und behält dabei eine hervorragende ästhetische Qualität bei
  * **Präzise zweisprachige Textwiedergabe** : Zeichnet sich durch die präzise Wiedergabe komplexer chinesischer und englischer Texte aus
  * **Prompt-Verbesserung & Reasoning**: Der Prompt Enhancer verleiht dem Modell Reasoning-Fähigkeiten
  * **Bereit für Fine-Tuning** : Ideales Basismodell für benutzerdefiniertes Training und Anpassung

**Weiterführende Links** :

  * [GitHub](https://github.com/Tongyi-MAI/Z-Image)
  * [Hugging Face](https://huggingface.co/Tongyi-MAI/Z-Image)
  * [ModelScope](https://modelscope.cn/models/Tongyi-MAI/Z-Image)



## Z-Image-Workflow für Text zu Bild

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

### Z-Image: Text zu Bild

Die Grundlage für kreative Freiheit. Vielfältige Ästhetik mit außergewöhnlicher fotorealistischer Qualität; ideal für Fine-Tuning; reagiert auf Negativ-Prompts; hohe Vielfalt bei der Generierung. ![Vorschau des Z-Image-Workflows für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_z_image-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow direkt auf Comfy Cloud ausführen

## Workflow herunterladen

Die JSON-Datei des Z-Image-Workflows für Text zu Bild herunterladen

**Beispielausgabe** ![Beispielausgabe von Z-Image](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_z_image.png)

### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und denselben Seed bei unterschiedlichen CFG-Werten und Schrittanzahlen, wobei Sampler und Scheduler auf res_multistep und simple festgelegt sind. Das umrandete Bild verwendet die Standardeinstellungen der Vorlage. Lesen Sie eine Zeile von links nach rechts, um zu sehen, was sich durch CFG ändert, und eine Spalte von oben nach unten, um zu sehen, was sich durch mehr Schritte ändert. ![Z-Image mit CFG 1 bis 10 und vier Schrittanzahlen, mit res_multistep und simple. Die Standardeinstellung der Vorlage ist umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/z-image.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=14e6c56ebf8b92f125a5b6a890bf3fc3) Das vollständige Raster auf dem Comfy Hub enthält jede Kombination aus CFG, Schritten, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um dessen Workflow mit diesen Einstellungen zu laden.

## Das vollständige Raster der Einstellungen öffnen

4.400 Bilder dieses Workflows auf dem Comfy Hub, ein Prompt und ein Seed.

## Z-Image-Modelldownloads

## qwen_3_4b.safetensors

Text-Encoder für Z-Image.

## z_image_bf16.safetensors

Diffusionsmodell für Z-Image.

## ae.safetensors

VAE für Z-Image.

**Modellspeicherort**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── qwen_3_4b.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── z_image_bf16.safetensors
    │   └── 📂 vae/
    │          └── ae.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/z-image/z-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/z-image/z-image)

[SenseNova U1.6](https://docs.comfy.org/de/tutorials/image/sensenova/sensenova-u1-6)[Z-Image-Turbo](https://docs.comfy.org/de/tutorials/image/z-image/z-image-turbo)
