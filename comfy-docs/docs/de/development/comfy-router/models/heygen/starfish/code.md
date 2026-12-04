---
url: https://docs.comfy.org/de/development/comfy-router/models/heygen/starfish/code/
title: Starfish mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:06.586481+00:00
---

# Starfish mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/heygen/starfish/code/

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



HeyGen

# Starfish mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie heygen/starfish über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `heygen/starfish`, bereitgestellt durch Comfy Router von HeyGen. **Eingabe:** Text · **Ausgabe:** Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `heygen/starfish` **Endpunkt:** `POST https://api.comfy.org/v2/models/heygen/starfish`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "heygen/starfish",
            {
                "text": "Hello from Comfy. This voice is generated with the HeyGen Starfish engine.",
                "voice_id": "d2f4f24783d04e22ab49ee8fdc3715e0",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("heygen/starfish", {
      text: "Hello from Comfy. This voice is generated with the HeyGen Starfish engine.",
      voice_id: "d2f4f24783d04e22ab49ee8fdc3715e0",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/heygen/starfish \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text\": \"Hello from Comfy. This voice is generated with the HeyGen Starfish engine.\", \"voice_id\": \"d2f4f24783d04e22ab49ee8fdc3715e0\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/heygen/starfish/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, und zwar aus diesem Prozess oder einem anderen. Die [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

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
                "heygen/starfish",
                {
                    "text": "Hello from Comfy. This voice is generated with the HeyGen Starfish engine.",
                    "voice_id": "d2f4f24783d04e22ab49ee8fdc3715e0",
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei den vom Server genannten Retry-After-Wert abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("heygen/starfish", {
      text: "Hello from Comfy. This voice is generated with the HeyGen Starfish engine.",
      voice_id: "d2f4f24783d04e22ab49ee8fdc3715e0",
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei den vom Server genannten Retry-After-Wert abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201, request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/heygen/starfish/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text\": \"Hello from Comfy. This voice is generated with the HeyGen Starfish engine.\", \"voice_id\": \"d2f4f24783d04e22ab49ee8fdc3715e0\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/heygen/starfish/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/heygen/starfish/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input_type

string

Typ der Eingabe: ‘text’ für reinen Text, ‘ssml’ für SSML-Markup. Standard ist ‘text’

language

string

Basis-Sprachcode (z. B. ‘en’). Wird aus dem Text automatisch erkannt, wenn er weggelassen wird

locale

string

BCP-47-Gebietsschema-Tag (z. B. ‘en-US’). Wenn es gesetzt ist, wird die Sprache aus dem Gebietsschema abgeleitet

speed

number

Geschwindigkeitsmultiplikator (0.5-2.0)Bereich: `0.5` bis `2`Format: `double`

text

string

erforderlich

Zu synthetisierender Text (1-5000 Zeichen)

voice_id

string

erforderlich

Zu verwendende Voice-ID. Die Stimme muss die starfish-Engine unterstützen

Generiert aus dem Schema, das der Router unter `GET /v2/models/heygen/starfish/openapi.json` bereitstellt: dasselbe Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

data

object

erforderlich

Nutzlast einer erfolgreichen HeyGen-Text-to-Speech-Antwort

data.audio_url

string

erforderlich

URL der generierten Audiodatei

data.duration

number

Dauer des Audios in SekundenFormat: `double`

data.request_id

string

Eindeutige Kennung für diese Generierungsanfrage

data.word_timestamps

object[]

Zeitdaten auf Wortebene

data.word_timestamps[].end

number

Endzeit in SekundenFormat: `double`

data.word_timestamps[].start

number

Startzeit in SekundenFormat: `double`

data.word_timestamps[].word

string

Das Wort

## Beispiele

### Eingaben
    
    
    {
      "text": "Hello from Comfy. This voice is generated with the HeyGen Starfish engine.",
      "voice_id": "d2f4f24783d04e22ab49ee8fdc3715e0"
    }
    

### Ausgaben
    
    
    {
      "data": {
        "audio_url": "https://example.invalid/heygen/starfish/speech.mp3",
        "duration": 12.5,
        "request_id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/heygen/starfish/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/heygen/starfish/code)

[Nano Banana Pro](https://docs.comfy.org/de/development/comfy-router/models/google/nano-banana-pro/code)[Higgsfield Genjutsu Motion Transfer V1.0](https://docs.comfy.org/de/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code)
