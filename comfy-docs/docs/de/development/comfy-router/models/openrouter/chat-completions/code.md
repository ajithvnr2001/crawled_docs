---
url: https://docs.comfy.org/de/development/comfy-router/models/openrouter/chat-completions/code/
title: Chat Completions mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:15.012990+00:00
---

# Chat Completions mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/openrouter/chat-completions/code/

## Auf dieser Seite

Nach oben

  * Anfrage einrichten
  * Schema
    * Eingaben
    * Ausgaben
  * Beispiele
    * Ausgaben
  * Bevor Sie live gehen



Openrouter

# Chat Completions mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie openrouter/chat-completions über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `openrouter/chat-completions`, bereitgestellt durch Comfy Router von Openrouter. **Eingabe:** Text, Bild · **Ausgabe:** Text

## Anfrage einrichten

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Für Python führen Sie `pip install comfy-sdk` aus. Für TypeScript führen Sie `npm install @comfyorg/sdk` aus. cURL verwendet reines HTTP. **Modell-ID:** `openrouter/chat-completions` **Endpunkt:** `POST https://api.comfy.org/v2/models/openrouter/chat-completions`

Für dieses Modell gibt es kein ausführbares Anfragebeispiel. Erstellen Sie den Body anhand der Eingabedokumentation unten und verwenden Sie ihn dann mit dem [Router-Schnellstart](https://docs.comfy.org/de/development/comfy-router/quickstart).

## Schema

### Eingaben

cache_control

object

Aktiviert automatisches Prompt-Caching. Wenn dies auf der obersten Ebene gesetzt wird, fügt das System automatisch Cache-Breakpoints am letzten cachefähigen Block der Anfrage ein. Derzeit für Anthropic-Claude-Modelle unterstützt.

cache_control.ttl

string

Mögliche Werte: `5m`, `1h`

cache_control.type

string

erforderlich

Mögliche Werte: `ephemeral`

debug

object

Debug-Optionen zur Prüfung der Anfragetransformationen (nur Streaming)

debug.echo_upstream_body

boolean

Wenn wahr, wird der transformierte Upstream-Anfrageinhalt zu Beginn des Streams in einem Debug-Chunk ausgegeben. Funktioniert nur im Streaming-Modus.

frequency_penalty

number

Frequency-Penalty (-2.0 bis 2.0)Format: `double`

image_config

object | string | number | object[]

logit_bias

object

Anpassungen der Token-Logit-Bias

logprobs

boolean

Log-Wahrscheinlichkeiten zurückgeben

max_completion_tokens

integer

Maximale Anzahl Tokens in der Completion

max_tokens

integer

Maximale Anzahl Tokens (veraltet, verwenden Sie max_completion_tokens). Hinweis: Einige Anbieter erzwingen ein Minimum von 16.

messages

object[]

erforderlich

Liste der Nachrichten für die Konversation

metadata

object

Schlüssel-Wert-Paare für zusätzliche Objektinformationen (max. 16 Paare, 64 Zeichen für Schlüssel, 512 Zeichen für Werte)

modalities

`text`, `image`, `audio`[]

Ausgabemodalitäten für die Antwort. Unterstützte Werte sind “text”, “image” und “audio”.

model

string

Modell, das für die Completion verwendet werden soll

models

string[]

Modelle, die für die Completion verwendet werden sollen

parallel_tool_calls

boolean

Ob parallele Funktionsaufrufe während der Werkzeugnutzung aktiviert werden sollen. Bei wahr kann das Modell mehrere Werkzeugaufrufe in einer einzigen Antwort generieren.

plugins

object[]

Plugins, die Sie für diese Anfrage aktivieren möchten, einschließlich ihrer Einstellungen.

presence_penalty

number

Presence-Penalty (-2.0 bis 2.0)Format: `double`

provider

object

Wenn mehrere Modellanbieter verfügbar sind, können Sie optional Ihre Routing-Präferenz angeben.

provider.allow_fallbacks

boolean

Ob Backup-Anbieter Anfragen bedienen dürfen

  * true: (Standard) Wenn der primäre Anbieter (oder Ihre benutzerdefinierten Anbieter in “order”) nicht verfügbar ist, wird der nächstbeste Anbieter verwendet.
  * false: Nur den primären/benutzerdefinierten Anbieter verwenden und den Upstream-Fehler zurückgeben, wenn dieser nicht verfügbar ist.



provider.data_collection

`deny`, `allow`

Einstellung zur Datenerfassung. Wenn kein verfügbarer Modellanbieter die Anforderung erfüllt, gibt Ihre Anfrage einen Fehler zurück.

  * allow: (Standard) Anbieter zulassen, die Benutzerdaten nicht flüchtig speichern und möglicherweise darauf trainieren
  * deny: Nur Anbieter verwenden, die keine Benutzerdaten erfassen.



provider.enforce_distillable_text

boolean

Ob das Routing auf Modelle beschränkt werden soll, die Text-Distillation erlauben. Bei wahr werden nur Modelle verwendet, bei denen der Autor die Distillation erlaubt hat.

provider.ignore

`AkashML`, `AI21`, `AionLabs`, `Alibaba`, `Ambient`, `Baidu`, `Amazon Bedrock`, `Amazon Nova`, `Anthropic`, `Arcee AI`, `AtlasCloud`, `Avian`, `Azure`, `BaseTen`, `BytePlus`, `Black Forest Labs`, `Cerebras`, `Chutes`, `Cirrascale`, `Clarifai`, `Cloudflare`, `Cohere`, `Crucible`, `Crusoe`, `DeepInfra`, `DeepSeek`, `DekaLLM`, `Featherless`, `Fireworks`, `Friendli`, `GMICloud`, `Google`, `Google AI Studio`, `Groq`, `Hyperbolic`, `Inception`, `Inceptron`, `InferenceNet`, `Ionstream`, `Infermatic`, `Io Net`, `Inflection`, `Liquid`, `Mara`, `Mancer 2`, `Minimax`, `ModelRun`, `Mistral`, `Modular`, `Moonshot AI`, `Morph`, `NCompass`, `Nebius`, `Nex AGI`, `NextBit`, `Novita`, `Nvidia`, `OpenAI`, `OpenInference`, `Parasail`, `Poolside`, `Perceptron`, `Perplexity`, `Phala`, `Recraft`, `Reka`, `Relace`, `SambaNova`, `Seed`, `SiliconFlow`, `Sourceful`, `StepFun`, `Stealth`, `StreamLake`, `Switchpoint`, `Together`, `Upstage`, `Venice`, `WandB`, `Xiaomi`, `xAI`, `Z.AI`, `FakeProvider` | string[]

Liste der Anbieter-Slugs, die ignoriert werden sollen. Wenn angegeben, wird diese Liste für diese Anfrage mit Ihren kontoweiten Einstellungen für ignorierte Anbieter zusammengeführt.

provider.max_price

object

Das Objekt, das den Höchstpreis angibt, den Sie für diese Anfrage zahlen möchten. USD-Preis pro Million Tokens, für Prompt und Completion.

provider.max_price.audio

string

Preis pro Million Prompt-Tokens

provider.max_price.completion

string

Preis pro Million Prompt-Tokens

provider.max_price.image

string

Preis pro Million Prompt-Tokens

provider.max_price.prompt

string

Preis pro Million Prompt-Tokens

provider.max_price.request

string

Preis pro Million Prompt-Tokens

provider.only

`AkashML`, `AI21`, `AionLabs`, `Alibaba`, `Ambient`, `Baidu`, `Amazon Bedrock`, `Amazon Nova`, `Anthropic`, `Arcee AI`, `AtlasCloud`, `Avian`, `Azure`, `BaseTen`, `BytePlus`, `Black Forest Labs`, `Cerebras`, `Chutes`, `Cirrascale`, `Clarifai`, `Cloudflare`, `Cohere`, `Crucible`, `Crusoe`, `DeepInfra`, `DeepSeek`, `DekaLLM`, `Featherless`, `Fireworks`, `Friendli`, `GMICloud`, `Google`, `Google AI Studio`, `Groq`, `Hyperbolic`, `Inception`, `Inceptron`, `InferenceNet`, `Ionstream`, `Infermatic`, `Io Net`, `Inflection`, `Liquid`, `Mara`, `Mancer 2`, `Minimax`, `ModelRun`, `Mistral`, `Modular`, `Moonshot AI`, `Morph`, `NCompass`, `Nebius`, `Nex AGI`, `NextBit`, `Novita`, `Nvidia`, `OpenAI`, `OpenInference`, `Parasail`, `Poolside`, `Perceptron`, `Perplexity`, `Phala`, `Recraft`, `Reka`, `Relace`, `SambaNova`, `Seed`, `SiliconFlow`, `Sourceful`, `StepFun`, `Stealth`, `StreamLake`, `Switchpoint`, `Together`, `Upstage`, `Venice`, `WandB`, `Xiaomi`, `xAI`, `Z.AI`, `FakeProvider` | string[]

Liste der zuzulassenden Anbieter-Slugs. Wenn angegeben, wird diese Liste für diese Anfrage mit Ihren kontoweiten Einstellungen für zulässige Anbieter zusammengeführt.

provider.order

`AkashML`, `AI21`, `AionLabs`, `Alibaba`, `Ambient`, `Baidu`, `Amazon Bedrock`, `Amazon Nova`, `Anthropic`, `Arcee AI`, `AtlasCloud`, `Avian`, `Azure`, `BaseTen`, `BytePlus`, `Black Forest Labs`, `Cerebras`, `Chutes`, `Cirrascale`, `Clarifai`, `Cloudflare`, `Cohere`, `Crucible`, `Crusoe`, `DeepInfra`, `DeepSeek`, `DekaLLM`, `Featherless`, `Fireworks`, `Friendli`, `GMICloud`, `Google`, `Google AI Studio`, `Groq`, `Hyperbolic`, `Inception`, `Inceptron`, `InferenceNet`, `Ionstream`, `Infermatic`, `Io Net`, `Inflection`, `Liquid`, `Mara`, `Mancer 2`, `Minimax`, `ModelRun`, `Mistral`, `Modular`, `Moonshot AI`, `Morph`, `NCompass`, `Nebius`, `Nex AGI`, `NextBit`, `Novita`, `Nvidia`, `OpenAI`, `OpenInference`, `Parasail`, `Poolside`, `Perceptron`, `Perplexity`, `Phala`, `Recraft`, `Reka`, `Relace`, `SambaNova`, `Seed`, `SiliconFlow`, `Sourceful`, `StepFun`, `Stealth`, `StreamLake`, `Switchpoint`, `Together`, `Upstage`, `Venice`, `WandB`, `Xiaomi`, `xAI`, `Z.AI`, `FakeProvider` | string[]

Eine geordnete Liste von Anbieter-Slugs. Der Router versucht, den ersten Anbieter aus der Teilmenge dieser Liste zu verwenden, der das von Ihnen angeforderte Modell unterstützt, und greift auf den nächsten zurück, wenn dieser nicht verfügbar ist. Sind keine Anbieter verfügbar, schlägt die Anfrage mit einer Fehlermeldung fehl.

provider.preferred_max_latency

number | object

Bevorzugte maximale Latenz (in Sekunden). Kann eine Zahl sein (gilt für p50) oder ein Objekt mit perzentilspezifischen Grenzwerten. Endpunkte oberhalb des Schwellenwerts bzw. der Schwellenwerte können weiterhin verwendet werden, werden beim Routing jedoch nachrangig behandelt. Bei der Verwendung von Fallback-Modellen kann dies dazu führen, dass ein Fallback-Modell statt des primären Modells verwendet wird, wenn es den Schwellenwert erfüllt.

provider.preferred_min_throughput

number | object

Bevorzugter minimaler Durchsatz (in Tokens pro Sekunde). Kann eine Zahl sein (gilt für p50) oder ein Objekt mit perzentilspezifischen Grenzwerten. Endpunkte unterhalb des Schwellenwerts bzw. der Schwellenwerte können weiterhin verwendet werden, werden beim Routing jedoch nachrangig behandelt. Bei der Verwendung von Fallback-Modellen kann dies dazu führen, dass ein Fallback-Modell statt des primären Modells verwendet wird, wenn es den Schwellenwert erfüllt.

provider.quantizations

`int4`, `int8`, `fp4`, `fp6`, `fp8`, `fp16`, `bf16`, `fp32`, `unknown`[]

Eine Liste von Quantisierungsstufen, nach denen die Anbieter gefiltert werden.

provider.require_parameters

boolean

Ob Anbieter so gefiltert werden, dass nur solche verbleiben, die die von Ihnen angegebenen Parameter unterstützen. Wenn diese Einstellung weggelassen oder auf false gesetzt wird, erhalten Anbieter nur die Parameter, die sie unterstützen, und ignorieren den Rest.

provider.sort

`price`, `throughput`, `latency`, `exacto` | object

Die Sortierstrategie für diese Anfrage, wenn „order“ nicht angegeben ist. Wenn sie gesetzt ist, wird kein Load Balancing durchgeführt.

provider.zdr

boolean

Ob das Routing auf reine ZDR-Endpunkte (Zero Data Retention) beschränkt werden soll. Bei true werden nur Endpunkte verwendet, die keine Prompts speichern.

reasoning

object

Konfigurationsoptionen für Reasoning-Modelle

reasoning.effort

`xhigh`, `high`, `medium`, `low`, `minimal`, `none`

Begrenzt den Aufwand für das Reasoning bei Reasoning-Modellen

reasoning.summary

string

Mögliche Werte: `auto`, `concise`, `detailed`

response_format

object

Konfiguration des Antwortformats

route

object

Beliebiger Typ

seed

integer

Zufälliger Seed für deterministische Ausgaben

service_tier

`auto`, `default`, `flex`, `priority`, `scale`

Die Service-Stufe, die für die Verarbeitung dieser Anfrage verwendet werden soll.

session_id

string

Eine eindeutige Kennung zum Gruppieren zusammengehöriger Anfragen (z. B. einer Unterhaltung oder eines Agent-Workflows) für die Observability. Wenn sie sowohl im Anfrage-Body als auch im x-session-id-Header angegeben wird, hat der Wert im Body Vorrang. Maximal 256 Zeichen.

stop

string | string[] | object

Stoppsequenzen (bis zu 4)

stop_server_tools_when

object[]

Stoppbedingungen für die Server-Tool-Agent-Schleife. Jede ausgelöste Bedingung beendet die Schleife (ODER-Logik). Wenn gesetzt, überschreibt dies `max_tool_calls`.

stream

boolean

Standard:"false"

Wird auf dem Comfy Router berücksichtigt, wenn stream-direct für dieses Modell aktiviert ist; die Antwort ist dann OpenRouters eigener `text/event-stream` aus Chat-Completion-Chunks, mit `usage` (einschließlich `cost`) im letzten Chunk. Andernfalls wird der Wert auf false gesetzt. Bei POST /proxy/openrouter/api/v1/chat/completions wird die Anfrage mit einem 400 abgelehnt.

stream_options

object

Optionen für die Streaming-Konfiguration

stream_options.include_usage

boolean

Veraltet: Dieses Feld hat keine Wirkung. Vollständige Nutzungsdetails sind immer enthalten.

temperature

number

Sampling-Temperatur (0-2)Format: `double`

tool_choice

`none` | `auto` | `required` | object

Konfiguration der Werkzeugauswahl

tools

object[]

Verfügbare Werkzeuge für Function Calling

top_logprobs

integer

Anzahl der zurückzugebenden Top-Log-Wahrscheinlichkeiten (0-20)

top_p

number

Nucleus-Sampling-Parameter (0-1)Format: `double`

trace

object

Metadaten für Observability und Tracing. Bekannte Schlüssel (trace_id, trace_name, span_name, generation_name, parent_span_id) werden besonders behandelt. Zusätzliche Schlüssel werden als benutzerdefinierte Metadaten an die konfigurierten Broadcast-Ziele weitergegeben.

trace.generation_name

string

trace.parent_span_id

string

trace.span_name

string

trace.trace_id

string

trace.trace_name

string

user

string

Eindeutige Benutzerkennung

Generiert aus dem Schema, das Router unter `GET /v2/models/openrouter/chat-completions/openapi.json` bereitstellt: demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

choices

object[]

erforderlich

Liste der Completion-Auswahlmöglichkeiten

choices[].finish_reason

string

erforderlich

Mögliche Werte: `tool_calls`, `stop`, `length`, `content_filter`, `error`

choices[].index

integer

erforderlich

Index der Auswahl

choices[].logprobs

object

Log-Wahrscheinlichkeiten für die Completion

choices[].logprobs.content

object[]

erforderlich

Log-Wahrscheinlichkeiten für Inhalts-Token

choices[].logprobs.content[].bytes

integer[]

erforderlich

UTF-8-Bytes des Tokens

choices[].logprobs.content[].logprob

number

erforderlich

Log-Wahrscheinlichkeit des TokensFormat: `double`

choices[].logprobs.content[].token

string

erforderlich

Das Token

choices[].logprobs.content[].top_logprobs

object[]

erforderlich

Alternative Top-Token mit Wahrscheinlichkeiten

choices[].logprobs.content[].top_logprobs[].bytes

integer[]

erforderlich

choices[].logprobs.content[].top_logprobs[].logprob

number

erforderlich

Format: `double`

choices[].logprobs.content[].top_logprobs[].token

string

erforderlich

choices[].logprobs.refusal

object[]

Log-Wahrscheinlichkeiten für Ablehnungs-Token

choices[].logprobs.refusal[].bytes

integer[]

erforderlich

UTF-8-Bytes des Tokens

choices[].logprobs.refusal[].logprob

number

erforderlich

Log-Wahrscheinlichkeit des TokensFormat: `double`

choices[].logprobs.refusal[].token

string

erforderlich

Das Token

choices[].logprobs.refusal[].top_logprobs

object[]

erforderlich

Alternative Top-Token mit Wahrscheinlichkeiten

choices[].logprobs.refusal[].top_logprobs[].bytes

integer[]

erforderlich

choices[].logprobs.refusal[].top_logprobs[].logprob

number

erforderlich

Format: `double`

choices[].logprobs.refusal[].top_logprobs[].token

string

erforderlich

choices[].message

object

erforderlich

Assistenten-Nachricht für Anfragen und Antworten

choices[].message.audio

object

Audio-Ausgabedaten oder Referenz

choices[].message.audio.data

string

Base64-kodierte Audiodaten

choices[].message.audio.expires_at

integer

Zeitstempel für den Ablauf der Audioausgabe

choices[].message.audio.id

string

Bezeichner der Audioausgabe

choices[].message.audio.transcript

string

Audio-Transkript

choices[].message.content

string | object[] | object

Inhalt der Assistenten-Nachricht

choices[].message.images

object[]

Generierte Bilder aus Bildgenerierungsmodellen

choices[].message.images[].image_url

object

erforderlich

choices[].message.images[].image_url.url

string

erforderlich

URL oder Base64-kodierte Daten des generierten Bildes

choices[].message.name

string

Optionaler Name für den Assistenten

choices[].message.reasoning

string

Reasoning-Ausgabe

choices[].message.reasoning_details

object[]

Reasoning-Details für Modelle mit erweitertem Denken

choices[].message.refusal

string

Ablehnungsnachricht, wenn der Inhalt abgelehnt wurde

choices[].message.tool_calls

object[]

Vom Assistenten durchgeführte Werkzeugaufrufe

choices[].message.tool_calls[].function

object

erforderlich

choices[].message.tool_calls[].function.arguments

string

erforderlich

Funktionsargumente als JSON-String

choices[].message.tool_calls[].function.name

string

erforderlich

Name der aufzurufenden Funktion

choices[].message.tool_calls[].id

string

erforderlich

Bezeichner des Werkzeugaufrufs

choices[].message.tool_calls[].type

string

erforderlich

Mögliche Werte: `function`

created

integer

erforderlich

Unix-Zeitstempel der Erstellung

id

string

erforderlich

Eindeutiger Bezeichner der Completion

model

string

erforderlich

Für die Completion verwendetes Modell

object

string

erforderlich

Mögliche Werte: `chat.completion`

openrouter_metadata

object

openrouter_metadata.attempt

integer

erforderlich

openrouter_metadata.attempts

object[]

openrouter_metadata.attempts[].model

string

erforderlich

openrouter_metadata.attempts[].provider

string

erforderlich

openrouter_metadata.attempts[].status

integer

erforderlich

openrouter_metadata.endpoints

object

erforderlich

openrouter_metadata.endpoints.available

object[]

erforderlich

openrouter_metadata.endpoints.available[].model

string

erforderlich

openrouter_metadata.endpoints.available[].provider

string

erforderlich

openrouter_metadata.endpoints.available[].selected

boolean

erforderlich

openrouter_metadata.endpoints.total

integer

erforderlich

openrouter_metadata.is_byok

boolean

erforderlich

openrouter_metadata.params

object

openrouter_metadata.params.quality_floor

number

Format: `double`

openrouter_metadata.params.throughput_floor

number

Format: `double`

openrouter_metadata.params.version_group

string

openrouter_metadata.pipeline

object[]

openrouter_metadata.pipeline[].cost_usd

number

Format: `double`

openrouter_metadata.pipeline[].data

object

openrouter_metadata.pipeline[].guardrail_id

string

openrouter_metadata.pipeline[].guardrail_scope

string

openrouter_metadata.pipeline[].name

string

erforderlich

openrouter_metadata.pipeline[].summary

string

openrouter_metadata.pipeline[].type

string

erforderlich

Kategorische Art einer Pipeline-Stufe. Mehrere Plugins können denselben Typ haben (z. B. geben alle Plugins auf Guardrail-Ebene `guardrail` aus); das Feld `name` unterscheidet, welches Plugin ihn ausgegeben hat.Mögliche Werte: `guardrail`, `plugin`, `server_tools`, `response_healing`, `context_compression`

openrouter_metadata.region

string

erforderlich

openrouter_metadata.requested

string

erforderlich

openrouter_metadata.strategy

string

erforderlich

Mögliche Werte: `direct`, `auto`, `free`, `latest`, `alias`, `fallback`, `pareto`, `bodybuilder`, `fusion`

openrouter_metadata.summary

string

erforderlich

service_tier

string

Die Dienststufe, die der vorgelagerte Anbieter für diese Anfrage verwendet

system_fingerprint

string

erforderlich

System-Fingerabdruck

usage

object

Token-Nutzungsstatistik

usage.completion_tokens

integer

erforderlich

Anzahl der Tokens in der Completion

usage.completion_tokens_details

object

Detaillierte Token-Nutzung der Completion

usage.cost

number

Kosten der CompletionFormat: `double`

usage.cost_details

object

Aufschlüsselung der vorgelagerten Inferenzkosten

usage.cost_details.upstream_inference_completions_cost

number

erforderlich

Format: `double`

usage.cost_details.upstream_inference_cost

number

Format: `double`

usage.cost_details.upstream_inference_prompt_cost

number

erforderlich

Format: `double`

usage.is_byok

boolean

Gibt an, ob eine Anfrage mit einer Bring Your Own Key-Konfiguration gestellt wurde

usage.prompt_tokens

integer

erforderlich

Anzahl der Tokens im Prompt

usage.prompt_tokens_details

object

Detaillierte Token-Nutzung des Prompts

usage.total_tokens

integer

erforderlich

Gesamtzahl der Tokens

## Beispiele

### Ausgaben
    
    
    {
      "choices": [
        {
          "finish_reason": "stop",
          "index": 0,
          "message": {
            "content": "ok"
          }
        }
      ],
      "created": 1750000000,
      "id": "gen-0000000000-examplecompletion",
      "model": "anthropic/claude-sonnet-4.5",
      "object": "chat.completion",
      "system_fingerprint": null,
      "usage": {
        "completion_tokens": 128,
        "cost": 0.00123,
        "prompt_tokens": 42,
        "total_tokens": 170
      }
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/openrouter/chat-completions/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/openrouter/chat-completions/code)

[o3](https://docs.comfy.org/de/development/comfy-router/models/openai/o3/code)[Bilder](https://docs.comfy.org/de/development/comfy-router/models/openrouter/images/code)
