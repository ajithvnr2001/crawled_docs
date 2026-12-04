---
url: https://docs.comfy.org/de/tutorials/llm/gemma4/gemma4/
title: Gemma 4 in ComfyUI: multimodales LLM mit TextGenerate - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:42.760719+00:00
---

# Gemma 4 in ComfyUI: multimodales LLM mit TextGenerate - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/llm/gemma4/gemma4/

## Auf dieser Seite

Nach oben

  * Verfügbarer Workflow
    * Gemma4: Textgenerierung
  * Modelldownload



LLM

# Gemma 4 in ComfyUI: multimodales LLM mit TextGenerate

Seite kopierenSeite kopieren

Gemma 4 von Google in ComfyUI mit dem TextGenerate-Node nutzen: Textgenerierung, Bildverständnis und Audiotranskription.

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

**Gemma 4** ist die neueste Generation leichtgewichtiger offener LLMs von Google DeepMind, entwickelt für Textgenerierung, Bildverständnis, Videoanalyse, Audiotranskription und strukturierte Werkzeugnutzung. In ComfyUI wird es nativ als Standardmodell für **Text Generation** unterstützt. **Modell-Highlights** :

  * **Multimodal von Grund auf** : akzeptiert Text-, Bild-, Video- und Audioeingaben gleichzeitig
  * **Drei Größen verfügbar** : 
    * **E2B (2B)** : schnell und leichtgewichtig, ideal für Consumer-GPUs
    * **E4B (4B)** : ausgewogene Leistung, empfohlener Standard
    * **12B** : beste Qualität, erfordert mehr VRAM
  * **Denkmodus** : integriertes schrittweises Schlussfolgern vor der Generierung von Antworten
  * **Langer Kontext** : bis zu 128K Token (E2B/E4B) und 256K Token (12B)
  * **Mehrsprachig** : über 35 Sprachen sofort einsatzbereit, auf über 140 vortrainiert
  * **Function Calling** : native Unterstützung für strukturierte Werkzeugnutzung und agentische Workflows
  * **Nativ in ComfyUI** : wird über die integrierten Nodes `TextGenerate` und `CLIPLoader` geladen und ausgeführt

**Verwandte Links** :

  * [Hugging Face (Comfy-Org/gemma-4)](https://huggingface.co/Comfy-Org/gemma-4)
  * [Google AI for Developers](https://ai.google.dev/gemma)
  * [ComfyUI-Quellcode (nodes_textgen.py)](https://github.com/Comfy-Org/ComfyUI/blob/master/comfy_extras/nodes_textgen.py)



## Verfügbarer Workflow

### Gemma4: Textgenerierung

Geben Sie Ihren Text-Prompt und optional ein Bild, Audio oder Video ein. Generieren Sie Textausgaben mit konfigurierbarem Reasoning, Coding und mehrsprachiger Unterstützung. ![Vorschau des Workflows zur Textgenerierung mit Gemma 4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/llm_gemma4_text_gen-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Gemma4: Text Generation“ suchen

**Eingabematerialien** Laden Sie diese optionalen Dateien in die passenden Nodes hoch:

## the_lily_veil.png

`LoadImage` Node 2 · `the_lily_veil.png`

## long_demo.mp3

`LoadAudio` Node 5 · `long_demo.mp3`

## video_wan_vace_inpainting_input_video.mp4

`LoadVideo` Node 6 · wird bei der Generierung in diesem Workflow nicht verwendet · `video_wan_vace_inpainting_input_video.mp4`

Dieser Workflow demonstriert die zentralen Fähigkeiten von Gemma 4 bei der **Textgenerierung**. Er akzeptiert optional ein Bild, eine Audiodatei oder ein Video als zusätzlichen Kontext neben Ihrem Text-Prompt und generiert Ausgaben in natürlicher Sprache, mit Unterstützung für Reasoning, Coding und mehrsprachige Prompts. **Eingaben** :

  * **Text-Prompt** : Ihre Frage oder Anweisung
  * **Bild** (optional): für Aufgaben zum visuellen Verständnis (OCR, Objekterkennung, Diagramme lesen usw.)
  * **Audio** (optional): für Spracherkennung oder Transkription
  * **Video** (optional): Die Vorlage lädt das Video und teilt es mit **GetVideoComponents** auf, diese Frames sind jedoch nicht mit dem Textgenerator verbunden, daher beeinflusst das Video die Ausgabe nicht

**Wichtige Steuerelemente** :

  * **Max length** : maximale Anzahl der zu generierenden Tokens (Standard 256)
  * **Sampling mode** : Sampling ein- oder ausschalten und Temperatur, top-k, top-p, Repetition Penalty und Seed anpassen
  * **Thinking mode** : schrittweises Reasoning vor der endgültigen Antwort aktivieren
  * **Use default template** : den integrierten System-Prompt für das Modell anwenden

**Ausgabe** :

  * **Generated text** : die Antwort des Modells als reine Textzeichenkette



## Über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

## Modelldownload

Der Workflow lädt einen Gemma-4-Textencoder aus `models/text_encoders/`. Laden Sie die E4B-int8-Datei herunter oder die kleinere E2B-Datei, wenn der VRAM knapp ist:

## Gemma 4 4B (E4B IT int8)

Das Modell, das der Workflow lädt. 8.09 GB.

## Gemma 4 2B (E2B IT int8)

Kleiner und schneller, 5.2 GB. Stellen Sie nach dem Download `clip_name` im Loader darauf ein.

## Alle Varianten anzeigen

Alle Gemma-4-Modellgewichte durchsuchen.

Legen Sie die heruntergeladene `.safetensors`-Datei hier ab:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 text_encoders/
    │       └── gemma4_e4b_it_int8_convrot.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/llm/gemma4/gemma4.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/llm/gemma4/gemma4)

[Hunyuan3D-2](https://docs.comfy.org/de/tutorials/3d/hunyuan3D-2)[Qwen 3.0](https://docs.comfy.org/de/tutorials/llm/qwen/qwen3)
