---
url: https://docs.comfy.org/de/development/comfy-router/models/viggle/text-to-motion/code/
title: Text To Motion mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:24.119878+00:00
---

# Text To Motion mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/viggle/text-to-motion/code/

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



Viggle

# Text To Motion mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie viggle/text-to-motion über Comfy Router auf: Endpoint, Anfrageformat und Antwort von Router.

Seite kopierenSeite kopieren

API-Referenz für `viggle/text-to-motion`, bereitgestellt von Comfy Router von Viggle. **Eingabe:** Text · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `viggle/text-to-motion` **Endpunkt:** `POST https://api.comfy.org/v2/models/viggle/text-to-motion`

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
            "viggle/text-to-motion",
            {
                "duration_seconds": 5,
                "text": "a person waves with the right hand",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("viggle/text-to-motion", {
      duration_seconds: 5,
      text: "a person waves with the right hand",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/viggle/text-to-motion \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_seconds\": 5, \"text\": \"a person waves with the right hand\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/viggle/text-to-motion/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) führt durch Status, Abbruch und Abholung.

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
                "viggle/text-to-motion",
                {
                    "duration_seconds": 5,
                    "text": "a person waves with the right hand",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das Retry-After abwarten, das der Server nennt.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wirft hier den typisierten Router-Fehler.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("viggle/text-to-motion", {
      duration_seconds: 5,
      text: "a person waves with the right hand",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das Retry-After abwarten, das der Server nennt.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/viggle/text-to-motion/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_seconds\": 5, \"text\": \"a person waves with the right hand\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet, und dabei in jeder Antwort die genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/viggle/text-to-motion/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/viggle/text-to-motion/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

duration_seconds

number

Länge der Animation in Sekunden, 3 bis 60. Standardwert ist 5.

guidance_scale

number

Wie stark die Animation dem Text folgt, 0 bis 30. Standardwert ist 5.

name

string

Optionales Anzeigelabel.

smooth

boolean

Glättet die generierte Animation. Standardwert ist true.

text

string

erforderlich

Die zu generierende Bewegung, 1 bis 400 Zeichen.

Generiert aus dem Schema, das der Router unter `GET /v2/models/viggle/text-to-motion/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

credits_used

number

Die Viggle-Credits, die für die Aufgabe berechnet werden. Wird festgelegt, sobald die Aufgabe bereit ist.Format: `double`

duration_seconds

number

Format: `double`

error

object

Das Fehlerobjekt von Viggle, gesetzt, wenn die Aufgabe fehlgeschlagen ist.

error.code

string

error.message

string

error.request_id

string

error.retryable

boolean

fbx

object

Download-URLs eines Dateiformats, eine pro Rig.

fbx.metahuman_body_url

string

fbx.metahuman_url

string

fbx.mixamo_url

string

glb

object

Download-URLs eines Dateiformats, eine pro Rig.

glb.metahuman_body_url

string

glb.metahuman_url

string

glb.mixamo_url

string

id

string

status

string

Status: queued, processing, ready oder failed.

## Beispiele

### Eingaben
    
    
    {
      "duration_seconds": 5,
      "text": "a person waves with the right hand"
    }
    

### Ausgaben
    
    
    {
      "credits_used": 30,
      "duration_seconds": 5.04,
      "error": null,
      "fbx": {
        "metahuman_body_url": "https://example.invalid/viggle/metahuman_body.fbx",
        "metahuman_url": "https://example.invalid/viggle/metahuman.fbx",
        "mixamo_url": "https://example.invalid/viggle/mixamo.fbx"
      },
      "glb": {
        "metahuman_body_url": "https://example.invalid/viggle/metahuman_body.glb",
        "metahuman_url": "https://example.invalid/viggle/metahuman.glb",
        "mixamo_url": "https://example.invalid/viggle/mixamo.glb"
      },
      "id": "mot_extract_6d46ca9311eead39",
      "status": "ready"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/viggle/text-to-motion/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/viggle/text-to-motion/code)

[Motion Capture](https://docs.comfy.org/de/development/comfy-router/models/viggle/motion-capture/code)[Video Remix](https://docs.comfy.org/de/development/comfy-router/models/viggle/video-remix/code)
