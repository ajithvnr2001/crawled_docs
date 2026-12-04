---
url: https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-5-6-terra/code/
title: GPT 5.6 Terra mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:12.541234+00:00
---

# GPT 5.6 Terra mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-5-6-terra/code/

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

# GPT 5.6 Terra mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie openai/gpt-5.6-terra über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `openai/gpt-5.6-terra`, bereitgestellt von Comfy Router von OpenAI. **Eingabe:** Text, Bild · **Ausgabe:** Text

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `openai/gpt-5.6-terra` **Endpunkt:** `POST https://api.comfy.org/v2/models/openai/gpt-5.6-terra`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "openai/gpt-5.6-terra",
            {
                "input": "Reply with the single word: ok",
                "max_output_tokens": 1024,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("openai/gpt-5.6-terra", {
      input: "Reply with the single word: ok",
      max_output_tokens: 1024,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/openai/gpt-5.6-terra \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"max_output_tokens\": 1024}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/openai/gpt-5.6-terra/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "openai/gpt-5.6-terra",
                {
                    "input": "Reply with the single word: ok",
                    "max_output_tokens": 1024,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("openai/gpt-5.6-terra", {
      input: "Reply with the single word: ok",
      max_output_tokens: 1024,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/openai/gpt-5.6-terra/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"max_output_tokens\": 1024}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei jeweils die in der Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/openai/gpt-5.6-terra/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/openai/gpt-5.6-terra/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

include

string[]

Zusätzliche Ausgabedaten, die in die Antwort des Modells aufgenommen werden sollen.

input

string | object[]

erforderlich

Text-, Bild- oder Dateieingaben für das Modell, aus denen eine Antwort generiert wird. Das einzige Feld dieses Vertrags, das Router nicht bereitstellen kann, und der einzige Eintrag in `required` unten.

instructions

string

Fügt eine System- (oder Developer-)Nachricht als erstes Element in den Kontext des Modells ein.

max_output_tokens

integer

Eine Obergrenze für die Anzahl der Token, die für eine Antwort generiert werden, einschließlich der sichtbaren Ausgabe-Token und der Reasoning-Token. Bei einer Reasoning-ID wird diese Obergrenze mit den ausgeblendeten Reasoning-Token geteilt, sodass ein kleiner Wert das gesamte Budget verbrauchen kann, bevor sichtbarer Text entsteht. Deshalb senden die Reasoning-Smoke-Tests 1024, während die Chat-Tests 16 senden.Bereich: `1` bis `…`

model

string

OpenAI-Modellkennung. Bei Comfy Router ist dieses Feld OPTIONAL und Router füllt es aus dem Pfadsegment `{model}`; ein explizites `null` wird auf dieselbe Weise ersetzt. Das Senden eines Werts, der nicht zum Pfad passt, wird abgelehnt.

parallel_tool_calls

boolean

Ob das Modell Werkzeugaufrufe parallel ausführen darf.

previous_response_id

string

Die ID einer vorherigen Antwort für Gespräche über mehrere Züge.

reasoning

object

NUR REASONING-TIER. Konfiguration für Reasoning-Modelle, z. B. `{"effort": "medium"}`. Wird unverändert weitergegeben; siehe OpenAIs Reasoning-Leitfaden für die akzeptierten Schlüssel. Eine ID der Chat-Stufe ignoriert sie.

store

boolean

Ob OpenAI die generierte Antwort für einen späteren Abruf speichert.

stream

boolean

Wird deklariert, damit ein Aufrufer, der es sendet, nicht abgelehnt wird, ist aber auf dieser Oberfläche WIRKUNGSLOS: Router SETZT es vor dem Dispatch auf `false`, weil es die Antwort des Anbieters erfasst, statt einen `text/event-stream` weiterzuleiten. Diesen kann es nicht dekodieren, sodass eine gestreamte Generierung von OpenAI in Rechnung gestellt und von niemandem gemessen würde. Keine Comfy-Oberfläche bedient den Stream: Der v1-Eingang `POST /proxy/openai/v1/responses` lehnt `stream: true` mit einem 400 ab und leitet die Anfrage nie an den Anbieter weiter. Lassen Sie das Feld daher auf beiden Oberflächen weg oder senden Sie `false` und lesen Sie die abgeschlossene Antwort als einen einzigen JSON-Body.

temperature

number

Sampling-Temperatur. NUR CHAT-TIER: Die Reasoning-IDs der o-Serie (`o1`, `o1-pro`, `o3`, `o4-mini`) lehnen diesen Parameter bei OpenAI ab. Router lehnt ihn für diese nicht ab (siehe den Hinweis dieser Komponente, warum beide Stufen ein Schema teilen), daher wird ein Reasoning-Aufruf, der ihn sendet, von OpenAIs eigenem Fehler beantwortet.Bereich: `0` bis `2`

text

object

Konfiguration des Ausgabeformats, z. B. `{"format": {"type": "json_schema", ...}}` für Structured Outputs. Wird unverändert weitergegeben.

tool_choice

string | object

Wie das Modell auswählen soll, welches Werkzeug es verwendet. Entweder ein String-Modus oder ein Objekt, das ein Werkzeug benennt.

tools

object[]

Werkzeugdefinitionen, die das Modell aufrufen darf. Router schränkt die Werkzeug-Taxonomie nicht ein; siehe OpenAIs Responses-API-Referenz für die akzeptierten Formen.

top_p

number

Grenzwert für Nucleus-Sampling. NUR CHAT-TIER, zu denselben Bedingungen wie `temperature`.Bereich: `0` bis `1`

truncation

string

Abschneidestrategie, wenn der Kontext das Fenster des Modells überschreitet. Das Enum WIRD hier erzwungen, anders als die drei Vokabulare oben, weil diese beiden Werte die vollständige Menge sind, die OpenAI dokumentiert, und sie nicht gewachsen ist. Ein explizites `null` wird weiterhin akzeptiert, zu denselben Bedingungen wie die Felder darüber.Mögliche Werte: `auto`, `disabled`

usage

object

Envelope der Token-Nutzung. In diesem Vertrag vorhanden, weil die v1-Operation ihn im Request-Body deklariert; OpenAI füllt ihn in der RESPONSE, sodass ein Aufrufer keinen Grund hat, ihn zu senden.

Generiert aus dem Schema, das Router unter `GET /v2/models/openai/gpt-5.6-terra/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

instructions

string

Fügt eine System- (oder Entwickler-)Nachricht als erstes Element in den Kontext des Modells ein.Bei Verwendung zusammen mit `previous_response_id` werden die Anweisungen aus einer vorherigen Antwort nicht in die nächste Antwort übernommen. So lassen sich System- (oder Entwickler-)Nachrichten in neuen Antworten einfach austauschen.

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

Die Kürzungsstrategie, die für die Modellantwort verwendet werden soll.

  * `auto`: Wenn der Kontext dieser Antwort und vorheriger Antworten die Größe des Kontextfensters des Modells überschreitet, kürzt das Modell die Antwort, um sie an das Kontextfenster anzupassen, indem es Eingabeelemente in der Mitte der Konversation entfernt.
  * `disabled` (Standard): Wenn eine Modellantwort die Größe des Kontextfensters für ein Modell überschreitet, schlägt die Anfrage mit einem 400-Fehler fehl. Mögliche Werte: `auto`, `disabled`



previous_response_id

string

Die eindeutige ID der vorherigen Antwort an das Modell. Verwenden Sie diese, um Konversationen mit mehreren Turns zu erstellen. Mehr erfahren über [Konversationsstatus](https://platform.openai.com/docs/guides/conversation-state).

reasoning

object

**Nur o-series-Modelle** Konfigurationsoptionen für [Reasoning-Modelle](https://platform.openai.com/docs/guides/reasoning).

reasoning.context

string

Steuert, welche Reasoning-Elemente dem Modell in späteren Runden zurückgegeben werden, z. B. `auto`, `current_turn` oder `all_turns`.

reasoning.effort

string

Standard:"\"medium\""

**Nur o-series-Modelle** Begrenzt den Aufwand für Reasoning bei [Reasoning-Modellen](https://platform.openai.com/docs/guides/reasoning). Derzeit unterstützte Werte sind `low`, `medium` und `high`. Eine Verringerung des Reasoning-Aufwands kann zu schnelleren Antworten und weniger Token führen, die für Reasoning in einer Antwort verwendet werden.Mögliche Werte: `low`, `medium`, `high`

reasoning.generate_summary

string

**Veraltet:** Verwenden Sie stattdessen `summary`.Eine Zusammenfassung des vom Modell durchgeführten Reasonings. Dies kann beim Debuggen und beim Verständnis des Reasoning-Prozesses des Modells nützlich sein. Einer von `auto`, `concise` oder `detailed`.Mögliche Werte: `auto`, `concise`, `detailed`

reasoning.mode

string

Der für die Antwort verwendete Reasoning-Modus.

reasoning.summary

string

Eine Zusammenfassung des vom Modell durchgeführten Reasonings. Dies kann beim Debuggen und beim Verständnis des Reasoning-Prozesses des Modells nützlich sein. Einer von `auto`, `concise` oder `detailed`.Mögliche Werte: `auto`, `concise`, `detailed`

text

object

text.format

object

Ein Objekt, das das Format angibt, das das Modell ausgeben muss.Durch Konfigurieren von `{ "type": "json_schema" }` werden Structured Outputs aktiviert, wodurch sichergestellt wird, dass das Modell Ihrem bereitgestellten JSON-Schema entspricht. Mehr erfahren im [Structured Outputs-Leitfaden](https://platform.openai.com/docs/guides/structured-outputs).Das Standardformat ist `{ "type": "text" }` ohne zusätzliche Optionen.**Nicht empfohlen für gpt-4o und neuere Modelle:** Wenn Sie `{ "type": "json_object" }` festlegen, wird der ältere JSON-Modus aktiviert, der sicherstellt, dass die vom Modell generierte Nachricht gültiges JSON ist. Die Verwendung von `json_schema` wird für Modelle bevorzugt, die dies unterstützen.

text.verbosity

string

Begrenzt die Ausführlichkeit der Antwort des Modells. Einer von `low`, `medium` oder `high`.

tool_choice

`none`, `auto`, `required` | object

Gibt an, wie das Modell auswählen soll, welches Werkzeug (oder welche Werkzeuge) bei der Generierung einer Antwort verwendet wird. Informationen zum Angeben der Werkzeuge, die das Modell aufrufen kann, finden Sie beim Parameter `tools`.

tools

object[]

background

boolean

Ob die Modellantwort im Hintergrund ausgeführt wird.

billing

object

Abrechnungsinformationen für die Antwort.

billing.payer

string

Die für die Bezahlung der Antwort verantwortliche Stelle.

completed_at

number

Unix-Zeitstempel (in Sekunden) dafür, wann diese Antwort abgeschlossen wurde. Nur vorhanden, wenn der Status `completed` lautet.

created_at

number

Unix-Zeitstempel (in Sekunden) dafür, wann diese Antwort erstellt wurde.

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

Bestraft neue Tokens basierend auf ihrer bisherigen Häufigkeit im Text.

id

string

Eindeutige Kennung für diese Antwort.

incomplete_details

object

Details dazu, warum die Antwort unvollständig ist.

incomplete_details.reason

string

Der Grund, warum die Antwort unvollständig ist.Mögliche Werte: `max_output_tokens`, `content_filter`

max_tool_calls

integer

Die maximale Gesamtzahl von Aufrufen integrierter Werkzeuge, die in einer Antwort verarbeitet werden können.

metadata

object

Satz von Schlüssel-Wert-Paaren, die an die Antwort angehängt werden können.

moderation

object

Moderationsergebnisse für Eingabe und Ausgabe der Antwort, wenn moderierte Completions angefordert wurden.

object

string

Der Objekttyp dieser Ressource. Immer auf `response` gesetzt.Mögliche Werte: `response`

output

object[]

Ein Array von Inhaltselementen, die vom Modell generiert wurden.

  * Die Länge und Reihenfolge der Elemente im `output`-Array hängt von der Antwort des Modells ab.
  * Anstatt auf das erste Element im `output`-Array zuzugreifen und anzunehmen, dass es sich um eine `assistant`-Nachricht mit dem vom Modell generierten Inhalt handelt, sollten Sie die `output_text`-Eigenschaft verwenden, wo sie in SDKs unterstützt wird.



output_text

string

Nur im SDK verfügbare Komfort-Eigenschaft, die die aggregierte Textausgabe aus allen `output_text`-Elementen im `output`-Array enthält, falls vorhanden. Unterstützt in den Python- und JavaScript-SDKs.

parallel_tool_calls

boolean

Standard:"true"

Ob dem Modell erlaubt werden soll, Werkzeugaufrufe parallel auszuführen.

presence_penalty

number

Bestraft neue Tokens basierend darauf, ob sie im bisherigen Text vorkommen.

prompt_cache_key

string

Wird von OpenAI verwendet, um Antworten für ähnliche Anfragen zu cachen, um die Cache-Trefferquote zu optimieren. Ersetzt das Feld `user`.

prompt_cache_retention

string

Die Aufbewahrungsrichtlinie für den Prompt-Cache, z. B. `in_memory` oder `24h`.

safety_identifier

string

Eine stabile Kennung, die hilft, Benutzer Ihrer Anwendung zu erkennen, die möglicherweise gegen die Nutzungsrichtlinien von OpenAI verstoßen.

service_tier

string

Die Verarbeitungsstufe, die zur Bedienung der Anfrage verwendet wird, z. B. `auto`, `default`, `flex`, `scale` oder `priority`.

status

string

Der Status der Antwortgenerierung. Einer von `completed`, `failed`, `in_progress`, `cancelled`, `queued` oder `incomplete`.Mögliche Werte: `completed`, `failed`, `in_progress`, `cancelled`, `queued`, `incomplete`

store

boolean

Ob die Antwort für den späteren Abruf über die API gespeichert wird.

tool_usage

object

Token- und Anfragenutzung, aufgeschlüsselt nach integriertem Werkzeug.

tool_usage.image_gen

object

Token-Nutzung des Bildgenerierungswerkzeugs.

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

Die maximale Anzahl der wahrscheinlichsten Tokens, die an jeder Tokenposition zurückgegeben werden, jeweils mit einer zugehörigen Log-Wahrscheinlichkeit.

usage

object

Stellt Details zur Token-Nutzung dar, einschließlich Eingabe-Tokens, Ausgabe-Tokens, einer Aufschlüsselung der Ausgabe-Tokens und der insgesamt verwendeten Tokens.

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

Die Cache-Schreibvorgänge, aufgeteilt nach der Lebensdauer des Caches. Die beiden Zählwerte summieren sich zu `cache_write_tokens`.

usage.input_tokens_details.cache_write_tokens_details.ttl_12h_tokens

integer

Die Anzahl der Eingabe-Tokens, die mit der 12-Stunden-Lebensdauer in den Cache geschrieben wurden.

usage.input_tokens_details.cache_write_tokens_details.ttl_30m_tokens

integer

Die Anzahl der Eingabe-Tokens, die mit der 30-Minuten-Lebensdauer in den Cache geschrieben wurden.

usage.input_tokens_details.cached_tokens

integer

erforderlich

Die Anzahl der Tokens, die aus dem Cache abgerufen wurden. [Mehr zum Prompt-Caching](https://platform.openai.com/docs/guides/prompt-caching).

usage.output_tokens

integer

erforderlich

Die Anzahl der Ausgabe-Tokens.

usage.output_tokens_details

object

erforderlich

Eine detaillierte Aufschlüsselung der Ausgabe-Tokens.

usage.output_tokens_details.reasoning_tokens

integer

erforderlich

Die Anzahl der Reasoning-Tokens.

usage.total_tokens

integer

erforderlich

Die Gesamtzahl der verwendeten Tokens.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/openai/gpt-5-6-terra/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/openai/gpt-5-6-terra/code)

[GPT 5.6 Sol](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-5-6-sol/code)[GPT 5 Mini](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-5-mini/code)
