---
url: https://docs.comfy.org/de/tutorials/image/ovis/ovis-image/
title: Ovis-Image in ComfyUI: 7B-Modell zur Textdarstellung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:41.806465+00:00
---

# Ovis-Image in ComfyUI: 7B-Modell zur Textdarstellung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/ovis/ovis-image/

## Auf dieser Seite

Nach oben

  * Ovis-Image Text-zu-Bild-Workflow
    * Ovis-Image Text zu Bild
  * Modell-Links



Ovis

# Ovis-Image in ComfyUI: 7B-Modell zur Textdarstellung

Seite kopierenSeite kopieren

Ovis-Image in ComfyUI: scharfer chinesischer und englischer Text auf Postern, Bannern, Logos und UI-Mockups per Prompt.

Seite kopierenSeite kopieren

**Ovis-Image** ist ein 7B-Text-zu-Bild-Modell, das auf [Ovis-U1](https://github.com/AIDC-AI/Ovis-U1) aufbaut und speziell für hochwertige Textdarstellung optimiert wurde. Es liefert eine Textdarstellungsqualität, die mit deutlich größeren Systemen der 20B-Klasse vergleichbar ist, und bleibt dabei kompakt genug, um auf weit verbreiteter Hardware zu laufen. **Modell-Highlights** :

  * **Starke Textdarstellung in der 7B-Klasse** : Liefert eine Textdarstellungsqualität, die mit deutlich größeren Systemen der 20B-Klasse wie Qwen-Image vergleichbar ist und in textzentrierten Szenarien mit führenden Closed-Source-Modellen wie GPT4o mithalten kann
  * **Hohe Wiedergabetreue bei textlastigen Prompts** : Überzeugt bei Prompts, die eine enge Ausrichtung zwischen sprachlichem Inhalt und gerenderter Typografie verlangen (z. B. Poster, Banner, Logos, UI-Mockups, Infografiken)
  * **Präzise zweisprachige Textdarstellung** : Erzeugt lesbaren, korrekt geschriebenen und semantisch stimmigen Text auf Chinesisch und Englisch über verschiedene Schriften, Größen und Seitenverhältnisse hinweg
  * **Effizienz und Einsatzbereitschaft** : Passt mit moderatem Speicher auf eine einzelne High-End-GPU und unterstützt interaktive Nutzung mit geringer Latenz

**Weiterführende Links** :

  * [GitHub](https://github.com/AIDC-AI/Ovis-Image)
  * [Hugging Face](https://huggingface.co/AIDC-AI/Ovis-Image-7B)



## Ovis-Image Text-zu-Bild-Workflow

### Ovis-Image Text zu Bild

Ovis-Image ist ein 7B-Text-zu-Bild-Modell, das speziell für hochwertige Textdarstellung in generierten Bildern optimiert ist. Es ist darauf ausgelegt, unter strengen Rechenbeschränkungen effizient zu arbeiten. ![Vorschau des Ovis-Image Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ovis_text_to_image-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Ovis-Image Text to Image” suchen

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

## Modell-Links

**text_encoders**

  * [ovis_2.5.safetensors](https://huggingface.co/Comfy-Org/Ovis-Image/blob/main/split_files/text_encoders/ovis_2.5.safetensors)

**diffusion_models**

  * [ovis_image_bf16.safetensors](https://huggingface.co/Comfy-Org/Ovis-Image/blob/main/split_files/diffusion_models/ovis_image_bf16.safetensors)

**vae**

  * [ae.safetensors](https://huggingface.co/Comfy-Org/z_image_turbo/blob/main/split_files/vae/ae.safetensors)

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── ovis_2.5.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── ovis_image_bf16.safetensors
    │   └── 📂 vae/
    │          └── ae.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/ovis/ovis-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/ovis/ovis-image)

[HiDream-O1-Image](https://docs.comfy.org/de/tutorials/image/hidream/hidream-o1)[NewBie-image-Exp0.1](https://docs.comfy.org/de/tutorials/image/newbie-image/newbie-image-exp-0-1)
