---
url: https://docs.comfy.org/de/development/comfy-router/models/byteplus/seed-2-0-mini-260215/code/
title: Seed 2.0 Mini 260215 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:01.323629+00:00
---

# Seed 2.0 Mini 260215 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/byteplus/seed-2-0-mini-260215/code/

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



BytePlus

# Seed 2.0 Mini 260215 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie byteplus/seed-2-0-mini-260215 über Comfy Router auf: Endpoint, Anfrageform und die zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `byteplus/seed-2-0-mini-260215`, bereitgestellt von Comfy Router von BytePlus. **Eingabe:** Text, Bild · **Ausgabe:** Text

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `byteplus/seed-2-0-mini-260215` **Endpunkt:** `POST https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "byteplus/seed-2-0-mini-260215",
            {
                "input": "Reply with the single word: ok",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("byteplus/seed-2-0-mini-260215", {
      input: "Reply with the single word: ok",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "byteplus/seed-2-0-mini-260215",
                {
                    "input": "Reply with the single word: ok",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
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
    const handle = await comfy.models.submit("byteplus/seed-2-0-mini-260215", {
      input: "Reply with the single word: ok",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\"}"
    
    # 2. Pollen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/byteplus/seed-2-0-mini-260215/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

caching

object

Konfiguration des Kontext-Caches.

caching.prefix

boolean

Standard:"false"

Wenn `true` gesetzt ist, wird nur der öffentliche Präfix-Cache erstellt; das Modell antwortet nicht.

caching.type

string

Mögliche Werte: `enabled`, `disabled`

context_management

object

Strategien zur Kontextverwaltung (`clear_thinking`, `clear_tool_uses`), die angewendet werden, um das Kontextfenster überschaubar zu halten.

context_management.edits

object[]

Eine einzelne Strategie zur Kontextbearbeitung, unterschieden durch `type`.

expire_at

integer

Unix-Zeitstempel (Sekunden, UTC), zu dem die gespeicherte Antwort und der Cache ablaufen. Bereich (creation_time, creation_time + 604800]. Standard: creation_time + 259200 (3 Tage).

include

string[]

Zusätzliche Ausgabefelder, die einbezogen werden sollen. Derzeit unterstützt: `reasoning.encrypted_content` (verschlüsseltes und komprimiertes Reasoning für die manuelle Wiederverwendung über mehrere Turns).

input

string | object[]

erforderlich

Textinhalt oder Liste von Eingabeelementen, die dem Modell bereitgestellt werden.

instructions

string

System-/Entwicklernachricht, die als erste Anweisung vorangestellt wird. Nicht mit `caching` kompatibel: Wenn `caching.type` `enabled` ist, führt das Setzen von `instructions` zu einem Fehler.

max_output_tokens

integer

Maximale Ausgabetokens (Antwort + Gedankenkette).

max_tool_calls

integer

Bereich: `1` bis `10`

model

string

Modell-ID oder Endpoint-ID. Die Modellliste finden Sie unter <https://docs.byteplus.com/en/docs/ModelArk/1330310> und Endpoint-IDs unter <https://docs.byteplus.com/en/docs/ModelArk/1099522>. Ein direkter v1-Aufruf an POST /proxy/byteplus/api/v3/responses MUSS sie angeben; der Proxy lehnt jeden Wert außerhalb seiner eigenen Allowlist sowie einen ausgelassenen Wert mit einem 400 ab. Sie ist NICHT in den `required`-Listen der Eingabeschemata des Comfy Router enthalten, weil Router sie aus dem `{model}`-Pfadsegment von /v2/models/byteplus/{model} befüllt; ein Router-Aufrufer lässt sie daher weg.

previous_response_id

string

ID der vorherigen Antwort, die verwendet wird, um eine Multi-Turn-Konversation fortzusetzen. Fügen Sie zwischen Anfragen ~100ms ein, um Fehler zu vermeiden.

reasoning

object

Begrenzt den Aufwand für tiefes Nachdenken.

reasoning.effort

string

`minimal` deaktiviert das Denken vollständig. Bei `thinking.type = disabled` ist nur `minimal` erlaubt.Mögliche Werte: `minimal`, `low`, `medium`, `high`

store

boolean

Standard:"true"

Wenn `true` gesetzt ist, wird die Antwort gespeichert und kann für die Multi-Turn-Nutzung anhand ihrer ID abgerufen werden.

temperature

number

Standard:"1"

Bereich: `0` bis `2`Format: `float`

text

object

Konfiguration des Ausgabeformats.

text.format

object

Textausgabeformat, unterschieden durch `type`. `text` liefert natürliche Sprache, `json_object` liefert ein freies JSON-Objekt, `json_schema` beschränkt die Ausgabe auf ein vom Aufrufer bereitgestelltes JSON-Schema.

thinking

object

Steuert den Modus für tiefes Denken.

thinking.type

string

`enabled`: immer vor der Antwort nachdenken. `disabled`: ohne zusätzliches Nachdenken antworten. `auto`: Das Modell entscheidet pro Anfrage.Mögliche Werte: `enabled`, `disabled`, `auto`

tool_choice

`none`, `auto`, `required` | object

Modus für die Werkzeugauswahl. Nur die Modelle seed-1-6 unterstützen dieses Feld.

tools

object[]

Ein Werkzeug, das das Modell aufrufen kann. Derzeit wird nur `function` unterstützt.

tools[].description

string

tools[].name

string

erforderlich

tools[].parameters

object

erforderlich

JSON-Schema, das die Parameter der Funktion beschreibt.

tools[].type

string

Standard:"\"function\""

erforderlich

Mögliche Werte: `function`

top_p

number

Standard:"0.7"

Bereich: `0` bis `1`Format: `float`

Generiert aus dem Schema, das Router unter `GET /v2/models/byteplus/seed-2-0-mini-260215/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

