---
url: https://docs.comfy.org/de/tutorials/llm/qwen/qwen3_5/
title: Qwen3.5 in ComfyUI: Multimodales LLM f\u00fcr Image Captioning - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:42.865532+00:00
---

# Qwen3.5 in ComfyUI: Multimodales LLM für Image Captioning - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/llm/qwen/qwen3_5/

## Auf dieser Seite

Nach oben

  * Anwendungsfälle
  * Verfügbarer Workflow
    * Qwen3.5: Textgenerierung
  * Modelldownload



LLM

# Qwen3.5 in ComfyUI: Multimodales LLM für Image Captioning

Seite kopierenSeite kopieren

Qwen3.5 von Alibaba Cloud in ComfyUI nutzen: multimodales LLM für Bildbeschreibungen, Reverse Prompts und visuelle Fragen mit dem TextGenerate-Node.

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

**Qwen3.5** ist ein quelloffenes multimodales LLM von Alibaba Cloud, das auf der Qwen 3.0-Serie aufbaut und um Bildverständnisfunktionen erweitert wurde. Es unterstützt sowohl die Textgenerierung als auch bildbasierte Aufgaben wie Bildbeschreibung und Reverse Prompt Engineering. **Modell-Highlights** :

  * **Multimodal** : akzeptiert Text- und Bildeingaben für Aufgaben zum visuellen Verständnis
  * **Bildbeschreibung** : kann Bilder beschreiben und detaillierte Beschreibungen generieren
  * **Reverse Prompt Engineering** : Prompts und Generierungsparameter aus Referenzbildern extrahieren
  * **ComfyUI nativ** : funktioniert mit dem integrierten `TextGenerate`-Node, keine Custom Nodes erforderlich
  * **Leichtgewichtig** : Der Workflow verwendet ein 9B-Modell, das auf w4a8 quantisiert ist und 7.3 GB auf der Festplatte belegt, sodass es auf eine Consumer-GPU passt



## Anwendungsfälle

Qwen3.5 eignet sich besonders für Szenarien, in denen die Kombination aus visuellem Verständnis und Textgenerierung einen Mehrwert für einen ComfyUI-Workflow bietet:

  * **Umgekehrtes Prompt-Engineering für Bilder** : Übergeben Sie Qwen3.5 ein Referenzbild und bitten Sie es, einen detaillierten Text-Prompt zu generieren, der das Bild reproduzieren könnte. Das ist besonders nützlich, wenn Sie auf ein großartiges Bild stoßen, aber nicht wissen, mit welchem Prompt es erzeugt wurde.
  * **Prompt-Optimierung** : Laden Sie einen vorhandenen Prompt und ein Bildkonzept und bitten Sie Qwen3.5, Prompts mit reicheren Details zu generieren, zu verfeinern oder zu erweitern, um bessere Generierungsergebnisse zu erzielen.
  * **Bildbeschriftung** : Generieren Sie automatisch Beschriftungen, Beschreibungen oder Metadaten-Tags für generierte Bilder, nützlich für die Katalogisierung oder die Vorbereitung von Trainingsdaten.
  * **Visuelle Fragebeantwortung** : Stellen Sie Fragen zum Bildinhalt („Welche Objekte sind in dieser Szene?“, „Welche Farbe hat der Hintergrund?“) und erhalten Sie strukturierte Textantworten.
  * **Textlesen** : Mit einem geeigneten Prompt kann das Modell versuchen, sichtbaren Text oder Beschriftungen in Bildern zu lesen, wobei die Zuverlässigkeit von der Qualität und Klarheit des gerenderten Texts abhängt.



## Verfügbarer Workflow

### Qwen3.5: Textgenerierung

Verwenden Sie das Qwen3.5-Modell, um ein Eingabebild zu analysieren und beschreibende Text-Prompts zu generieren. Dieser Workflow führt Image-Captioning und Reverse Prompt Engineering aus. ![Vorschau des Qwen3.5-Workflows zur Textgenerierung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/llm_qwen3_5_text_gen-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Qwen3.5: Text Generation“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## man_with_red_hat.png

`LoadImage`-Node 2 · `man_with_red_hat.png`

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/man_with_red_hat.png)

Dieser Workflow demonstriert die Fähigkeiten von Qwen3.5 in den Bereichen **Textgenerierung und Bildverständnis**. Er akzeptiert einen Text-Prompt und ein optionales Bild und generiert auf Basis der Eingaben beschreibenden Text oder eine strukturierte Analyse. **Eingaben** :

  * **Text-Prompt** : Ihre Frage, Anweisung oder Aufgabenbeschreibung
  * **Bild** (optional): für Aufgaben zum visuellen Verständnis (Image-Captioning, Reverse Prompt Engineering, Prompt-Optimierung usw.)

**Wichtige Steuerelemente** :

  * **Max length** : maximale Anzahl der zu generierenden Tokens (Standard: 256)
  * **Sampling mode** : Sampling ein- oder ausschalten und Temperatur, Top-k, Top-p, Repetition Penalty und Seed anpassen
  * **Use default template** : wendet den integrierten System-Prompt des Modells an

**Ausgabe** :

  * **Generated text** : die Antwort des Modells als reine Textzeichenkette



## Mehr über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

## Modelldownload

Qwen3.5-Modelle werden in ComfyUI als Text-Encoder geladen. Der Workflow lädt die 9B-w4a8-Datei; nach dem Download können Sie auf eine andere Größe wechseln.

## Qwen3.5 9B (w4a8)

Das Modell, das der Workflow lädt. 7,34 GB.

## Qwen3.5 9B (int8)

Höhere Wiedergabetreue, 9,75 GB. Setzen Sie nach dem Download `clip_name` des Loaders auf diese Datei.

## Qwen3.5 2B (bf16)

Am kleinsten, 4,55 GB, für Setups mit wenig VRAM. Setzen Sie nach dem Download `clip_name` des Loaders auf diese Datei.

## Alle Varianten anzeigen

Alle Qwen3.5-Modellgewichte durchsuchen.

Legen Sie die heruntergeladene `.safetensors`-Datei hier ab:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 text_encoders/
    │       └── qwen3.5_9b_w4a8_gptq.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/llm/qwen/qwen3_5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/llm/qwen/qwen3_5)

[Qwen 3.0](https://docs.comfy.org/de/tutorials/llm/qwen/qwen3)[Übersicht](https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3)
