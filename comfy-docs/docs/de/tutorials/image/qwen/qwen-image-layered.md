---
url: https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-layered/
title: Qwen-Image-Layered in ComfyUI: Bild in Ebenen zerlegen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:42.238823+00:00
---

# Qwen-Image-Layered in ComfyUI: Bild in Ebenen zerlegen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-layered/

## Auf dieser Seite

Nach oben

  * Qwen-Image-Layered-Workflow
    * Qwen-Image-Layered-Zerlegung
  * Modell-Links
  * FP8-Version
  * Ebenen und Ausgabe
    * Wie die Ebenen zu separaten Bildern werden
  * Einstellungen für den Workflow
    * Sampler-Einstellungen
    * Eingabegröße
    * Prompt (optional)



Qwen

# Qwen-Image-Layered in ComfyUI: Bild in Ebenen zerlegen

Seite kopierenSeite kopieren

Zerlegen Sie ein Bild mit Qwen-Image-Layered in mehrere RGBA-Ebenen und ändern Sie dann jede Ebene einzeln in Farbe, Größe oder Position.

Seite kopierenSeite kopieren

**Qwen-Image-Layered** ist ein Modell, das vom Qwen-Team von Alibaba entwickelt wurde und ein Bild in mehrere RGBA-Ebenen zerlegen kann. Diese Ebenendarstellung ermöglicht eine inhärente Editierbarkeit: Jede Ebene lässt sich unabhängig bearbeiten, ohne andere Inhalte zu beeinflussen. **Wichtigste Funktionen** :

  * **Inhärente Editierbarkeit** : Jede Ebene lässt sich unabhängig bearbeiten, ohne andere Inhalte zu beeinflussen
  * **Hochpräzise elementare Operationen** : Unterstützt Größenänderung, Neupositionierung und Umfärbung bei physischer Isolation semantischer Komponenten
  * **Zerlegung in variable Ebenenanzahl** : Nicht auf eine feste Anzahl von Ebenen beschränkt. Zerlegen Sie ein Bild nach Bedarf in 3, 4, 8 oder mehr Ebenen
  * **Rekursive Zerlegung** : Jede Ebene kann weiter zerlegt werden, was eine unendliche Zerlegungstiefe ermöglicht

