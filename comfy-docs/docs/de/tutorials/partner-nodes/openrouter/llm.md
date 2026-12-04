---
url: https://docs.comfy.org/de/tutorials/partner-nodes/openrouter/llm/
title: OpenRouter LLM in ComfyUI: Viele Modelle in einem Node - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:50.376572+00:00
---

# OpenRouter LLM in ComfyUI: Viele Modelle in einem Node - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/openrouter/llm/

## Auf dieser Seite

Nach oben

  * Wofür OpenRouter LLM geeignet ist
  * Unterstützte Modelle
  * Modellspezifische Eingaben
    * OpenRouter LLM
    * Zusätzliche Hinweise



OpenRouter

# OpenRouter LLM in ComfyUI: Viele Modelle in einem Node

Seite kopierenSeite kopieren

Der OpenRouter-LLM-Partner-Node in ComfyUI für Chat, Reasoning, Vision und webgestützte Antworten über viele Modellanbieter hinweg.

Seite kopierenSeite kopieren

[OpenRouter](https://openrouter.ai) ist eine einheitliche Routing-Plattform für große Sprachmodelle. Sie stellt viele Anbieter über eine einzige API bereit, sodass Sie Modelle wechseln können, ohne Ihre Integration zu ändern. ComfyUI verbindet sich über den Partner-Node **OpenRouter LLM** , der eine kuratierte Liste von Text- und multimodalen Modellen (Claude, GPT, Gemini, Grok, Meta Muse, DeepSeek, Qwen, Mistral, GLM, Kimi und Perplexity Sonar) in einem einzigen Node anbietet.

## Wofür OpenRouter LLM geeignet ist

  * **Text-Chat** : Prompts und optional `system_prompt` für Rollen- oder Aufgabenanweisungen
  * **Vision** : Referenzbilder bei unterstützten Modellen anhängen (die Anzahl der Slots hängt vom Modell ab)
  * **Videoeingabe** : Gemini 3.5 Flash, Qwen 3.6 Plus/Flash und die Meta Muse Modelle akzeptieren optionale Referenzvideos
  * **Reasoning** : `reasoning_effort` bei Reasoning-/Frontier-Reasoning-Modellen (`off`, `low`, `medium`, `high`). Die Meta Muse Modelle führen immer Reasoning aus, daher beginnen ihre Stufen bei `minimal` und es gibt kein `off`
  * **Websuche** : Perplexity Sonar Modelle stellen `search_context_size` für fundierte Antworten bereit

Die Token-Preise sind unter [Partner-Node-Preise](https://docs.comfy.org/de/tutorials/partner-nodes/pricing#openrouter) aufgeführt.

## Unterstützte Modelle

Modell| Vision (max. Bilder)| Video| Zusätzliche Optionen  
---|---|---|---  
`anthropic/claude-opus-5`| 20| Keine| Reasoning effort  
`anthropic/claude-opus-4.8`| 20| Keine| Reasoning effort  
`anthropic/claude-opus-4.7`| 20| Keine| Reasoning effort  
`anthropic/claude-fable-5`| 20| Keine| Reasoning effort  
`anthropic/claude-sonnet-5`| 20| Keine| Reasoning effort  
`anthropic/claude-haiku-4.5`| 20| Keine| Reasoning effort  
`openai/gpt-5.6-sol-pro`| 20| Keine| Reasoning effort  
`openai/gpt-5.6-sol`| 20| Keine| Reasoning effort  
`openai/gpt-5.6-terra-pro`| 20| Keine| Reasoning effort  
`openai/gpt-5.6-terra`| 20| Keine| Reasoning effort  
`openai/gpt-5.6-luna-pro`| 20| Keine| Reasoning effort  
`openai/gpt-5.6-luna`| 20| Keine| Reasoning effort  
`openai/gpt-5.5-pro`| 20| Keine| Reasoning effort  
`openai/gpt-5.5`| 20| Keine| Reasoning effort  
`google/gemini-3.5-flash`| 20| Bis zu 4| Reasoning effort  
`x-ai/grok-4.5`| 20| Keine| Reasoning effort  
`x-ai/grok-4.20`| 20| Keine| Reasoning effort  
`x-ai/grok-4.3`| 20| Keine| Reasoning effort  
`meta/muse-wonder`| 50| Bis zu 5| Reasoning effort, immer aktiv  
`meta/muse-spark-1.3`| 50| Bis zu 5| Reasoning effort, immer aktiv  
`meta/muse-ember`| 50| Bis zu 5| Reasoning effort, immer aktiv  
`deepseek/deepseek-v4-pro`| Keine| Keine| Reasoning effort  
`deepseek/deepseek-v4-flash`| Keine| Keine| Reasoning effort  
`deepseek/deepseek-v3.2`| Keine| Keine| Reasoning effort  
`qwen/qwen3.6-plus`| 10| Bis zu 4| Reasoning effort  
`qwen/qwen3.6-flash`| 10| Bis zu 4| Reasoning effort  
`mistralai/mistral-large-2512`| 8| Keine| Keine  
`mistralai/mistral-medium-3-5`| 8| Keine| Reasoning effort  
`z-ai/glm-4.6`| Keine| Keine| Reasoning effort  
`z-ai/glm-5`| Keine| Keine| Reasoning effort  
`moonshotai/kimi-k3`| 10| Keine| Reasoning effort  
`moonshotai/kimi-k2.6`| 10| Keine| Reasoning effort  
`perplexity/sonar-pro`| Keine| Keine| Search context size  
`perplexity/sonar-reasoning-pro`| Keine| Keine| Search context size, reasoning effort  
`perplexity/sonar-deep-research`| Keine| Keine| Search context size, reasoning effort  
  
Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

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

## Modellspezifische Eingaben

Das Dropdown **model** ist eine dynamische Combobox. Wenn Sie das Modell ändern, aktualisiert der Node, welche Eingaben angezeigt werden:

  * **Image slots** : nur bei visionsfähigen Modellen sichtbar; die Anzahl der Slots entspricht dem Limit des Modells
  * **Video slots** : nur bei Gemini 3.5 Flash und Qwen 3.6 Plus/Flash sichtbar
  * **Reasoning effort** : bei Reasoning- und Frontier-Reasoning-Modellen sichtbar
  * **Search context size** : bei Perplexity-Sonar-Modellen sichtbar

Nur-Text-Modelle blenden Bild- und Videoeingaben aus.

### OpenRouter LLM

Wählen Sie ein Modell aus der kuratierten Liste von OpenRouter aus (Claude, GPT, Gemini usw.). Generieren Sie eine Textantwort mit optionalen Medien-Uploads für visionsfähige Modelle. ![Vorschau des OpenRouter LLM Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openrouter_llm-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „OpenRouter LLM“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## contact_sheet_app_input_1.png

`LoadImage`-Node 2 · `contact_sheet_app_input_1.png`

![contact_sheet_app_input_1.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/contact_sheet_app_input_1.png)

In diesem Beispiel analysiert der Workflow ein Referenzbild und gibt einen Text-zu-Bild-Prompt für nachgelagerte Bild-Nodes zurück. Sie können **Load Image** weglassen, die Prompts ändern oder den Node-Graph für Ihren eigenen Anwendungsfall vollständig neu aufbauen.

Wenn Sie die Vorlage als Referenz verwenden, sieht ein typischer Durchlauf so aus:

  1. Laden Sie in **Load Image** das Referenzbild (für reinen Text-Chat überspringen)
  2. Verbinden Sie in **OpenRouter LLM** das Bild mit `image_1` (weitere Slots werden angezeigt, wenn das Modell sie unterstützt)
  3. Legen Sie im Feld **prompt** z. B. fest, dass das Modell das Bild analysieren und einen Prompt zur Generierung ausgeben soll
  4. (Optional) Legen Sie **system_prompt** in den erweiterten Optionen für Tonfall, Format oder Einschränkungen fest
  5. Wählen Sie im Feld **model** ein Modell aus; passen Sie **reasoning_effort** oder **search_context_size** an, wenn sie angezeigt werden
  6. Klicken Sie auf **Run** oder drücken Sie `Ctrl(cmd) + Enter`
  7. Sehen Sie sich die Antwort in **Preview Any** an



### Zusätzliche Hinweise

  * **seed** : Auf `0` setzen, um ihn wegzulassen; die meisten Modelle behandeln ihn nur als Hinweis
  * Referenzbilder und -videos werden beim Ausführen des Workflows automatisch hochgeladen; Sie verbinden lediglich die Bild- und Videoausgänge von ComfyUI mit dem Node
  * Die Preise pro Modell finden Sie unter [OpenRouter auf der Preisseite](https://docs.comfy.org/de/tutorials/partner-nodes/pricing#openrouter)



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/openrouter/llm.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/openrouter/llm)

[GPT-6 Astra](https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-6-astra)
