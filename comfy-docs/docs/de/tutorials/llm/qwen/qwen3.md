---
url: https://docs.comfy.org/de/tutorials/llm/qwen/qwen3/
title: Qwen 3.0 in ComfyUI: LLM-Textgenerierung mit TextGenerate - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:42.706248+00:00
---

# Qwen 3.0 in ComfyUI: LLM-Textgenerierung mit TextGenerate - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/llm/qwen/qwen3/

## Auf dieser Seite

Nach oben

  * Anwendungsfälle
  * Verfügbarer Workflow
    * Qwen3.0: Textgenerierung
  * Modelldownload



LLM

# Qwen 3.0 in ComfyUI: LLM-Textgenerierung mit TextGenerate

Seite kopierenSeite kopieren

Qwen3 4B Thinking in ComfyUI über den integrierten TextGenerate-Node nutzen: Prompt-Umschreibung, Chain-of-Thought-Reasoning und strukturierte Textanalyse.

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

**Qwen 3.0** (auch bekannt als Qwen3) ist ein leistungsfähiges Open-Source-LLM von Alibaba Cloud für Textgenerierung, Reasoning und strukturierte Analyse. Es wird in ComfyUI über den integrierten `TextGenerate`-Node nativ unterstützt. **Modell-Highlights** :

  * **Starkes Reasoning** : Qwen3-4B-Thinking unterstützt schrittweises Chain-of-Thought-Reasoning
  * **Fokus auf Textgenerierung** : optimiert für strukturierte Textausgabe, Analyse und Coding-Aufgaben
  * **ComfyUI-nativ** : funktioniert mit dem integrierten `TextGenerate`-Node, keine Custom Nodes erforderlich
  * **Leichtgewichtig** : ein 4B-Textencoder, 7,5 GB auf der Festplatte, passt auf eine Consumer-GPU



## Anwendungsfälle

Qwen 3.0 eignet sich gut für Aufgaben, die eine strukturierte Textgenerierung und intelligentes Schlussfolgern innerhalb eines ComfyUI Workflows erfordern:

  * **Prompt-Optimierung** : Übergeben Sie vorhandene Prompts an Qwen 3.0 und lassen Sie sie umschreiben, erweitern oder verfeinern, um bessere Ergebnisse bei der Bildgenerierung zu erzielen. Wandeln Sie zum Beispiel einen kurzen Keyword-Prompt in detaillierte, strukturierte Beschreibungen mit Angaben zu Stil, Beleuchtung und Komposition um.
  * **Schlussfolgern über die Workflow-Logik** : Nutzen Sie das Modell, um Workflow-Parameter zu analysieren, Verarbeitungsschritte vorzuschlagen oder strukturierte Anweisungen zu generieren, die in andere Nodes eingespeist werden.
  * **Textbasierte Analyse** : Extrahieren Sie Informationen, klassifizieren Sie Inhalte oder generieren Sie strukturierte Berichte aus Texteingaben.
  * **Chain-of-Thought-Reasoning** : Aktivieren Sie den Thinking-Modus für komplexe mehrstufige Aufgaben, die von einem Zwischenschritt des Schlussfolgerns profitieren, bevor die endgültige Ausgabe erzeugt wird.



## Verfügbarer Workflow

### Qwen3.0: Textgenerierung

Geben Sie einen Text-Prompt ein, um mit dem Modell Qwen3-4B-Thinking detaillierte, durchdachte Antworten zu generieren. ![Vorschau des Workflows zur Textgenerierung mit Qwen 3.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/llm_qwen3_text_gen-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Qwen3.0: Text Generation” suchen

Dieser Workflow demonstriert die zentralen Fähigkeiten von Qwen 3.0 zur **Textgenerierung**. Er nimmt einen Text-Prompt entgegen und generiert detaillierte, strukturierte Antworten mithilfe der integrierten Reasoning-Fähigkeiten des Modells. **Eingaben** :

  * **Text-Prompt** : Ihre Frage, Anweisung oder Aufgabenbeschreibung

**Wichtige Steuerelemente** :

  * **Max length** : maximale Anzahl der zu generierenden Tokens (Standard: 256)
  * **Sampling mode** : Sampling ein- oder ausschalten und Temperatur, top-k, top-p, Repetition Penalty und Seed anpassen
  * **Thinking mode** : schrittweises Reasoning vor der endgültigen Antwort aktivieren
  * **Use default template** : den integrierten System-Prompt auf das Modell anwenden

**Ausgabe** :

  * **Generated text** : die Antwort des Modells als reiner Text-String



## Mehr über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

## Modelldownload

Qwen 3.0 lädt das 4B-Modell als Textencoder in ComfyUI. Qwen 3.0 unterstützt nur diese Größe.

## qwen_3_4b

Das Modell, das der Workflow lädt. 7.49 GB.

Legen Sie die heruntergeladene `.safetensors`-Datei hier ab:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   └── 📂 text_encoders/
    │       └── qwen_3_4b.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/llm/qwen/qwen3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/llm/qwen/qwen3)

[Gemma 4](https://docs.comfy.org/de/tutorials/llm/gemma4/gemma4)[Qwen3.5](https://docs.comfy.org/de/tutorials/llm/qwen/qwen3_5)
