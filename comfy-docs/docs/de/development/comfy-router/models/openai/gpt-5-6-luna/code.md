---
url: https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-5-6-luna/code/
title: GPT 5.6 Luna mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:12.754650+00:00
---

# GPT 5.6 Luna mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-5-6-luna/code/

## Auf dieser Seite

Nach oben

  * Schnellstart
  * Schema
    * Eingaben
    * Ausgaben
  * Beispiele
    * Eingaben
    * Ausgaben
  * Bevor Sie live gehen



OpenAI

# GPT 5.6 Luna mit Comfy Router verwenden

Seite kopierenSeite kopieren

openai/gpt-5.6-luna über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `openai/gpt-5.6-luna`, bereitgestellt von Comfy Router von OpenAI. **Eingabe:** Text, Bild · **Ausgabe:** Text

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `openai/gpt-5.6-luna` **Endpunkt:** `POST https://api.comfy.org/v2/models/openai/gpt-5.6-luna`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "openai/gpt-5.6-luna",
            {
                "input": "Reply with the single word: ok",
                "max_output_tokens": 1024,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("openai/gpt-5.6-luna", {
      input: "Reply with the single word: ok",
      max_output_tokens: 1024,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/openai/gpt-5.6-luna \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"max_output_tokens\": 1024}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/openai/gpt-5.6-luna/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "openai/gpt-5.6-luna",
                {
                    "input": "Reply with the single word: ok",
                    "max_output_tokens": 1024,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei jeweils die Retry-After-Zeit ab, die der Server nennt.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("openai/gpt-5.6-luna", {
      input: "Reply with the single word: ok",
      max_output_tokens: 1024,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei jeweils die Retry-After-Zeit ab, die der Server nennt.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/openai/gpt-5.6-luna/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"max_output_tokens\": 1024}"
    
    # 2. Fragen Sie ab, bis der Status COMPLETED ist, und warten Sie dabei jeweils die Retry-After-Sekunden ab, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/openai/gpt-5.6-luna/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/openai/gpt-5.6-luna/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

include

string[]

Zusätzliche Ausgabedaten, die in die Antwort des Modells aufgenommen werden sollen.

input

string | object[]

erforderlich

Text-, Bild- oder Dateieingaben für das Modell, die zur Generierung einer Antwort verwendet werden. Das einzige Feld dieses Vertrags, das Router nicht bereitstellen kann, und der einzige Eintrag in `required` unten.

instructions

string

Fügt eine System- (oder Entwickler-)Nachricht als erstes Element in den Kontext des Modells ein.

max_output_tokens

integer

Eine Obergrenze für die Anzahl der für eine Antwort generierten Tokens, einschließlich sichtbarer Ausgabe-Tokens und Reasoning-Tokens. Bei einer Reasoning-ID wird diese Obergrenze mit den ausgeblendeten Reasoning-Tokens geteilt, sodass ein kleiner Wert das gesamte Budget verbrauchen kann, bevor sichtbarer Text entsteht: Deshalb senden die Reasoning-Smoke-Fälle 1024, während die Chat-Fälle 16 senden.Bereich: `1` bis `…`

model

string

OpenAI-Modellkennung. Auf Comfy Router ist dieses Feld OPTIONAL, und Router füllt es aus dem Pfadsegment `{model}`; ein explizites `null` wird auf dieselbe Weise ersetzt. Das Senden eines Werts, der nicht zum Pfad passt, wird abgelehnt.

parallel_tool_calls

boolean

Ob dem Modell erlaubt werden soll, Werkzeugaufrufe parallel auszuführen.

previous_response_id

string

Die ID einer vorherigen Antwort für Multi-Turn-Konversationen.

reasoning

object

NUR REASONING-TIER. Konfiguration für Reasoning-Modelle, z. B. `{"effort": "medium"}`. Wird unverändert weitergegeben; siehe den Reasoning-Leitfaden von OpenAI für die akzeptierten Schlüssel. Eine Chat-Tier-ID ignoriert sie.

store

boolean

Ob OpenAI die generierte Antwort für den späteren Abruf speichert.

stream

boolean

Wird deklariert, damit ein Aufrufer, der es sendet, nicht abgelehnt wird, ist auf dieser Oberfläche jedoch INERT: Router SETZT es vor dem Dispatch auf `false`, weil er die Antwort des Anbieters erfasst, statt einen `text/event-stream` weiterzuleiten. Diesen kann er nicht dekodieren, sodass eine gestreamte Generierung von OpenAI abgerechnet, aber von niemandem gemessen würde. Keine Comfy-Oberfläche stellt den Stream bereit: Der v1-Ingress `POST /proxy/openai/v1/responses` lehnt `stream: true` mit einem 400 ab und leitet die Anfrage nie an den Upstream weiter. Lassen Sie das Feld daher weg oder senden Sie auf beiden Oberflächen `false`, und lesen Sie die abgeschlossene Antwort als einen JSON-Body.

temperature

number

Sampling-Temperatur. NUR CHAT-TIER: Die Reasoning-IDs der o-Serie (`o1`, `o1-pro`, `o3`, `o4-mini`) lehnen diesen Parameter bei OpenAI ab. Router lehnt ihn für sie nicht ab: Siehe die Anmerkung dieser Komponente dazu, warum beide Tiers ein Schema teilen. Ein Reasoning-Aufruf, der ihn sendet, wird daher mit OpenAIs eigenem Fehler beantwortet.Bereich: `0` bis `2`

text

object

Konfiguration des Ausgabeformats, z. B. `{"format": {"type": "json_schema", ...}}` für Structured Outputs. Wird unverändert weitergegeben.

tool_choice

string | object

Wie das Modell auswählen soll, welches Werkzeug verwendet wird. Entweder ein String-Modus oder ein Objekt, das ein Werkzeug benennt.

tools

object[]

Werkzeugdefinitionen, die das Modell aufrufen darf. Router schränkt die Werkzeugtaxonomie nicht ein; siehe die Responses-API-Referenz von OpenAI für die akzeptierten Formen.

top_p

number

Nucleus-Sampling-Grenzwert. NUR CHAT-TIER, zu denselben Bedingungen wie bei `temperature`.Bereich: `0` bis `1`

truncation

string

Trunkierungsstrategie, wenn der Kontext das Fenster des Modells überschreitet. Das Enum WIRD hier durchgesetzt, anders als bei den drei Vokabularen oben, weil diese beiden Werte die vollständige Menge sind, die OpenAI dokumentiert, und diese nicht gewachsen ist. Ein explizites `null` wird weiterhin akzeptiert, zu denselben Bedingungen wie bei den Feldern darüber.Mögliche Werte: `auto`, `disabled`

usage

object

Token-Nutzungs-Envelope. In diesem Vertrag vorhanden, weil die v1-Operation ihn im Request-Body deklariert; OpenAI füllt ihn in der RESPONSE, sodass ein Aufrufer keinen Grund hat, ihn zu senden.

Generiert aus dem Schema, das Router unter `GET /v2/models/openai/gpt-5.6-luna/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

instructions

string

Fügt eine System- (oder Entwickler-)Nachricht als erstes Element in den Kontext des Modells ein.Wenn Sie dies zusammen mit `previous_response_id` verwenden, werden die Anweisungen aus einer vorherigen Antwort nicht in die nächste Antwort übernommen. So können Sie System- (oder Entwickler-)Nachrichten in neuen Antworten einfach austauschen.

max_output_tokens

integer

Eine Obergrenze für die Anzahl der Token, die für eine Antwort generiert werden können, einschließlich sichtbarer Ausgabe-Token und [Reasoning-Token](https://platform.openai.com/docs/guides/reasoning).

model

string

Das Modell, das zum Generieren der Antwort verwendet wird

temperature

number

Standard:"1"

Steuert die Zufälligkeit der AntwortBereich: `0` bis `2`

top_p

number

Standard:"1"

Steuert die Vielfalt der Antwort über Nucleus-SamplingBereich: `0` bis `1`

truncation

string

Standard:"\"disabled\""

Die Trunkierungsstrategie, die für die Modellantwort verwendet werden soll.

  * `auto`: Wenn der Kontext dieser Antwort und vorheriger Antworten die Kontextfenstergröße des Modells überschreitet, schneidet das Modell die Antwort ab, damit sie in das Kontextfenster passt, indem es Eingabeelemente in der Mitte der Konversation entfernt.
  * `disabled` (Standard): Wenn eine Modellantwort die Kontextfenstergröße für ein Modell überschreitet, schlägt die Anfrage mit einem 400-Fehler fehl. Mögliche Werte: `auto`, `disabled`



previous_response_id

string

Die eindeutige ID der vorherigen Antwort an das Modell. Verwenden Sie diese, um Mehrrunden-Konversationen zu erstellen. Erfahren Sie mehr über [Konversationsstatus](https://platform.openai.com/docs/guides/conversation-state).

reasoning

object

**Nur Modelle der o-Serie** Konfigurationsoptionen für [Reasoning-Modelle](https://platform.openai.com/docs/guides/reasoning).

reasoning.context

string

Steuert, welche Reasoning-Elemente in späteren Runden wieder an das Modell ausgegeben werden, z. B. `auto`, `current_turn` oder `all_turns`.

reasoning.effort

string

Standard:"\"medium\""

**Nur Modelle der o-Serie** Begrenzt den Aufwand für das Reasoning bei [Reasoning-Modellen](https://platform.openai.com/docs/guides/reasoning). Derzeit unterstützte Werte sind `low`, `medium` und `high`. Ein geringerer Reasoning-Aufwand kann zu schnelleren Antworten und weniger Token führen, die in einer Antwort für das Reasoning verbraucht werden.Mögliche Werte: `low`, `medium`, `high`

reasoning.generate_summary

string

**Veraltet:** Verwenden Sie stattdessen `summary`.Eine Zusammenfassung der vom Modell durchgeführten Reasoning-Schritte. Dies kann beim Debuggen und beim Verständnis des Reasoning-Prozesses des Modells hilfreich sein. Einer der Werte `auto`, `concise` oder `detailed`.Mögliche Werte: `auto`, `concise`, `detailed`

reasoning.mode

string

Der für die Antwort verwendete Reasoning-Modus.

reasoning.summary

string

Eine Zusammenfassung der vom Modell durchgeführten Reasoning-Schritte. Dies kann beim Debuggen und beim Verständnis des Reasoning-Prozesses des Modells hilfreich sein. Einer der Werte `auto`, `concise` oder `detailed`.Mögliche Werte: `auto`, `concise`, `detailed`

text

object

text.format

object

Ein Objekt, das das Format angibt, das das Modell ausgeben muss.Das Konfigurieren von `{ "type": "json_schema" }` aktiviert Structured Outputs, wodurch sichergestellt wird, dass das Modell dem von Ihnen bereitgestellten JSON-Schema entspricht. Mehr erfahren Sie im [Leitfaden zu Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs).Das Standardformat ist `{ "type": "text" }` ohne zusätzliche Optionen.**Nicht empfohlen für gpt-4o und neuere Modelle:** Wenn Sie `{ "type": "json_object" }` festlegen, wird der ältere JSON-Modus aktiviert, der sicherstellt, dass die vom Modell generierte Nachricht gültiges JSON ist. Die Verwendung von `json_schema` wird für Modelle bevorzugt, die dies unterstützen.

text.verbosity

string

Begrenzt die Ausführlichkeit der Antwort des Modells. Einer der Werte `low`, `medium` oder `high`.

tool_choice

`none`, `auto`, `required` | object

Wie das Modell auswählen soll, welches Werkzeug (oder welche Werkzeuge) beim Generieren einer Antwort verwendet werden soll. Im Parameter `tools` erfahren Sie, wie Sie die Werkzeuge angeben, die das Modell aufrufen kann.

tools

object[]

background

boolean

Gibt an, ob die Modellantwort im Hintergrund ausgeführt wird.

billing

object

Abrechnungsinformationen für die Antwort.

billing.payer

string

Die für die Zahlung der Antwort verantwortliche Partei.

completed_at

number

Unix-Zeitstempel (in Sekunden), wann diese Antwort abgeschlossen wurde. Nur vorhanden, wenn der Status `completed` ist.

created_at

number

Unix-Zeitstempel (in Sekunden), wann diese Antwort erstellt wurde.

error

object

Ein Fehlerobjekt, das zurückgegeben wird, wenn das Modell keine Antwort generieren kann.

error.code

string

erforderlich

Der Fehlercode für die Antwort.Mögliche Werte: `server_error`, `rate_limit_exceeded`, `invalid_prompt`, `vector_store_timeout`, `invalid_image`, `invalid_image_format`, `invalid_base64_image`, `invalid_image_url`, `image_too_large`, `image_too_small`, `image_parse_error`, `image_content_policy_violation`, `invalid_image_mode`, `image_file_too_large`, `unsupported_image_media_type`, `empty_image_file`, `failed_to_download_image`, `image_file_not_found`

error.message

string

erforderlich

Eine für Menschen lesbare Beschreibung des Fehlers.

frequency_penalty

number

Bestraft neue Tokens anhand ihrer bisherigen Häufigkeit im Text.

id

string

Eindeutige Kennung für diese Response.

incomplete_details

object

Details dazu, warum die Response unvollständig ist.

incomplete_details.reason

string

Der Grund, warum die Response unvollständig ist.Mögliche Werte: `max_output_tokens`, `content_filter`

max_tool_calls

integer

Die maximale Gesamtzahl an Aufrufen integrierter Werkzeuge, die in einer Response verarbeitet werden können.

metadata

object

Satz von Schlüssel-Wert-Paaren, die an die Response angehängt werden können.

moderation

object

Moderationsergebnisse für Eingabe und Ausgabe der Response, sofern moderierte Completions angefordert wurden.

object

string

Der Objekttyp dieser Ressource: immer auf `response` gesetzt.Mögliche Werte: `response`

output

object[]

Ein Array von Inhalts-Elementen, die vom Modell generiert wurden.

  * Länge und Reihenfolge der Elemente im `output`-Array hängen von der Antwort des Modells ab.
  * Statt auf das erste Element im `output`-Array zuzugreifen und anzunehmen, es sei eine `assistant`-Nachricht mit dem vom Modell generierten Inhalt, sollten Sie die Eigenschaft `output_text` verwenden, sofern sie in den SDKs unterstützt wird.



output_text

string

Eine reine SDK-Komforteigenschaft, die die aggregierte Textausgabe aller `output_text`-Elemente im `output`-Array enthält, sofern vorhanden. Unterstützt in den Python- und JavaScript-SDKs.

parallel_tool_calls

boolean

Standard:"true"

Ob dem Modell erlaubt werden soll, Werkzeugaufrufe parallel auszuführen.

presence_penalty

number

Bestraft neue Tokens danach, ob sie bereits im bisherigen Text vorkommen.

prompt_cache_key

string

Wird von OpenAI verwendet, um Responses für ähnliche Anfragen zu cachen und die Cache-Trefferrate zu optimieren. Ersetzt das Feld `user`.

prompt_cache_retention

string

Die Aufbewahrungsrichtlinie für den Prompt-Cache, z. B. `in_memory` oder `24h`.

safety_identifier

string

Eine stabile Kennung, mit der Benutzer Ihrer Anwendung erkannt werden können, die möglicherweise gegen die Nutzungsrichtlinien von OpenAI verstoßen.

service_tier

string

Die Verarbeitungsstufe, die zur Bedienung der Anfrage verwendet wird, z. B. `auto`, `default`, `flex`, `scale` oder `priority`.

status

string

Der Status der Response-Generierung. Einer von `completed`, `failed`, `in_progress`, `cancelled`, `queued` oder `incomplete`.Mögliche Werte: `completed`, `failed`, `in_progress`, `cancelled`, `queued`, `incomplete`

store

boolean

Ob die Response für den späteren Abruf über die API gespeichert wird.

tool_usage

object

Token- und Anfragenutzung, aufgeschlüsselt nach integriertem Werkzeug.

tool_usage.image_gen

object

Tokennutzung des Bildgenerierungs-Werkzeugs.

tool_usage.image_gen.input_tokens

integer

tool_usage.image_gen.input_tokens_details

object

tool_usage.image_gen.input_tokens_details.image_tokens

integer

tool_usage.image_gen.input_tokens_details.text_tokens

integer

tool_usage.image_gen.output_tokens

integer

tool_usage.image_gen.output_tokens_details

object

tool_usage.image_gen.output_tokens_details.image_tokens

integer

tool_usage.image_gen.output_tokens_details.text_tokens

integer

tool_usage.image_gen.total_tokens

integer

tool_usage.web_search

object

Nutzung des Websuche-Werkzeugs.

tool_usage.web_search.num_requests

integer

top_logprobs

integer

Die maximale Anzahl der wahrscheinlichsten Tokens, die an jeder Token-Position zurückgegeben werden, jeweils mit der zugehörigen Log-Wahrscheinlichkeit.

usage

object

Stellt Details zur Tokennutzung dar, einschließlich Eingabe-Tokens, Ausgabe-Tokens, einer Aufschlüsselung der Ausgabe-Tokens und der insgesamt verwendeten Tokens.

usage.input_tokens

integer

erforderlich

Die Anzahl der Eingabe-Tokens.

usage.input_tokens_details

object

erforderlich

Eine detaillierte Aufschlüsselung der Eingabe-Tokens.

usage.input_tokens_details.cache_write_tokens

integer

Die Anzahl der Eingabe-Tokens, die in den Cache geschrieben wurden.

usage.input_tokens_details.cache_write_tokens_details

object

Die Cache-Schreibvorgänge, aufgeteilt nach der Lebensdauer des Caches. Die beiden Werte summieren sich zu `cache_write_tokens`.

usage.input_tokens_details.cache_write_tokens_details.ttl_12h_tokens

integer

Die Anzahl der Eingabe-Token, die mit einer Lebensdauer von 12 Stunden in den Cache geschrieben wurden.

usage.input_tokens_details.cache_write_tokens_details.ttl_30m_tokens

integer

Die Anzahl der Eingabe-Token, die mit einer Lebensdauer von 30 Minuten in den Cache geschrieben wurden.

usage.input_tokens_details.cached_tokens

integer

erforderlich

Die Anzahl der Token, die aus dem Cache abgerufen wurden. [Mehr zum Prompt-Caching](https://platform.openai.com/docs/guides/prompt-caching).

usage.output_tokens

integer

erforderlich

Die Anzahl der Ausgabe-Token.

usage.output_tokens_details

object

erforderlich

Eine detaillierte Aufschlüsselung der Ausgabe-Token.

usage.output_tokens_details.reasoning_tokens

integer

erforderlich

Die Anzahl der Reasoning-Token.

usage.total_tokens

integer

erforderlich

Die Gesamtzahl der verwendeten Token.

user

string

Veralteter Bezeichner für den Endbenutzer. Ersetzt durch `safety_identifier` und `prompt_cache_key`.

## Beispiele

### Eingaben
    
    
    {
      "input": "Reply with the single word: ok",
      "max_output_tokens": 1024
    }
    

### Ausgaben
    
    
    {
      "completed_at": 1767225601,
      "created_at": 1767225600,
      "id": "resp_0a1b2c3d4e5f6a7b8c9d0e1f",
      "object": "response",
      "output": [
        {
          "content": [
            {
              "annotations": [],
              "text": "ok",
              "type": "output_text"
            }
          ],
          "id": "msg_0a1b2c3d4e5f6a7b8c9d0e1f",
          "role": "assistant",
          "status": "completed",
          "type": "message"
        }
      ],
      "output_text": "ok",
      "status": "completed",
      "usage": {
        "input_tokens": 14,
        "input_tokens_details": {
          "cached_tokens": 0
        },
        "output_tokens": 2,
        "output_tokens_details": {
          "reasoning_tokens": 0
        },
        "total_tokens": 16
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/openai/gpt-5-6-luna/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/openai/gpt-5-6-luna/code)

[GPT 5.5](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-5-5/code)[GPT 5.6 Sol](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-5-6-sol/code)
