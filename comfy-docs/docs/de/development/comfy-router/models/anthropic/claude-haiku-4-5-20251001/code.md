---
url: https://docs.comfy.org/de/development/comfy-router/models/anthropic/claude-haiku-4-5-20251001/code/
title: Claude Haiku 4.5 20251001 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:56.901567+00:00
---

# Claude Haiku 4.5 20251001 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/anthropic/claude-haiku-4-5-20251001/code/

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



Anthropic

# Claude Haiku 4.5 20251001 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie anthropic/claude-haiku-4-5-20251001 über Comfy Router auf: Endpoint, Anfrage-Form und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `anthropic/claude-haiku-4-5-20251001`, bereitgestellt von Comfy Router von Anthropic. **Eingabe:** Text, Bild · **Ausgabe:** Text

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `anthropic/claude-haiku-4-5-20251001` **Endpunkt:** `POST https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "anthropic/claude-haiku-4-5-20251001",
            {
                "max_tokens": 16,
                "messages": [
                    {
                        "content": "Reply with the single word: ok",
                        "role": "user",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("anthropic/claude-haiku-4-5-20251001", {
      max_tokens: 16,
      messages: [
        {
          content: "Reply with the single word: ok",
          role: "user",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"max_tokens\": 16, \"messages\": [{\"content\":\"Reply with the single word: ok\",\"role\":\"user\"}]}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "anthropic/claude-haiku-4-5-20251001",
                {
                    "max_tokens": 16,
                    "messages": [
                        {
                            "content": "Reply with the single word: ok",
                            "role": "user",
                        },
                    ],
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("anthropic/claude-haiku-4-5-20251001", {
      max_tokens: 16,
      messages: [
        {
          content: "Reply with the single word: ok",
          role: "user",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url sowie cancel_url.
    curl https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"max_tokens\": 16, \"messages\": [{\"content\":\"Reply with the single word: ok\",\"role\":\"user\"}]}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/anthropic/claude-haiku-4-5-20251001/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

max_tokens

integer

erforderlich

Maximale Anzahl an Tokens, die generiert werden, bevor beendet wird.

messages

object[]

erforderlich

Gesprächsrunden. Die vollständige Taxonomie der Inhaltstypen finden Sie in der Dokumentation zur Anthropic Messages API.

messages[].content

object

erforderlich

Entweder eine Kurzform als String oder ein Array aus Inhaltsblöcken (text, image, document, tool_use, tool_result, …).

messages[].role

string

erforderlich

Mögliche Werte: `user`, `assistant`

model

string

Anthropic-Modellkennung (z. B. `claude-sonnet-5`, `claude-opus-4-7`).

stream

boolean

Auf der Route `POST /v2/models/anthropic/{model}` von Comfy Router hat `stream` KEINE Wirkung: Router setzt es VOR dem Versand auf `false` und gibt die abgeschlossene Nachricht immer als ein einziges JSON-Dokument zurück. Auf der v1-Route `POST /proxy/anthropic/v1/messages` bewirkt `true`, dass die Antwort statt eines einzelnen JSON-Bodys ein `text/event-stream` aus Anthropic-Nachrichtenereignissen ist. Senden Sie `stream` auf Router als false oder lassen Sie es weg; die `text/event-stream`-Hälfte der 200-Antwort der `/proxy/`-Operation hat kein Gegenstück in Router.

system

object

System-Prompt auf oberster Ebene. Entweder ein String oder ein Array aus Inhaltsblöcken; beide erreichen Anthropic unverändert.

Generiert aus dem Schema, das Router unter `GET /v2/models/anthropic/claude-haiku-4-5-20251001/openapi.json` bereitstellt, also aus demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

id

string

model

string

role

string

stop_reason

string

stop_sequence

string

type

string

usage

object

Token-Nutzung für einen Aufruf der Anthropic Messages API.

usage.cache_creation

object

Aufschlüsselung der Eingabe-Tokens für Cache-Schreibvorgänge nach TTL für einen Aufruf der Anthropic Messages API.

usage.cache_creation.ephemeral_1h_input_tokens

integer

usage.cache_creation.ephemeral_5m_input_tokens

integer

usage.cache_creation_input_tokens

integer

usage.cache_read_input_tokens

integer

usage.input_tokens

integer

usage.output_tokens

integer

content

object[]

erforderlich

Die Inhaltsblöcke der Antwort, in ihrer Reihenfolge. In jeder abgeschlossenen Nachricht vorhanden; leer, wenn die Runde nichts erzeugt hat.

content[].text

string

Der Text des Blocks. Bei `text`-Blöcken vorhanden, bei allen anderen Arten nicht.

content[].type

string

Die Art des Blocks. `text` ist die Art, die `text` trägt; `thinking`, `redacted_thinking`, `tool_use`, `server_tool_use` und die Werkzeug-Ergebnis-Blöcke sind die anderen, die Anthropic heute sendet, und die Liste ist offen.

## Beispiele

### Eingaben
    
    
    {
      "max_tokens": 16,
      "messages": [
        {
          "content": "Reply with the single word: ok",
          "role": "user"
        }
      ]
    }
    

### Ausgaben
    
    
    {
      "content": [
        {
          "text": "ok",
          "type": "text"
        }
      ],
      "id": "msg_01ExampleInvalidPlaceholder",
      "model": "claude-haiku-4-5-20251001",
      "role": "assistant",
      "stop_reason": "end_turn",
      "stop_sequence": null,
      "type": "message",
      "usage": {
        "input_tokens": 16,
        "output_tokens": 3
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/anthropic/claude-haiku-4-5-20251001/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/anthropic/claude-haiku-4-5-20251001/code)

[Claude Fable 5](https://docs.comfy.org/de/development/comfy-router/models/anthropic/claude-fable-5/code)[Claude Opus 4.6](https://docs.comfy.org/de/development/comfy-router/models/anthropic/claude-opus-4-6/code)
