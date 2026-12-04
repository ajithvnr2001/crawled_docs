---
url: https://docs.comfy.org/de/tutorials/video/wan/wan-ati/
title: Nativer Wan ATI-Workflow - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:56.623137+00:00
---

# Nativer Wan ATI-Workflow - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan-ati/

## Auf dieser Seite

Nach oben

  * Hauptfunktionen
  * Beispiel-Workflow: WAN ATI Trajektoriensteuerung
    * 1\. Workflow herunterladen
    * 2\. Modelle manuell installieren
    * 3\. Den Workflow Schritt für Schritt ausführen



Wan2.1

# Nativer Wan ATI-Workflow

Seite kopierenSeite kopieren

Wan ATI-Trajektoriensteuerung in ComfyUI: Zeichnen Sie Trajektorien für Objekt-, Bereichs- und Kamerabewegung in generierten Videos auf Wan2.1-Basis.

Seite kopierenSeite kopieren

**ATI (Any Trajectory Instruction)** ist ein Framework zur kontrollierbaren Videogenerierung, das vom ByteDance-Team vorgestellt wurde. ATI basiert auf Wan2.1 und ermöglicht die einheitliche Steuerung von Objekten, lokalen Bereichen und Kamerabewegungen in Videos durch beliebige Trajektorienanweisungen.

## Projekt-Repository

ATI-Quellcode und Dokumentation auf GitHub

## Online-Werkzeug zum Bearbeiten von Trajektorien

Visuelles Werkzeug zum Zeichnen und Bearbeiten von Bewegungstrajektorien auf Bildern

## Hauptfunktionen

  * **Einheitliche Bewegungssteuerung** : Unterstützt die Trajektoriensteuerung für mehrere Bewegungsarten, darunter Objekte, lokale Bereiche und Kamerabewegungen.
  * **Interaktiver Trajektorieneditor** : Visuelles Werkzeug, mit dem Sie Bewegungsbahnen auf Bildern frei zeichnen und bearbeiten können.
  * **Wan2.1-kompatibel** : Basierend auf der offiziellen Wan2.1-Implementierung, kompatibel mit Umgebungen und Modellstrukturen.
  * **Umfangreiche Visualisierungswerkzeuge** : Unterstützt die Visualisierung von Eingabetrajektorien, Ausgabevideos und Trajektorienüberlagerungen.



## Beispiel-Workflow: WAN ATI Trajektoriensteuerung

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

### 1\. Workflow herunterladen

Aktualisieren Sie ComfyUI auf die neueste Version, laden Sie dann die Workflow-Datei herunter und ziehen Sie sie in ComfyUI, oder suchen Sie „Wan2.1 ATI“ in der Vorlagenbibliothek unter `Workflow` → `Browse Templates` → `Video`. ![Vorschau des Wan2.1 ATI Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan_ati-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan2.1 ATI“ suchen

Wir verwenden das folgende Bild als Eingabe:

## Eingabebild: video_wan_ati_input_image.jpg

Laden Sie das Standard-Eingabebild herunter oder verwenden Sie Ihr eigenes Bild als Startbild.

### 2\. Modelle manuell installieren

Alle in dieser Anleitung verwendeten Modelle finden Sie [hier](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/tree/main/split_files). **Diffusionsmodell** : Wählen Sie eine Version:

## Diffusionsmodell: Wan2_1-I2V-ATI-14B_fp8_e4m3fn.safetensors

Wan2.1 I2V ATI 14B Diffusionsmodell (fp8-Präzision). Ablegen in `ComfyUI/models/diffusion_models/`

**Text-Encoder** : Wählen Sie eine Version:

## Text-Encoder: umt5_xxl_fp16.safetensors

Text-Encoder mit voller Präzision (höhere Qualität, größere Datei). Ablegen in `ComfyUI/models/text_encoders/`

## Text-Encoder: umt5_xxl_fp8_e4m3fn_scaled.safetensors

FP8-Text-Encoder (geringerer VRAM-Verbrauch). Ablegen in `ComfyUI/models/text_encoders/`

**VAE**

## VAE: wan_2.1_vae.safetensors

Wan2.1 VAE-Modell. Ablegen in `ComfyUI/models/vae/`

**CLIP Vision**

## CLIP Vision: clip_vision_h.safetensors

CLIP Vision-Modell zur Verarbeitung von Referenzbildern. Ablegen in `ComfyUI/models/clip_vision/`

**Speicherort der Dateien**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── Wan2_1-I2V-ATI-14B_fp8_e4m3fn.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors  # oder Ihre gewählte Version
    │   ├── 📂 clip_vision/
    │   │   └── clip_vision_h.safetensors
    │   └── 📂 vae/
    │       └── wan_2.1_vae.safetensors
    

### 3\. Den Workflow Schritt für Schritt ausführen

![Diagramm der Workflow-Schritte](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan_ati_guide.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=300a2b5bd7002d944e1224e22ed4cd92) Bitte folgen Sie den nummerierten Schritten im Bild, damit der zugehörige Workflow reibungslos ausgeführt wird.

  1. Stellen Sie sicher, dass im Node `Load Diffusion Model` das Modell `Wan2_1-I2V-ATI-14B_fp8_e4m3fn.safetensors` geladen ist
  2. Stellen Sie sicher, dass im Node `Load CLIP` das Modell `umt5_xxl_fp8_e4m3fn_scaled.safetensors` geladen ist
  3. Stellen Sie sicher, dass im Node `Load VAE` das Modell `wan_2.1_vae.safetensors` geladen ist
  4. Stellen Sie sicher, dass im Node `Load CLIP Vision` das Modell `clip_vision_h.safetensors` geladen ist
  5. Laden Sie das bereitgestellte Eingabebild im Node `Load Image` hoch
  6. Trajektorienbearbeitung: Derzeit gibt es in ComfyUI noch keinen passenden Trajektorien-Editor. Über den folgenden Link können Sie die Trajektorienbearbeitung durchführen. 
     * [Online-Werkzeug zur Trajektorienbearbeitung](https://comfyui-wiki.github.io/Trajectory-Annotation-Tool/)
  7. Wenn Sie die Prompts (Positiv und Negativ) ändern möchten, nehmen Sie die Änderungen im Node `CLIP Text Encoder` mit der Nummer `5` vor
  8. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung auszuführen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan-ati.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan-ati)

[Wan-Alpha](https://docs.comfy.org/de/tutorials/video/wan/wan-alpha)[Wan2.1 Fun Control](https://docs.comfy.org/de/tutorials/video/wan/fun-control)
