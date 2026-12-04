---
url: https://docs.comfy.org/de/development/comfy-router/models/gemini-interactions/gemini-omni-1-2-flash/code/
title: Gemini Omni 1.2 Flash mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:04.761898+00:00
---

# Gemini Omni 1.2 Flash mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/gemini-interactions/gemini-omni-1-2-flash/code/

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



Gemini Interactions

# Gemini Omni 1.2 Flash mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie gemini-interactions/gemini-omni-1.2-flash über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `gemini-interactions/gemini-omni-1.2-flash`, bereitgestellt von Comfy Router aus Gemini Interactions. **Eingabe:** Text, Bild, Audio, Video · **Ausgabe:** Text + Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `gemini-interactions/gemini-omni-1.2-flash` **Endpunkt:** `POST https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-1.2-flash`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "gemini-interactions/gemini-omni-1.2-flash",
            {
                "input": "Reply with the single word: ok",
                "stream": False,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("gemini-interactions/gemini-omni-1.2-flash", {
      input: "Reply with the single word: ok",
      stream: false,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-1.2-flash \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"stream\": false}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-1.2-flash/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgerufen, sobald es bereit ist: aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "gemini-interactions/gemini-omni-1.2-flash",
                {
                    "input": "Reply with the single word: ok",
                    "stream": False,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("gemini-interactions/gemini-omni-1.2-flash", {
      input: "Reply with the single word: ok",
      stream: false,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-1.2-flash/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Reply with the single word: ok\", \"stream\": false}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-1.2-flash/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/gemini-interactions/gemini-omni-1.2-flash/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

Entweder ein Prompt-String oder ein Array typisierter Inhaltsteile (Text, Bild, Audio, Video, Dokument), die optional zu `{role, content}`-Turns gruppiert sind. Ein Video-Teil wird inline akzeptiert: `{"type":"video","data":"<base64>","mime_type":"video/mp4"}`, wobei `mime_type` eines von `video/mp4`, `video/mpeg`, `video/mpg`, `video/mov`, `video/avi`, `video/x-flv`, `video/webm`, `video/wmv` oder `video/3gpp` ist, und Gemini Omni akzeptiert Clips bis zu 15 s. Ein Video-Teil kann auch über eine von Comfy signierte Asset-URL in `uri` angegeben werden. Ein solches Video wird serverseitig abgerufen (bis zu 20 MiB pro Video und 40 MiB insgesamt, höchstens 4 solcher Teile, als mp4, mov, webm, mpeg oder 3gpp) und inline an Google gesendet, wobei die übrigen Felder des Teils erhalten bleiben. Jede andere http(s)-Video-`uri` wird mit einem 400 abgelehnt, bevor sie Google erreicht (eine Gemini Files API-URI auf `generativelanguage.googleapis.com` oder eine YouTube-URL wird unverändert an Google durchgereicht). Bild- und Audio-Teile können weiterhin über `uri` angegeben werden.

model

string

Gemini-Modellkennung: `gemini-omni-1.2-flash` oder `gemini-omni-1.1-flash` (allgemein verfügbar), das veraltete `gemini-omni-flash-preview` oder `lyria-3.5` (vollständige Song-Generierung mit Google Lyria 3.5, Abrechnung pro Song). Auf der Comfy Router-Route `POST /v2/models/gemini-interactions/{model}` wird es aus dem Pfad übernommen und kann entfallen. Diese vier Schreibweisen, also die Menge, die Comfy Router als `gemini-interactions/<model>` adressiert, sind diejenigen, die diese Operation bedient (supportedGeminiInteractionModels); sie sind hier ausgeschrieben statt auf ein Enum eingeschränkt, weil der Proxy das Modell selbst validiert und für eine Schreibweise, die er nicht bedient, mit einem eigenen 400 antwortet.

previous_interaction_id

string

ID einer zuvor gespeicherten Interaktion, die zustandsbehaftetes mehrstufiges Videobearbeiten ermöglicht.

Generiert aus dem Schema, das Router unter `GET /v2/models/gemini-interactions/gemini-omni-1.2-flash/openapi.json` bereitstellt, also demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

id

string

model

string

object

string

status

string

erforderlich

In einer Antwort von Router immer `completed`. Die übrigen Status des Anbieters (`in_progress`, `requires_action`, `failed`, `cancelled`, `incomplete`, `budget_exceeded`) erreichen einen Aufrufer über Router nicht als 200; sie werden als Comfy Router-Fehler zurückgegeben, der den Body des Anbieters enthält.Mögliche Werte: `completed`

steps

object[]

erforderlich

Die Zeitleiste der Interaktion, in der richtigen Reihenfolge. Hier gegenüber dem untypisierten `steps` von `GeminiInteraction` eingeengt, damit das Ausgabeblatt adressierbar ist; der Anbieter fügt laufend neue Schritttypen hinzu, daher ist ein Element `additionalProperties: true`, und nur die Felder, die ein Router-Aufrufer liest, sind deklariert.

steps[].content

object[]

Die typisierten Inhaltsblöcke dieses Schritts.

steps[].content[].data

string

Base64-kodierte Inline-Medien, bei einem inline gelieferten Medienblock. Google begrenzt Inline-Medien auf 4 MB und verlangt darüber `delivery: uri`.

steps[].content[].mime_type

string

Medientyp von `data` oder `uri`, bei einem Medienblock.

steps[].content[].text

string

Der generierte Text. Vorhanden bei einem `text`-Block, und dies ist das Blatt, auf das der nächtliche Router-SDK-Test prüft, und zwar speziell bei einem `model_output`-Schritt (`steps[type=model_output].content[].text`).

steps[].content[].type

string

Art des Blocks: `text`, `image`, `audio`, `video` oder `document`.

steps[].content[].uri

string

Referenz auf Medien, die außerhalb des eigentlichen Antwortflusses geliefert werden und die der Aufrufer über die angegebene URI abruft.

steps[].type

string

Art des Schritts. `model_output` ist die generierte Antwort; `user_input` ist der eigene Turn des Aufrufers, den die Retrieval-Route zurückspiegelt; `thought` ist internes Reasoning. Die Werkzeug-Schritte (`function_call`, `function_result`, `code_execution_call`, `google_search_call`, …) sind offen gestaltet und Google ergänzt sie laufend.

usage

object

Token-Nutzung für eine Gemini-Interaktion.

usage.input_tokens_by_modality

object[]

Token-Anzahl für eine Modalität.

usage.input_tokens_by_modality[].modality

string

Eines von `text`, `image`, `audio`, `video`, `document`.

usage.input_tokens_by_modality[].tokens

integer

usage.output_tokens_by_modality

object[]

Token-Anzahl für eine Modalität.

usage.output_tokens_by_modality[].modality

string

Eines von `text`, `image`, `audio`, `video`, `document`.

usage.output_tokens_by_modality[].tokens

integer

usage.total_cached_tokens

integer

usage.total_input_tokens

integer

usage.total_output_tokens

integer

usage.total_thought_tokens

integer

usage.total_tokens

integer

## Beispiele

### Eingaben
    
    
    {
      "input": "Reply with the single word: ok",
      "stream": false
    }
    

### Ausgaben
    
    
    {
      "id": "interactions/3f6c1a90-2b47-4d18-9a55-7c0e8b21d4f3",
      "object": "interaction",
      "status": "completed",
      "steps": [
        {
          "content": [
            {
              "text": "ok",
              "type": "text"
            }
          ],
          "type": "model_output"
        }
      ],
      "usage": {
        "input_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 9
          }
        ],
        "output_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 2
          }
        ],
        "total_cached_tokens": 0,
        "total_input_tokens": 9,
        "total_output_tokens": 2,
        "total_thought_tokens": 0,
        "total_tokens": 11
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/gemini-interactions/gemini-omni-1-2-flash/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/gemini-interactions/gemini-omni-1-2-flash/code)

[Gemini Omni 1.1 Flash](https://docs.comfy.org/de/development/comfy-router/models/gemini-interactions/gemini-omni-1-1-flash/code)[Gemini Omni Flash Preview](https://docs.comfy.org/de/development/comfy-router/models/gemini-interactions/gemini-omni-flash-preview/code)
