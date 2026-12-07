---
url: https://docs.comfy.org/de/built-in-nodes/OpenAIInputFiles/
title: OpenAI ChatGPT-Eingabedateien - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:55.658433+00:00
---

# OpenAI ChatGPT-Eingabedateien - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/OpenAIInputFiles/

Openai

# OpenAI ChatGPT-Eingabedateien - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Lädt Eingabedateien für die OpenAI API und formatiert sie.

Seite kopierenSeite kopieren

Lädt Eingabedateien für die OpenAI API und formatiert sie. Dieser Node bereitet Text- (.txt) und PDF-Dateien (.pdf) darauf vor, als Kontext-Eingaben für den OpenAI Chat Node verwendet zu werden. Die Dateien werden vom OpenAI-Modell gelesen, wenn eine Antwort generiert wird. Mehrere Nodes vom Typ OpenAI Input Files können verkettet werden, um mehrere Dateien in einer einzigen Nachricht einzubinden.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`file`| Eingabedateien, die als Kontext für das Modell eingebunden werden sollen. Derzeit werden nur Text- (.txt) und PDF-Dateien (.pdf) akzeptiert. Die Dateien müssen kleiner als 32MB sein.| COMBO| Ja| Mehrere Optionen verfügbar (alle .txt- und .pdf-Dateien im Eingabeverzeichnis unter 32MB)  
`OPENAI_INPUT_FILES`| Eine optionale zusätzliche Datei bzw. optionale zusätzliche Dateien, die zusammen mit der von diesem Node geladenen Datei gebündelt werden. Ermöglicht die Verkettung von Eingabedateien, sodass eine einzelne Nachricht mehrere Eingabedateien enthalten kann.| OPENAI_INPUT_FILES| Nein| N/A  
  
**Dateieinschränkungen:**

  * Es werden nur .txt- und .pdf-Dateien unterstützt
  * Maximale Dateigröße: 32MB
  * Dateien werden aus dem ComfyUI-Eingabeverzeichnis geladen



## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`OPENAI_INPUT_FILES`| Formatierte Eingabedateien, die als Kontext für OpenAI-API-Aufrufe verwendet werden können.| OPENAI_INPUT_FILES  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/OpenAIInputFiles/de.md)

* * *

**Source fingerprint (SHA-256):** `6554e685184ced830ee27aa96efefc8bb9616bd0504685bdb643c715ebc6dd98`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/OpenAIInputFiles.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/OpenAIInputFiles)

[OpenAI ChatGPT](https://docs.comfy.org/de/built-in-nodes/OpenAIChatNode)[OpenRouter LLM](https://docs.comfy.org/de/built-in-nodes/OpenRouterLLMNode)
