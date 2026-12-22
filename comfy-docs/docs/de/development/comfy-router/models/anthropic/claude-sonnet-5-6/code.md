---
url: https://docs.comfy.org/de/development/comfy-router/models/anthropic/claude-sonnet-5-6/code/
title: Claude Sonnet 5.6 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:51:53.435100+00:00
---

# Claude Sonnet 5.6 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/anthropic/claude-sonnet-5-6/code/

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

# Claude Sonnet 5.6 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie anthropic/claude-sonnet-5-6 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `anthropic/claude-sonnet-5-6`, bereitgestellt über Comfy Router von Anthropic. **Eingabe:** Text, Bild · **Ausgabe:** Text

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `anthropic/claude-sonnet-5-6` **Endpunkt:** `POST https://api.comfy.org/v2/models/anthropic/claude-sonnet-5-6`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "anthropic/claude-sonnet-5-6",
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
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("anthropic/claude-sonnet-5-6", {
      max_tokens: 16,
      messages: [
        {
          content: "Reply with the single word: ok",
          role: "user",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/anthropic/claude-sonnet-5-6 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"max_tokens\": 16, \"messages\": [{\"content\":\"Reply with the single word: ok\",\"role\":\"user\"}]}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/anthropic/claude-sonnet-5-6/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "anthropic/claude-sonnet-5-6",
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
    
            # Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("anthropic/claude-sonnet-5-6", {
      max_tokens: 16,
      messages: [
        {
          content: "Reply with the single word: ok",
          role: "user",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Der Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/anthropic/claude-sonnet-5-6/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"max_tokens\": 16, \"messages\": [{\"content\":\"Reply with the single word: ok\",\"role\":\"user\"}]}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/anthropic/claude-sonnet-5-6/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/anthropic/claude-sonnet-5-6/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

max_tokens

integer

erforderlich

Maximale Anzahl an Tokens, die vor dem Beenden generiert werden.

messages

object[]

erforderlich

Konversationsrunden. Die vollständige Taxonomie der Inhaltsblöcke finden Sie in der Dokumentation zur Anthropic Messages API.

messages[].content

object

erforderlich

Entweder eine String-Kurzschreibweise oder ein Array von Inhaltsblöcken (text, image, document, tool_use, tool_result, …).

messages[].role

string

erforderlich

Mögliche Werte: `user`, `assistant`

model

string

Anthropic-Modellkennung (z. B. `claude-sonnet-5`, `claude-opus-4-7`).

stream

boolean

Auf der Comfy Router-Route `POST /v2/models/anthropic/{model}` ist `stream` INERT: Der Router legt ihn vor dem Dispatch auf `false` fest und gibt die abgeschlossene Nachricht immer als ein einzelnes JSON-Dokument zurück. Auf der v1-Route `POST /proxy/anthropic/v1/messages` macht `true` die Antwort zu einem `text/event-stream` aus Anthropic-Nachrichtenereignissen statt zu einem einzelnen JSON-Body. Senden Sie `stream` als `false` oder lassen Sie es auf dem Router weg; die `text/event-stream`-Hälfte der 200-Antwort der `/proxy/`-Operation hat kein Gegenstück auf dem Router.

system

object

System-Prompt auf oberster Ebene. Entweder eine Zeichenkette oder ein Array von Inhaltsblöcken; beides wird unverändert an Anthropic übergeben.

Generiert aus dem Schema, das Router unter `GET /v2/models/anthropic/claude-sonnet-5-6/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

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

Token-Nutzung für einen Anthropic Messages API-Aufruf.

usage.cache_creation

object

Aufschlüsselung nach TTL der Eingabe-Tokens für Cache-Schreibvorgänge bei einem Anthropic Messages API-Aufruf.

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

Die Inhaltsblöcke der Antwort, in der Reihenfolge. Bei jeder abgeschlossenen Nachricht vorhanden; leer, wenn der Turn nichts erzeugt hat.

content[].text

string

Der Text des Blocks. Bei `text`-Blöcken vorhanden, bei allen anderen Typen nicht vorhanden.

content[].type

string

Die Blockart. `text` ist die Art, die `text` trägt; `thinking`, `redacted_thinking`, `tool_use`, `server_tool_use` und die Werkzeug-Ergebnis-Blöcke sind die anderen, die Anthropic heute sendet, und die Liste ist offen.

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
      "model": "claude-sonnet-5-6",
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

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 22. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/anthropic/claude-sonnet-5-6/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/anthropic/claude-sonnet-5-6/code)

[Claude Sonnet 5.5](https://docs.comfy.org/de/development/comfy-router/models/anthropic/claude-sonnet-5-5/code)[Claude Sonnet 5](https://docs.comfy.org/de/development/comfy-router/models/anthropic/claude-sonnet-5/code)
