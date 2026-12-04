---
url: https://docs.comfy.org/de/tutorials/flux/flux-1-kontext-dev/
title: FLUX.1 Kontext Dev in ComfyUI: Lokale Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:40.131048+00:00
---

# FLUX.1 Kontext Dev in ComfyUI: Lokale Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/flux/flux-1-kontext-dev/

## Auf dieser Seite

Nach oben

  * Über FLUX.1 Kontext Dev
    * Versionsinformationen
  * Modelldownload
  * FLUX.1 Kontext Dev Workflow
    * FLUX Kontext Dev Bildbearbeitung
    * 1\. Workflow und Eingabebild herunterladen
    * 2\. Den Workflow Schritt für Schritt ausführen
  * FLUX Kontext Prompt-Techniken
    * 1\. Einfache Änderungen
    * 2\. Stiltransfer
    * 3\. Konsistenz der Figuren
    * 4\. Textbearbeitung
  * Lösungen für häufige Probleme
    * Die Figur verändert sich zu stark
    * Die Position in der Komposition verändert sich
    * Ungenaue Stilanwendung
  * Grundprinzipien
  * Vorlagen für bewährte Vorgehensweisen



FLUX

# FLUX.1 Kontext Dev in ComfyUI: Lokale Bildbearbeitung

Seite kopierenSeite kopieren

Lokale Bildbearbeitung mit FLUX.1 Kontext Dev in ComfyUI: 12B-Modell von Black Forest Labs für charaktertreue Edits, Stilreferenzen und iterative Verfeinerung.

Seite kopierenSeite kopieren

## Über FLUX.1 Kontext Dev

FLUX.1 Kontext ist ein bahnbrechendes multimodales Bildbearbeitungsmodell von Black Forest Labs, das gleichzeitige Text- und Bildeingaben unterstützt, den Bildkontext intelligent versteht und präzise Bearbeitungen durchführt. Seine Entwicklungsversion ist ein quelloffenes Diffusion-Transformer-Modell mit 12 Milliarden Parametern, das sich durch ein hervorragendes Kontextverständnis auszeichnet und die Charakterkonsistenz wahrt: Schlüsselelemente wie Charaktermerkmale und Bildkomposition bleiben auch nach mehreren iterativen Bearbeitungen stabil. Es teilt die gleichen Kernfunktionen wie die FLUX.1 Kontext Suite:

  * Charakterkonsistenz: Bewahrt einzigartige Elemente in Bildern über mehrere Szenen und Umgebungen hinweg, etwa Referenzcharaktere oder Objekte im Bild.
  * Bearbeitung: Nimmt gezielte Änderungen an bestimmten Elementen im Bild vor, ohne andere Bereiche zu beeinflussen.
  * Stilreferenz: Erzeugt neue Szenen und bewahrt dabei gemäß den Text-Prompts den einzigartigen Stil des Referenzbildes.
  * Interaktive Geschwindigkeit: Minimale Latenz bei der Bilderzeugung und -bearbeitung.

Während die zuvor veröffentlichte API-Version die höchste Detailtreue und Geschwindigkeit bietet, läuft FLUX.1 Kontext [Dev] vollständig lokal und bietet damit unvergleichliche Flexibilität für Entwickler, Forscher und fortgeschrittene Nutzer, die experimentieren möchten.