caching

object

caching.prefix

boolean

caching.type

string

Mögliche Werte: `enabled`, `disabled`

context_management

object

Kontextverwaltungsstrategien, die während dieser Antwort tatsächlich angewendet wurden. Anders als `BytePlusResponseContextManagement` auf der Anfrageseite (die Strategien konfiguriert) gibt dieses Feld die vom Server aufgerufenen Strategien samt Anzahl des Entfernten zurück.

context_management.applied_edits

object[]

Eine angewendete Kontextbearbeitung, unterschieden durch `type`.

created_at

integer

erforderlich

Unix-Zeitstempel (Sekunden), zu dem die Antwort erstellt wurde.

error

object

Fehlerdetails. Null, wenn die Antwort erfolgreich war.

error.code

string

erforderlich

error.message

string

erforderlich

expire_at

integer

Unix-Zeitstempel (Sekunden), zu dem die gespeicherte Antwort abläuft.

id

string

erforderlich

Eindeutige ID der Antwort. Verwenden Sie sie als `previous_response_id`, um die Konversation fortzuführen.

incomplete_details

object

Wird befüllt, wenn `status` den Wert `incomplete` hat.

incomplete_details.reason

string

z. B. `max_output_tokens`, `content_filter`.

instructions

string

Echo des Feldes `instructions` der Anfrage.

max_output_tokens

integer

max_tool_calls

integer

metadata

object

model

string

erforderlich

Modell-ID, die die Antwort generiert hat.

object

string

Standard:"\"response\""

erforderlich

Mögliche Werte: `response`

output

object[]

erforderlich

Geordnete Ausgabeelemente, die vom Modell erzeugt wurden.

previous_response_id

string

reasoning

object

reasoning.effort

string

Mögliche Werte: `minimal`, `low`, `medium`, `high`

service_tier

string

Nutzung des TPM-Garantiepakets. `default` bedeutet keine.Mögliche Werte: `default`

status

string

erforderlich

Mögliche Werte: `in_progress`, `completed`, `incomplete`, `failed`, `cancelled`

store

boolean

stream

boolean

temperature

number

Format: `float`

text

object

Echo des Feldes `text` der Anfrage.

text.format

object

Textausgabeformat, unterschieden durch `type`. `text` liefert natürliche Sprache, `json_object` liefert ein freies JSON-Objekt, `json_schema` beschränkt die Ausgabe auf ein vom Aufrufer bereitgestelltes JSON-Schema.

thinking

object

thinking.type

string

Mögliche Werte: `enabled`, `disabled`, `auto`

tool_choice

`none`, `auto`, `required` | object

tools

object[]

Ein Werkzeug, das das Modell aufrufen kann. Derzeit wird nur `function` unterstützt.

tools[].description

string

tools[].name

string

erforderlich

tools[].parameters

object

erforderlich

JSON-Schema, das die Parameter der Funktion beschreibt.

tools[].type

string

Standard:"\"function\""

erforderlich

Mögliche Werte: `function`

top_p

number

Format: `float`

usage

object

Aufschlüsselung der Token-Nutzung für Abrechnung und Observability.

usage.input_tokens

integer

erforderlich

Gesamtzahl der Token in der Anfrage.

usage.input_tokens_details

object

Aufschlüsselung der Eingabe-Token (Cache-Treffer usw.).

usage.input_tokens_details.cached_tokens

integer

Token, die aus dem Kontext-Cache bedient wurden.

usage.output_tokens

integer

erforderlich

Gesamtzahl der vom Modell generierten Token.

usage.output_tokens_details

object

Aufschlüsselung der Ausgabe-Token (Reasoning usw.).

usage.output_tokens_details.reasoning_tokens

integer

Token, die durch Chain-of-Thought verbraucht wurden.

usage.tool_usage

object

Aufrufanzahl pro Werkzeug.

usage.tool_usage.image_process

integer

Anzahl der Aufrufe des Bildverarbeitungswerkzeugs.

usage.tool_usage.mcp

integer

Anzahl der MCP-Werkzeugaufrufe.

usage.tool_usage.web_search

integer

Anzahl der Aufrufe des Web-Suche-Werkzeugs.

usage.tool_usage_details

object

Aufschlüsselung der Aufrufanzahlen von Unterwerkzeugen pro Werkzeug.

usage.tool_usage_details.image_process

object

z. B. `{"zoom":1,"point":1,"grounding":1}`.

usage.tool_usage_details.mcp

object

z. B. `{"mcp_server_tos":1,"mcp_server_tls":1}`.

usage.tool_usage_details.web_search

object

z. B. `{"toutiao":1,"moji":1,"search_engine":1}`.

usage.total_tokens

integer

erforderlich

input_tokens + output_tokens.

## Beispiele

### Eingaben
    
    
    {
      "input": "Reply with the single word: ok"
    }
    

### Ausgaben
    
    
    {
      "created_at": 1767225600,
      "id": "resp_0a1b2c3d4e5f6a7b8c9d0e1f",
      "model": "seed-2-0-mini-260215",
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
      "status": "completed",
      "usage": {
        "input_tokens": 14,
        "input_tokens_details": {
          "cached_tokens": 0
        },
        "output_tokens": 2,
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/byteplus/seed-2-0-mini-260215/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/byteplus/seed-2-0-mini-260215/code)

[Seed 2.0 Lite 260228](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seed-2-0-lite-260228/code)[Seed 2.0 Pro 260328](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seed-2-0-pro-260328/code)
