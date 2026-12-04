---
url: https://docs.comfy.org/de/development/comfy-router/models/openrouter/images/code/
title: Bilder mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:14.900388+00:00
---

# Bilder mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/openrouter/images/code/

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

# Bilder mit Comfy Router verwenden

Seite kopierenSeite kopieren

openrouter/images über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `openrouter/images`, bereitgestellt von Comfy Router aus Openrouter. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Anfrage einrichten

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Führen Sie für Python `pip install comfy-sdk` aus. Führen Sie für TypeScript `npm install @comfyorg/sdk` aus. cURL verwendet reines HTTP. **Modell-ID:** `openrouter/images` **Endpunkt:** `POST https://api.comfy.org/v2/models/openrouter/images`

Für dieses Modell gibt es kein ausführbares Anfragebeispiel. Stellen Sie den Body anhand der untenstehenden Eingabedokumentation zusammen und verwenden Sie ihn dann mit dem [Router-Schnellstart](https://docs.comfy.org/de/development/comfy-router/quickstart).

## Schema

### Eingaben

aspect_ratio

string

Seitenverhältnis der Ausgabe

background

string

Hintergrundmodus

input_references

object[]

Referenzbilder für die Bild-zu-Bild-Generierung, als Data-URLs oder HTTP(S)-URLs

input_references[].image_url

object

erforderlich

input_references[].image_url.detail

string

Detailstufe des Bildes für Vision-ModelleMögliche Werte: `auto`, `low`, `high`

input_references[].image_url.url

string

erforderlich

URL des Bildes (data: URLs werden unterstützt)

input_references[].type

string

erforderlich

Typ des Inhaltsteils, immer image_url

model

string

Das zu verwendende Bildgenerierungsmodell, als OpenRouter-Modell-ID wie `microsoft/mai-image-2.6` oder `microsoft/mai-image-2.6-flash`.

n

integer

Anzahl der zu generierenden Bilder

output_compression

integer

Komprimierungsstufe für die Ausgabe als webp/jpeg

output_format

string

Ausgabeformat des Bildes

prompt

string

erforderlich

Textbeschreibung des gewünschten Bildes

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

  * allow: (Standard) Anbieter zulassen, die Benutzerdaten nicht flüchtig speichern und möglicherweise damit trainieren
  * deny: Nur Anbieter verwenden, die keine Benutzerdaten erfassen.



provider.enforce_distillable_text

boolean

Ob das Routing auf Modelle beschränkt werden soll, die Textdestillation erlauben. Bei true werden nur Modelle verwendet, bei denen der Autor die Destillation erlaubt hat.

provider.ignore

`AkashML`, `AI21`, `AionLabs`, `Alibaba`, `Ambient`, `Baidu`, `Amazon Bedrock`, `Amazon Nova`, `Anthropic`, `Arcee AI`, `AtlasCloud`, `Avian`, `Azure`, `BaseTen`, `BytePlus`, `Black Forest Labs`, `Cerebras`, `Chutes`, `Cirrascale`, `Clarifai`, `Cloudflare`, `Cohere`, `Crucible`, `Crusoe`, `DeepInfra`, `DeepSeek`, `DekaLLM`, `Featherless`, `Fireworks`, `Friendli`, `GMICloud`, `Google`, `Google AI Studio`, `Groq`, `Hyperbolic`, `Inception`, `Inceptron`, `InferenceNet`, `Ionstream`, `Infermatic`, `Io Net`, `Inflection`, `Liquid`, `Mara`, `Mancer 2`, `Minimax`, `ModelRun`, `Mistral`, `Modular`, `Moonshot AI`, `Morph`, `NCompass`, `Nebius`, `Nex AGI`, `NextBit`, `Novita`, `Nvidia`, `OpenAI`, `OpenInference`, `Parasail`, `Poolside`, `Perceptron`, `Perplexity`, `Phala`, `Recraft`, `Reka`, `Relace`, `SambaNova`, `Seed`, `SiliconFlow`, `Sourceful`, `StepFun`, `Stealth`, `StreamLake`, `Switchpoint`, `Together`, `Upstage`, `Venice`, `WandB`, `Xiaomi`, `xAI`, `Z.AI`, `FakeProvider` | string[]

Liste der Anbieter-Slugs, die ignoriert werden sollen. Wenn angegeben, wird diese Liste für diese Anfrage mit Ihren kontoweit ignorierten Anbietereinstellungen zusammengeführt.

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

Liste der Anbieter-Slugs, die erlaubt sein sollen. Wenn angegeben, wird diese Liste für diese Anfrage mit Ihren kontoweit erlaubten Anbietereinstellungen zusammengeführt.

provider.order

`AkashML`, `AI21`, `AionLabs`, `Alibaba`, `Ambient`, `Baidu`, `Amazon Bedrock`, `Amazon Nova`, `Anthropic`, `Arcee AI`, `AtlasCloud`, `Avian`, `Azure`, `BaseTen`, `BytePlus`, `Black Forest Labs`, `Cerebras`, `Chutes`, `Cirrascale`, `Clarifai`, `Cloudflare`, `Cohere`, `Crucible`, `Crusoe`, `DeepInfra`, `DeepSeek`, `DekaLLM`, `Featherless`, `Fireworks`, `Friendli`, `GMICloud`, `Google`, `Google AI Studio`, `Groq`, `Hyperbolic`, `Inception`, `Inceptron`, `InferenceNet`, `Ionstream`, `Infermatic`, `Io Net`, `Inflection`, `Liquid`, `Mara`, `Mancer 2`, `Minimax`, `ModelRun`, `Mistral`, `Modular`, `Moonshot AI`, `Morph`, `NCompass`, `Nebius`, `Nex AGI`, `NextBit`, `Novita`, `Nvidia`, `OpenAI`, `OpenInference`, `Parasail`, `Poolside`, `Perceptron`, `Perplexity`, `Phala`, `Recraft`, `Reka`, `Relace`, `SambaNova`, `Seed`, `SiliconFlow`, `Sourceful`, `StepFun`, `Stealth`, `StreamLake`, `Switchpoint`, `Together`, `Upstage`, `Venice`, `WandB`, `Xiaomi`, `xAI`, `Z.AI`, `FakeProvider` | string[]

Eine geordnete Liste von Anbieter-Slugs. Der Router versucht, den ersten Anbieter aus der Teilmenge dieser Liste zu verwenden, der Ihr angefordertes Modell unterstützt, und weicht auf den nächsten aus, falls dieser nicht verfügbar ist. Wenn keine Anbieter verfügbar sind, schlägt die Anfrage mit einer Fehlermeldung fehl.

provider.preferred_max_latency

number | object

Bevorzugte maximale Latenz (in Sekunden). Kann eine Zahl sein (gilt für p50) oder ein Objekt mit percentilspezifischen Grenzwerten. Endpunkte oberhalb des Schwellenwerts bzw. der Schwellenwerte können weiterhin verwendet werden, werden beim Routing jedoch nachrangig behandelt. Bei Verwendung von Fallback-Modellen kann dies dazu führen, dass ein Fallback-Modell anstelle des primären Modells verwendet wird, wenn es den Schwellenwert erfüllt.

provider.preferred_min_throughput

number | object

Bevorzugter minimaler Durchsatz (in Tokens pro Sekunde). Kann eine Zahl sein (gilt für p50) oder ein Objekt mit percentilspezifischen Grenzwerten. Endpunkte unterhalb des Schwellenwerts bzw. der Schwellenwerte können weiterhin verwendet werden, werden beim Routing jedoch nachrangig behandelt. Bei Verwendung von Fallback-Modellen kann dies dazu führen, dass ein Fallback-Modell anstelle des primären Modells verwendet wird, wenn es den Schwellenwert erfüllt.

provider.quantizations

`int4`, `int8`, `fp4`, `fp6`, `fp8`, `fp16`, `bf16`, `fp32`, `unknown`[]

Eine Liste von Quantisierungsstufen, nach denen die Anbieter gefiltert werden.

provider.require_parameters

boolean

Ob Anbieter so gefiltert werden, dass nur solche verbleiben, die die von Ihnen angegebenen Parameter unterstützen. Wenn diese Einstellung weggelassen oder auf false gesetzt wird, erhalten Anbieter nur die Parameter, die sie unterstützen, und ignorieren den Rest.

provider.sort

`price`, `throughput`, `latency`, `exacto` | object

Die Sortierstrategie für diese Anfrage, wenn „order“ nicht angegeben ist. Wenn sie festgelegt ist, wird keine Lastverteilung durchgeführt.

provider.zdr

boolean

Ob das Routing auf ausschließlich ZDR-Endpunkte (Zero Data Retention) beschränkt werden soll. Wenn true, werden nur Endpunkte verwendet, die Prompts nicht speichern.

quality

string

Voreinstellung für die Ausgabequalität

resolution

string

Voreinstellung für die Ausgabeauflösung

seed

integer

Seed für die deterministische Generierung

size

string

Ausgabebildgröße

stream

boolean

SSE-Streaming für Teilbilder aktivieren. Die Route `/proxy/` lehnt `stream: true` mit einem 400 ab. Comfy Router setzt den Wert auf false und bedient die Anfrage.

user

string

Stabile Endbenutzerkennung

Generiert aus dem Schema, das der Router unter `GET /v2/models/openrouter/images/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created

integer

Unix-Zeitstempel der Erstellung

data

object[]

Generierte Bilder

data[].b64_json

string

Base64-kodierte Bilddaten. Wenn die Antwort größer als 1,048,576 Bytes ist, liefert Comfy Router stattdessen `url`. Das Bild verbleibt hier, wenn die Antwort nicht größer als dieser Wert ist oder wenn das Hochladen in den Comfy-Speicher fehlschlägt.

data[].media_type

string

MIME-Typ des Bildes

data[].url

string

Eine von Comfy gehostete signierte URL des Bildes, die anstelle von `b64_json` angegeben wird, wenn die Antwort größer als 1,048,576 Bytes ist. Comfy Router fordert sie immer an; die Route `/proxy/` fordert sie nur an, wenn die Anfrage `Comfy-Asset-Format: url` sendet. Ein Workspace ohne Datenaufbewahrung erhält sie nie: Dessen Bilder verbleiben in `b64_json`. Die URL läuft 24 Stunden nach dem Aufruf ab.

usage

object

Nutzung der Bildgenerierung

usage.completion_tokens

integer

Generierte Tokens

usage.cost

number

Gesamtkosten der Anfrage in USDFormat: `double`

usage.prompt_tokens

integer

Für die Eingabe verwendete Tokens

usage.total_tokens

integer

Gesamtzahl der Tokens für die Anfrage

## Beispiele

### Ausgaben
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "media_type": "image/png",
          "url": "https://storage.googleapis.com/example-bucket/openrouter-images/example.png"
        }
      ],
      "usage": {
        "completion_tokens": 1024,
        "cost": 0.03,
        "prompt_tokens": 12,
        "total_tokens": 1036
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/openrouter/images/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/openrouter/images/code)

[Chat Completions](https://docs.comfy.org/de/development/comfy-router/models/openrouter/chat-completions/code)[Pika 2.5 Image To Video](https://docs.comfy.org/de/development/comfy-router/models/pika/pika-2-5-image-to-video/code)
