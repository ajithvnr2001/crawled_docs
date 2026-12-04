---
url: https://docs.comfy.org/de/tutorials/audio/stable-audio/stable-audio-3/
title: Stable Audio 3 in ComfyUI: Text-zu-Audio-Generierung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:38.863356+00:00
---

# Stable Audio 3 in ComfyUI: Text-zu-Audio-Generierung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/audio/stable-audio/stable-audio-3/

## Auf dieser Seite

Nach oben

  * Verfügbare Workflows
    * Stable Audio 3.0 Medium
    * Stable Audio 3.0 Medium Base
  * Modell herunterladen
    * Checkpoints
    * Text-Encoder



Stable Audio

# Stable Audio 3 in ComfyUI: Text-zu-Audio-Generierung

Seite kopierenSeite kopieren

Stable Audio 3 von Stability AI in ComfyUI für Text zu Audio nutzen, mit Qwen-Prompt-Erweiterung und kategoriebasiertem Reprompting.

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

**Stable Audio 3** ([GitHub](https://github.com/Stability-AI/stable-audio-3)) ist das neueste Open-Source-Audio-Generierungsmodell von Stability AI. Es wurde mit vollständig lizenzierten Musikdaten trainiert und ist für die kommerzielle Nutzung lizenziert. Es verwendet einen dedizierten Subgraph-Node, um aus Textbeschreibungen hochwertiges Stereo-Audio (einschließlich Musik, Soundeffekten und Instrumenten) zu erzeugen, mit optionalem, von Qwen gestütztem, kategoriebewusstem Reprompting. Stable Audio 3 ist in drei Varianten verfügbar:

  * **Small-SFX** : Soundeffekte und kurze Ambience, bis zu 2:00. Klein genug, um auf der CPU zu laufen.
  * **Small-Music** : Kurze Musik-Loops, gerätetauglich, bis zu 2:00.
  * **Medium** : Längere Tracks mit stärkerer Struktur und Musikalität, bis zu ~6:20. Benötigt eine GPU.

**Weiterführende Links** :

  * [GitHub: Stability-AI/stable-audio-3](https://github.com/Stability-AI/stable-audio-3)
  * [Hugging Face (Comfy-Org/stable-audio-3)](https://huggingface.co/Comfy-Org/stable-audio-3)
  * [Blog: Ankündigung](https://blog.comfy.org/p/stable-audio-3-day-0-support)



## Verfügbare Workflows

### Stable Audio 3.0 Medium

Geben Sie eine kurze Textidee, optional die Dauer, den Seed und die Kategorie ein. Generieren Sie Stereo-Audio (Musik, SFX oder Instrumente) mit Stable Audio 3 und optionaler KI-gesteuerter Prompt-Erweiterung. ![Vorschau des Workflows Stable Audio 3 Medium](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_stable_audio_3_medium-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Stable Audio 3.0 Medium” suchen

Der Workflow **Stable Audio 3 Medium** ist eine voll ausgestattete Pipeline zur Text-zu-Audio-Generierung. Sie geben eine kurze Textidee, optional die Dauer, den Seed und die Kategorie an. Der Workflow erweitert Ihren Prompt mit Qwen über eine **kategorieabhängige Reprompt-Vorlage** und generiert anschließend Stereo-Audio mit dem Checkpoint Stable Audio 3. **Verwendung** :

  1. **Textidee** : Geben Sie eine kurze Beschreibung des Tons, der Musik oder des Effekts ein, den Sie möchten (z. B. „upbeat electronic dance track with heavy bass“)
  2. **Dauer** : Legen Sie die gewünschte Länge des Clips in Sekunden fest (Standardwert variiert)
  3. **Seed** : Steuern Sie die Reproduzierbarkeit über den Seed-Wert
  4. **Kategorie** : Wählen Sie eine Reprompt-Voreinstellung: **Music** , **Instrument** , **SFX** oder **One-shot**
  5. **Reprompt aktivieren** : Schalten Sie `use_reprompt` ein, damit Qwen Ihre kurze Idee vor der Generierung zu einem detaillierten Prompt erweitert
  6. Klicken Sie auf **Run** (`Ctrl/Cmd + Enter`), um zu generieren. Das Audio wird unter `ComfyUI/output/audio/` gespeichert



### Stable Audio 3.0 Medium Base

Geben Sie eine kurze Textbeschreibung eines Tons, einer Musik oder eines Effekts ein. Der Workflow erweitert Ihren Prompt mit Qwen und generiert einen Stereo-Audioclip aus Stable Audio 3. ![Vorschau des Workflows Stable Audio 3 Medium Base](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_stable_audio_3_medium_base-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Stable Audio 3.0 Medium Base” suchen

Eine vereinfachte Version von Stable Audio 3 ohne Qwen-Reprompt-Erweiterung. Sie erwartet einen vollständigen Text-Prompt und übergibt ihn direkt an das Modell. Verwenden Sie diese Variante, wenn Sie bereits einen detaillierten Prompt haben und eine schnellere Generierung wünschen. **Verwendung** :

  1. **Text-Prompt** : Geben Sie eine detaillierte Beschreibung des gewünschten Audios ein
  2. **Dauer** : Legen Sie die Länge des Clips in Sekunden fest
  3. **Seed** : Steuern Sie die Reproduzierbarkeit
  4. Klicken Sie auf **Run** (`Ctrl/Cmd + Enter`), um zu generieren



## Modell herunterladen

Beim Laden des Workflows zeigt ComfyUI Ihnen Download-Links für alle fehlenden Modelle an. Für die manuelle Einrichtung laden Sie die untenstehenden Dateien herunter und legen sie in den richtigen Ordnern ab.

### Checkpoints

## stable_audio_3_medium.safetensors

Für den Medium-Workflow. In models/checkpoints/ ablegen.

## stable_audio_3_medium_base.safetensors

Für den Medium Base-Workflow. In models/checkpoints/ ablegen.

Legen Sie die Checkpoints hier ab:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 checkpoints/
    │       ├── stable_audio_3_medium.safetensors
    │       └── stable_audio_3_medium_base.safetensors
    

### Text-Encoder

## t5gemma_b_b_ul2.safetensors

Erforderlich für alle Stable Audio 3-Workflows. In models/text_encoders/ ablegen.

## qwen3.5_2b_bf16.safetensors

Erforderlich für den Medium-Workflow (Qwen-Reprompt). In models/text_encoders/ ablegen.

Legen Sie die Text-Encoder hier ab:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 text_encoders/
    │       ├── t5gemma_b_b_ul2.safetensors
    │       └── qwen3.5_2b_bf16.safetensors
    

Drücken Sie nach dem Ablegen der Dateien **R** in ComfyUI, um die Nodes zu aktualisieren und die neuesten Modelle zu laden.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/audio/stable-audio/stable-audio-3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/audio/stable-audio/stable-audio-3)

[Stable Audio 1.0](https://docs.comfy.org/de/tutorials/audio/stable-audio/stable-audio-1)[ACE-Step 1.0](https://docs.comfy.org/de/tutorials/audio/ace-step/ace-step-v1)
