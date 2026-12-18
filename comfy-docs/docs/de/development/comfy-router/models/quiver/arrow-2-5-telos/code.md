---
url: https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2-5-telos/code/
title: Arrow 2.5 Telos mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:48.714056+00:00
---

# Arrow 2.5 Telos mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2-5-telos/code/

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

# Arrow 2.5 Telos mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie quiver/arrow-2.5-telos über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `quiver/arrow-2.5-telos`, bereitgestellt über Comfy Router von Quiver. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `quiver/arrow-2.5-telos` **Endpunkt:** `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos`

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
            "quiver/arrow-2.5-telos",
            {
                "n": 1,
                "prompt": "A single red maple leaf on a plain white background.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("quiver/arrow-2.5-telos", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "quiver/arrow-2.5-telos",
                {
                    "n": 1,
                    "prompt": "A single red maple leaf on a plain white background.",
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
    const handle = await comfy.models.submit("quiver/arrow-2.5-telos", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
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
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/quiver/arrow-2.5-telos/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

instructions

string

Zusätzliche Guidance zu Stil und Formatierung

max_output_tokens

integer

Maximale Anzahl an AusgabetokensBereich: `1` bis `131072`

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

Penalty für Tokens, die bereits in einer vorherigen Ausgabe enthalten waren. Wird von `arrow-2-telos` und `arrow-2.5-telos` ignoriert, die keine Sampling-Parameter akzeptieren; das Feld wird aus der Anfrage entfernt, bevor diese weitergeleitet wird, ohne Fehler.Bereich: `-2` bis `2`

prompt

string

erforderlich

Textbeschreibung der gewünschten SVG-Ausgabe

references

object | string (uri)[]

Optionale Referenzbilder zur Steuerung von Stil/Komposition. Akzeptiert ein URL-Objekt, ein base64-Objekt oder die Kurzform als URL-Zeichenkette. Die Laufzeitgrenzen sind modellspezifisch.

temperature

number

Standard:"1"

Sampling-Temperatur. Wird von `arrow-2-telos` und `arrow-2.5-telos` ignoriert, die keine Sampling-Parameter akzeptieren; das Feld wird aus der Anfrage entfernt, bevor sie weitergeleitet wird, ohne einen Fehler.Bereich: `0` bis `2`

top_p

number

Standard:"1"

Nucleus-Sampling-Wahrscheinlichkeit. Wird von `arrow-2-telos` und `arrow-2.5-telos` ignoriert, da diese keine Sampling-Parameter akzeptieren; das Feld wird aus der Anfrage entfernt, bevor diese weitergeleitet wird, ohne dass ein Fehler auftritt.Bereich: `0` bis `1`

Generiert aus dem Schema, das Router unter `GET /v2/models/quiver/arrow-2.5-telos/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created

integer

erforderlich

Unix-Zeitstempel der Erstellung

credits

integer

Credit-Kosten für Modelle mit festen Credits wie arrow-1.1. Wird bei tokenbasiert abgerechneten Modellen wie arrow-2 weggelassen, die die gemessenen Token-Gesamtsummen in usage melden.Bereich: `0` bis `…`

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

Eindeutige Kennung für die Generierung

usage

object

Token-Summen für tokenbasierte Modelle wie arrow-2. Bei Modellen mit festen Credits werden hier möglicherweise Nullwerte gemeldet.

usage.input_tokens

integer

Anzahl der Eingabe-Tokens für Modelle mit Token-basierter Preisgestaltung.Bereich: `0` bis `…`

usage.output_tokens

integer

Anzahl der Ausgabe-Tokens für tokenpreisbasierte Modelle.Bereich: `0` bis `…`

usage.total_tokens

integer

Gesamtzahl der Tokens für Modelle mit Token-basierter Preisgestaltung.Bereich: `0` bis `…`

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

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/quiver/arrow-2-5-telos/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/quiver/arrow-2-5-telos/code)

[Arrow 2.5 Telos Image To SVG](https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2-5-telos-image-to-svg/code)[Arrow 2.5](https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2-5/code)