**Weiterführende Links** :

  * [Hugging Face](https://huggingface.co/Qwen/Qwen-Image-Layered)
  * [Forschungsarbeit](https://arxiv.org/abs/2512.15603)
  * [Blog](https://qwen.ai/blog?id=qwen-image-layered)



## Qwen-Image-Layered-Workflow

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

### Qwen-Image-Layered-Zerlegung

Zerlegen Sie ein Bild in bearbeitbare RGBA-Ebenen für Workflows zum Umfärben, Ersetzen, Ändern der Größe und Neupositionieren. ![Vorschau des Qwen-Image-Layered-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_qwen_image_layered-1.webp)

## Workflow herunterladen

Laden Sie die JSON-Workflow-Datei herunter

## Auf Comfy Cloud ausführen

ComfyUI online ohne Einrichtung ausführen

**Eingabematerialien** Laden Sie diese Datei in den `LoadImage`-Node **74** hoch:

## coastal_smiling_woman.png

`LoadImage`-Node 74 · `coastal_smiling_woman.png`

![coastal_smiling_woman.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/coastal_smiling_woman.png)

## Modell-Links

**text_encoders**

  * [qwen_2.5_vl_7b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/HunyuanVideo_1.5_repackaged/blob/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors)

**diffusion_models**

  * [qwen_image_layered_bf16.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-Layered_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_layered_bf16.safetensors)

**vae**

  * [qwen_image_layered_vae.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-Layered_ComfyUI/blob/main/split_files/vae/qwen_image_layered_vae.safetensors)

**Modellspeicherort**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── qwen_2.5_vl_7b_fp8_scaled.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── qwen_image_layered_bf16.safetensors
    │   └── 📂 vae/
    │          └── qwen_image_layered_vae.safetensors
    

## FP8-Version

Standardmäßig verwenden wir bf16, was viel VRAM erfordert. Für eine geringere VRAM-Nutzung können Sie die fp8-Version verwenden:

  * [qwen_image_layered_fp8mixed.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-Layered_ComfyUI/blob/main/split_files/diffusion_models/qwen_image_layered_fp8mixed.safetensors)

Aktualisieren Sie anschließend den Node **Load Diffusion Model** im [Subgraph](https://docs.comfy.org/de/interface/features/subgraph), um sie zu verwenden.

## Ebenen und Ausgabe

Die Anzahl der Ebenen wird über das Widget `layers` am Node **Empty Qwen Image Layered Latent** innerhalb des [Subgraph](https://docs.comfy.org/de/interface/features/subgraph) festgelegt. Dieses Modell erzeugt sowohl das vollständige Bild als auch die Ebenen neu, daher dekodiert eine Generierung immer zu `layers + 1` Bildern:

`layers`| Dekodierte Bilder| Inhalt  
---|---|---  
`0`| 1| Nur das vollständige Bild  
`2` (Vorlagenstandard)| 3| Das vollständige Bild, dann 2 Ebenen  
`5`| 6| Das vollständige Bild, dann 5 Ebenen  
  
**Das erste Bild ist das vollständige Bild, keine Ebene.** Der Image-to-Layers-Workflow verwirft es automatisch mit einem `LatentCut`-Node (`dim` `t`, `index` `1`) vor der Batch-Aufteilung, sodass die Vorlage `layers` Bilder ausgibt. Wenn Sie einen benutzerdefinierten Graphen ohne diesen Node erstellen, verwerfen Sie das erste Bild, wenn Sie nur die Ebenen möchten. `layers` akzeptiert `0`, wodurch Sie dieses Bild einzeln erhalten. **Das Compositing aller Ebenen wieder zusammen stellt das vollständige Bild wieder her.** Verwenden Sie es als Prüfung: Wenn das Stapeln der Ebenen das erste Bild nicht reproduziert, hat die Zerlegung nicht das getan, was Sie wollten.

### Wie die Ebenen zu separaten Bildern werden

Der Node **Empty Qwen Image Layered Latent** reserviert ein 5D-Latent mit der Form `[batch_size, 16, layers + 1, height // 8, width // 8]`. Die Ebenen liegen auf der dritten Achse, derselben temporalen Achse, die Videomodelle für Frames verwenden. Der Node **LatentCutToBatch** , bei dem `dim` auf `t` gesetzt ist, verschiebt diese Achse in die Batch-Dimension, sodass nach **VAE Decode** jede Ebene ein separates Bild im Batch ist. Die Vorlage fügt vor `LatentCutToBatch` einen `LatentCut`-Node (`dim` `t`, `index` `1`) ein, um den Eintrag des vollständigen Bildes zu entfernen, sodass der dekodierte Batch nur die Ebenen enthält. Die Position einer Ebene im Stapel ist daher ihr Index im Batch, gezählt vom vollständigen Bild bei Index 0. Es gibt kein z-index-Feld und keine Metadaten pro Ebene, die diese Reihenfolge tragen, sodass sich beim Neuordnen oder Filtern des Batch auch die Reihenfolge der Ebenen ändert. Das Qwen-Image-Layered-VAE dekodiert zu 4 Kanälen, sodass die dekodierten Ebenen über einen Alpha-Kanal verfügen.

## Einstellungen für den Workflow

### Sampler-Einstellungen

Dieses Modell ist langsam. Die ursprünglichen Sampling-Einstellungen sind steps: 50 und CFG: 4.0, wodurch sich die Generierungszeit mindestens verdoppelt.

### Eingabegröße

Für die Eingabegröße sind 640px empfohlen. Verwenden Sie 1024px für eine hochauflösende Ausgabe.

### Prompt (optional)

Der Text-Prompt soll den Gesamtinhalt des Eingabebilds beschreiben, einschließlich Elementen, die teilweise verdeckt sein können (Sie können zum Beispiel Text angeben, der hinter einem Objekt im Vordergrund verborgen ist). Er ist nicht dafür gedacht, den semantischen Inhalt einzelner Ebenen explizit zu steuern.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/qwen/qwen-image-layered.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/qwen/qwen-image-layered)

[Qwen-Image-Edit-2511](https://docs.comfy.org/de/tutorials/image/qwen/qwen-image-edit-2511)[SenseNova U1.6](https://docs.comfy.org/de/tutorials/image/sensenova/sensenova-u1-6)