### Versionsinformationen

  * **[FLUX.1 Kontext [pro]** : Kommerzielle Version, ausgerichtet auf schnelle iterative Bearbeitung
  * **FLUX.1 Kontext [max]** : Experimentelle Version mit stärkerer Prompt-Treue
  * **FLUX.1 Kontext [dev]** : Open-Source-Version (in diesem Tutorial verwendet), 12B Parameter, hauptsächlich für die Forschung

Derzeit können Sie in ComfyUI alle diese Versionen verwenden: Die [Pro- und Max-Versionen](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-1-kontext) lassen sich über Partner-Nodes aufrufen; für die Open-Source-Version Dev beachten Sie bitte die Anweisungen in dieser Anleitung.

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

## Modelldownload

Um die Workflows in dieser Anleitung auszuführen, laden Sie zunächst die folgenden Modelldateien herunter. Die Download-Links finden Sie auch direkt in den jeweiligen Workflows, die die Download-Informationen für die Modelldateien bereits enthalten. **Diffusionsmodell**

  * [flux1-dev-kontext_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/flux1-kontext-dev_ComfyUI/blob/main/split_files/diffusion_models/flux1-dev-kontext_fp8_scaled.safetensors)



Wenn Sie die Originalgewichte verwenden möchten, finden Sie sie im entsprechenden Repository von Black Forest Labs.

**VAE**

  * [ae.safetensors](https://huggingface.co/Comfy-Org/Lumina_Image_2.0_Repackaged/blob/main/split_files/vae/ae.safetensors)

**Text-Encoder**

  * [clip_l.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/clip_l.safetensors)
  * [t5xxl_fp16.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp16.safetensors) oder [t5xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/blob/main/t5xxl_fp8_e4m3fn_scaled.safetensors)

Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── flux1-dev-kontext_fp8_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── ae.safetensor
    │   └── 📂 text_encoders/
    │       ├── clip_l.safetensors
    │       └── t5xxl_fp16.safetensors or t5xxl_fp8_e4m3fn_scaled.safetensors
    

## FLUX.1 Kontext Dev Workflow

### FLUX Kontext Dev Bildbearbeitung

Intelligente Bildbearbeitung, die Charaktere konsistent hält, gezielte Bereiche bearbeitet, ohne andere zu verändern, und den ursprünglichen Stil bewahrt. ![Vorschau des FLUX Kontext Dev Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/flux_kontext_dev_basic-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Flux Kontext Dev Image Edit” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## flux_kontext_dev_basic_input_image.jpg

`LoadImage` Node 190 · `flux_kontext_dev_basic_input_image.jpg`

![flux_kontext_dev_basic_input_image.jpg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux_kontext_dev_basic_input_image.jpg)

**Beispielausgabe**

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux_kontext_dev_basic_input_image.jpg)![Beispielausgabe von FLUX Kontext Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/flux_kontext_dev_basic.png)

Dieser Workflow verwendet den Node `Load Image(from output)`, um das zu bearbeitende Bild zu laden. So können Sie das bearbeitete Bild bequem für mehrere Bearbeitungsrunden weiterverwenden.

### 1\. Workflow und Eingabebild herunterladen

### 2\. Den Workflow Schritt für Schritt ausführen

![Anleitung zu den Workflow-Schritten](https://mintcdn.com/dripart/TwfNQ2dEaWQA7tIL/images/tutorial/flux/flux_1_kontext_dev_basic_step_guide.jpg?fit=max&auto=format&n=TwfNQ2dEaWQA7tIL&q=85&s=90995e36fa39a53693aeff3b560c60ef) Anhand der Nummern im Bild können Sie den Workflow-Durchlauf abschließen:

  1. Laden Sie im Node `Load Diffusion Model` das Modell `flux1-dev-kontext_fp8_scaled.safetensors`
  2. Stellen Sie im Node `DualCLIP Load` sicher, dass `clip_l.safetensors` und `t5xxl_fp16.safetensors` oder `t5xxl_fp8_e4m3fn_scaled.safetensors` geladen sind
  3. Stellen Sie im Node `Load VAE` sicher, dass das Modell `ae.safetensors` geladen ist
  4. Laden Sie im Node `Load Image(from output)` das bereitgestellte Eingabebild
  5. Ändern Sie im Node `CLIP Text Encode` die Prompts; unterstützt wird nur Englisch
  6. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um den Workflow auszuführen



## FLUX Kontext Prompt-Techniken

### 1\. Einfache Änderungen

  * Einfach und direkt: `"Change the car color to red"`
  * Stil beibehalten: `"Change to daytime while maintaining the same style of the painting"`



### 2\. Stiltransfer

**Prinzipien:**

  * Stil klar benennen: `"Transform to Bauhaus art style"`
  * Eigenschaften beschreiben: `"Transform to oil painting with visible brushstrokes, thick paint texture"`
  * Komposition bewahren: `"Change to Bauhaus style while maintaining the original composition"`



### 3\. Konsistenz der Figuren

**Vorgehen:**

  * Genaue Beschreibung: `"The woman with short black hair"` statt „she“
  * Merkmale bewahren: `"while maintaining the same facial features, hairstyle, and expression"`
  * Schrittweise Änderungen: Zuerst den Hintergrund ändern, dann die Aktionen



### 4\. Textbearbeitung

  * Anführungszeichen verwenden: `"Replace 'joy' with 'BFL'"`
  * Format beibehalten: `"Replace text while maintaining the same font style"`



## Lösungen für häufige Probleme

### Die Figur verändert sich zu stark

❌ Falsch: `"Transform the person into a Viking"` ✅ Richtig: `"Change the clothes to be a viking warrior while preserving facial features"`

### Die Position in der Komposition verändert sich

❌ Falsch: `"Put him on a beach"` ✅ Richtig: `"Change the background to a beach while keeping the person in the exact same position, scale, and pose"`

### Ungenaue Stilanwendung

❌ Falsch: `"Make it a sketch"` ✅ Richtig: `"Convert to pencil sketch with natural graphite lines, cross-hatching, and visible paper texture"`

## Grundprinzipien

  1. **Präzise und klar sein** : Genaue Beschreibungen verwenden, vage Formulierungen vermeiden
  2. **Schrittweises Bearbeiten** : Komplexe Änderungen in mehrere einfache Schritte aufteilen
  3. **Explizites Bewahren** : Angeben, was unverändert bleiben soll
  4. **Wahl der Verben** : „change“, „replace“ statt „transform“ verwenden



## Vorlagen für bewährte Vorgehensweisen

**Objektänderung:** `"Change [object] to [new state], keep [content to preserve] unchanged"` **Stiltransfer:** `"Transform to [specific style], while maintaining [composition/character/other] unchanged"` **Hintergrundaustausch:** `"Change the background to [new background], keep the subject in the exact same position and pose"` **Textbearbeitung:** `"Replace '[original text]' with '[new text]', maintain the same font style"`

> **Denken Sie daran:** Je präziser, desto besser. Kontext ist hervorragend darin, detaillierte Anweisungen zu verstehen und Konsistenz zu wahren.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/flux/flux-1-kontext-dev.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/flux/flux-1-kontext-dev)

[FLUX.1 Krea Dev](https://docs.comfy.org/de/tutorials/flux/flux1-krea-dev)[Flux.1 Text-zu-Bild](https://docs.comfy.org/de/tutorials/flux/flux-1-text-to-image)
