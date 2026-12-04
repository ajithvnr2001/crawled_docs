---
url: https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2-telos/code/
title: Arrow 2 Telos mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:16.161827+00:00
---

# Arrow 2 Telos mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2-telos/code/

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



Quiver

# Arrow 2 Telos mit Comfy Router verwenden

Seite kopierenSeite kopieren

quiver/arrow-2-telos über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `quiver/arrow-2-telos`, bereitgestellt von Comfy Router von Quiver. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `quiver/arrow-2-telos` **Endpunkt:** `POST https://api.comfy.org/v2/models/quiver/arrow-2-telos`

  * Auf das Ergebnis warten

  * Einreihen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "quiver/arrow-2-telos",
            {
                "n": 1,
                "prompt": "A single red maple leaf on a plain white background.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("quiver/arrow-2-telos", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/quiver/arrow-2-telos \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/quiver/arrow-2-telos/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "quiver/arrow-2-telos",
                {
                    "n": 1,
                    "prompt": "A single red maple leaf on a plain white background.",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Nutzlast des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("quiver/arrow-2-telos", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/quiver/arrow-2-telos/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden abwarten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/quiver/arrow-2-telos/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/quiver/arrow-2-telos/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

instructions

string

Zusätzliche Anweisungen zu Stil oder Formatierung

max_output_tokens

integer

Maximale Anzahl der Ausgabe-TokensBereich: `1` bis `131072`

model

string

Modellkennung für die SVG-Generierung

n

integer

Standard:"1"

Anzahl der zu generierenden SVGsBereich: `1` bis `16`

presence_penalty

number

Standard:"0"

Strafe für Tokens, die bereits in einer früheren Ausgabe enthalten sind. Wird von `arrow-2-telos` ignoriert, da dieses Modell keine Sampling-Parameter akzeptiert; das Feld wird aus der Anfrage entfernt, bevor sie weitergeleitet wird, ohne einen Fehler.Bereich: `-2` bis `2`

prompt

string

erforderlich

Textbeschreibung der gewünschten SVG-Ausgabe

references

object | string (uri)[]

Optionale Referenzbilder zur Steuerung von Stil und Komposition. Akzeptiert ein URL-Objekt, ein base64-Objekt oder die Kurzform als URL-String. Die Laufzeitgrenzen sind modellspezifisch.

temperature

number

Standard:"1"

Sampling-Temperatur. Wird von `arrow-2-telos` ignoriert, da dieses Modell keine Sampling-Parameter akzeptiert; das Feld wird aus der Anfrage entfernt, bevor sie weitergeleitet wird, ohne einen Fehler.Bereich: `0` bis `2`

top_p

number

Standard:"1"

Wahrscheinlichkeit für Nucleus-Sampling. Wird von `arrow-2-telos` ignoriert, da dieses Modell keine Sampling-Parameter akzeptiert; das Feld wird aus der Anfrage entfernt, bevor sie weitergeleitet wird, ohne einen Fehler.Bereich: `0` bis `1`

Generiert aus dem Schema, das der Router unter `GET /v2/models/quiver/arrow-2-telos/openapi.json` bereitstellt, also demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created

integer

erforderlich

Unix-Zeitstempel der Erstellung

credits

integer

Credit-Kosten für Modelle mit festen Credits wie arrow-1.1. Entfällt bei tokenbepreisten Modellen wie arrow-2, die die gemessenen Token-Summen in usage melden.Bereich: `0` bis `…`

data

object[]

erforderlich

data[].mime_type

string

erforderlich

MIME-Typ der AusgabeMögliche Werte: `image/svg+xml`

data[].svg

string

erforderlich

Rohes SVG-Markup

id

string

erforderlich

Eindeutige Kennung der Generierung

usage

object

Token-Summen für tokenbepreiste Modelle wie arrow-2. Modelle mit festen Credits melden hier möglicherweise Nullen.

usage.input_tokens

integer

Anzahl der Eingabe-Tokens für tokenbepreiste Modelle.Bereich: `0` bis `…`

usage.output_tokens

integer

Anzahl der Ausgabe-Tokens für tokenbepreiste Modelle.Bereich: `0` bis `…`

usage.total_tokens

integer

Gesamtzahl der Tokens für tokenbepreiste Modelle.Bereich: `0` bis `…`

## Beispiele

### Eingaben
    
    
    {
      "n": 1,
      "prompt": "A single red maple leaf on a plain white background."
    }
    

### Ausgaben
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "mime_type": "image/svg+xml",
          "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 64 64\"><path d=\"M32 4 44 28 60 30 48 42 52 60 32 50 12 60 16 42 4 30 20 28Z\"/></svg>"
        }
      ],
      "id": "svg_018f2c7a4b1e7c3d9a056e2f8b41d0c9",
      "usage": {
        "input_tokens": 180,
        "output_tokens": 240,
        "total_tokens": 420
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/quiver/arrow-2-telos/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/quiver/arrow-2-telos/code)

[P Video Upscale](https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-upscale/code)[Arrow 2](https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2/code)
