---
url: https://docs.comfy.org/de/tutorials/image/boogu/boogu-image-0.1
title: Boogu-Image-0.1 in ComfyUI: 10B-Bildgenerierung und -Bearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:40.529641+00:00
---

# Boogu-Image-0.1 in ComfyUI: 10B-Bildgenerierung und -Bearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/boogu/boogu-image-0.1

## Auf dieser Seite

Nach oben

  * Boogu-Image-0.1-Turbo Text-zu-Bild-Workflow
    * Boogu Turbo: Text zu Bild
    * Boogu-Image-0.1-Turbo: Modelldownload
  * Boogu-Image-0.1-Edit: Workflow zur Bildbearbeitung
    * Boogu image 0.1 Edit
    * Boogu-Image-0.1-Edit: Modelldownload



Boogu

# Boogu-Image-0.1 in ComfyUI: 10B-Bildgenerierung und -Bearbeitung

Seite kopierenSeite kopieren

Bilder mit der Apache-2.0-Familie Boogu-Image-0.1 in ComfyUI generieren und bearbeiten: 4-Schritt-Turbo für Text zu Bild, Basismodell fürs Fine-Tuning, Edit.

Seite kopierenSeite kopieren

**Boogu-Image-0.1** ist eine quelloffene Modellfamilie unter Apache-2.0-Lizenz für einheitliche Bilderzeugung und Bildbearbeitung. Sie nutzt ein System, das Verstehen und Generieren vereint, und erzielt wettbewerbsfähige Ergebnisse bei Fotografie, Textrendering, Stilisierung und Bildbearbeitungsaufgaben. **Modellvarianten** :

  * **Boogu-Image-0.1-Turbo** – Eine destillierte Text zu Bild-Variante mit vier Schritten, ausgerichtet auf hochwertige Generierung und Fotorealismus, ausgestattet mit einem LoRA-Modul mit Rang 128. Benötigt nur 3-4 Sampling-Schritte. Empfohlen als Standard für die meisten Text zu Bild-Anwendungsfälle.
  * **Boogu-Image-0.1-Base** – Das Grundmodell mit großer Vielfalt und Kontrollierbarkeit, ideal für Fine-Tuning und extrem dichtes Textrendering bei 2K-Auflösung.
  * **Boogu-Image-0.1-Edit** – Eine für Bildbearbeitungs- und Transformationsaufgaben feinabgestimmte Variante mit anweisungsgesteuerter Kontrolle.

**Modell-Highlights** :

  * **10B Parameter** mit effizienter Inferenz auf Consumer-GPUs
  * **Apache-2.0-Lizenz** für offene Nutzung und Weiterentwicklung
  * **Zweisprachiges Textrendering** (Chinesisch und Englisch) mit zuverlässiger Typografie
  * **Vielseitige Fähigkeiten** : realistische Fotografie, Stilisierung, Posterdesign und präzises Textrendering

**Weiterführende Links** :

  * [Projektseite](https://boogu.org/)
  * [GitHub](https://github.com/boogu-project/Boogu-Image)
  * [Hugging Face (ComfyUI)](https://huggingface.co/Comfy-Org/Boogu-Image)
  * [Hugging Face (Turbo)](https://huggingface.co/Boogu/Boogu-Image-0.1-Turbo-fp8)
  * [Hugging Face (Edit)](https://huggingface.co/Boogu/Boogu-Image-0.1-Edit-fp8)



## Boogu-Image-0.1-Turbo Text-zu-Bild-Workflow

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

### Boogu Turbo: Text zu Bild

Erzeugen Sie aus Text-Prompts hochwertige Bilder mit dem Modell Boogu Turbo, einer destillierten Text-zu-Bild-Pipeline mit 10 Mrd. Parametern, die in nur 4 Schritten fotorealistische Ergebnisse liefert. ![Boogu Turbo Text-to-Image Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_boogu_image_0_1_turbo_t2i-1.webp)

## Run on Comfy Cloud

In Comfy Cloud öffnen

## Download Workflow

JSON herunterladen oder in der Template Library nach “Boogu Turbo” suchen

Der Workflow Boogu-Image-0.1-Turbo verwendet einen Subgraph, der Diffusions-, Text-Encoding- und VAE-Dekodierungs-Pipeline kapselt. Sie geben einen Text-Prompt und die Auflösung vor, den Rest übernimmt der Subgraph.

### Boogu-Image-0.1-Turbo: Modelldownload

## boogu_image_turbo_fp8_scaled.safetensors

Diffusionsmodell für Boogu-Image-0.1-Turbo.

## qwen3vl_8b_fp8_scaled.safetensors

Text-Encoder für Boogu-Image-0.1-Turbo.

## ae.safetensors

VAE für Boogu-Image-0.1-Turbo.

## boogu_image_turbo_lora_rank_128_bf16.safetensors

LoRA-Modul (Rang 128) für Boogu-Image-0.1-Turbo.

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── boogu_image_turbo_fp8_scaled.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_8b_fp8_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── ae.safetensors
    │   └── 📂 loras/
    │       └── boogu_image_turbo_lora_rank_128_bf16.safetensors
    

## Boogu-Image-0.1-Edit: Workflow zur Bildbearbeitung

### Boogu image 0.1 Edit

Bearbeiten Sie Bilder mit dem anweisungsgesteuerten Modell von Boogu: ein Eingabebild hinein, eine bearbeitete Ausgabe mit Vergleichsansicht nebeneinander heraus. ![Boogu Image 0.1 Edit Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_boogu_image_0_1_edit-1.webp)

## Run on Comfy Cloud

In Comfy Cloud öffnen

## Download Workflow

JSON herunterladen oder in der Template Library nach “Boogu image 0.1 Edit” suchen

**Eingabematerial** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## tech_cowboy.png

`LoadImage` node 32 · `tech_cowboy.png`

![tech_cowboy.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/tech_cowboy.png)

### Boogu-Image-0.1-Edit: Modelldownload

## boogu_image_edit_fp8_scaled.safetensors

Diffusionsmodell für Boogu-Image-0.1-Edit.

## qwen3vl_8b_fp8_scaled.safetensors

Text-Encoder für Boogu-Image-0.1-Edit.

## ae.safetensors

VAE für Boogu-Image-0.1-Edit.

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── boogu_image_edit_fp8_scaled.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_8b_fp8_scaled.safetensors
    │   └── 📂 vae/
    │       └── ae.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/boogu/boogu-image-0.1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/boogu/boogu-image-0.1)

[Z-Image-Turbo](https://docs.comfy.org/de/tutorials/image/z-image/z-image-turbo)[HiDream-I1](https://docs.comfy.org/de/tutorials/image/hidream/hidream-i1)
