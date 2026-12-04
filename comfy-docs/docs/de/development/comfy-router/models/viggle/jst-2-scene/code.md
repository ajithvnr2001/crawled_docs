---
url: https://docs.comfy.org/de/development/comfy-router/models/viggle/jst-2-scene/code/
title: Jst 2 Scene mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:23.688512+00:00
---

# Jst 2 Scene mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/viggle/jst-2-scene/code/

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

# Jst 2 Scene mit Comfy Router verwenden

Seite kopierenSeite kopieren

viggle/jst-2-scene über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `viggle/jst-2-scene`, bereitgestellt von Comfy Router von Viggle. **Eingabe:** Text, Bild · **Ausgabe:** 3D + Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `viggle/jst-2-scene` **Endpunkt:** `POST https://api.comfy.org/v2/models/viggle/jst-2-scene`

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
            "viggle/jst-2-scene",
            {
                "prompt": "a sunlit atrium with tall plants and a stone floor",
                "quality": "low",
                "sessionId": "replace-with-a-new-random-id",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("viggle/jst-2-scene", {
      prompt: "a sunlit atrium with tall plants and a stone floor",
      quality: "low",
      sessionId: "replace-with-a-new-random-id",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/viggle/jst-2-scene \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a sunlit atrium with tall plants and a stone floor\", \"quality\": \"low\", \"sessionId\": \"replace-with-a-new-random-id\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/viggle/jst-2-scene/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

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
                "viggle/jst-2-scene",
                {
                    "prompt": "a sunlit atrium with tall plants and a stone floor",
                    "quality": "low",
                    "sessionId": "replace-with-a-new-random-id",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("viggle/jst-2-scene", {
      prompt: "a sunlit atrium with tall plants and a stone floor",
      quality: "low",
      sessionId: "replace-with-a-new-random-id",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/viggle/jst-2-scene/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a sunlit atrium with tall plants and a stone floor\", \"quality\": \"low\", \"sessionId\": \"replace-with-a-new-random-id\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/viggle/jst-2-scene/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/viggle/jst-2-scene/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

panoramaUri

string

http(s)-URL eines 360°-Panoramas, aus dem die Szene aufgebaut wird.

prompt

string

Szenenbeschreibung, bis zu 1.000 Zeichen.

quality

string

Panoramaqualität: low (der Standard), medium oder high. Nur mit `prompt`.

referenceImages

string[]

Bis zu 8 http(s)-Bild-URLs, die das Panorama steuern. Nur mit `prompt`.

sessionId

string

erforderlich

Sitzung, die die Szene hält: 1 bis 128 Buchstaben, Ziffern, `_` oder `-`. Verwenden Sie für jede Szene einen neuen Zufallswert.

Generiert aus dem Schema, das Router unter `GET /v2/models/viggle/jst-2-scene/openapi.json` bereitstellt; dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

completedAt

integer

Format: `int64`

createdAt

integer

Format: `int64`

credits

number

Viggle-Credits, die für die Aufgabe berechnet werden; 0, sobald eine Aufgabe, die nicht mit ready abgeschlossen wurde, erstattet wird.

error

object

Fehlerobjekt von Viggle, gesetzt, wenn der Auftrag fehlgeschlagen ist.

error.code

string

error.message

string

error.request_id

string

error.retryable

boolean

id

string

ID der Szene-Aufgabe (Präfix `scn_`).

operation

string

Aufgabenart: pano, generate oder reconstruct.

queuePosition

integer

Aufgaben, die vor dieser stehen, solange sie sich in der Warteschlange befindet.

result

object

Die Ausgabe der Szene, nur gesetzt, wenn die Aufgabe bereit ist.

result.newViewCount

integer

result.operation

string

result.outputBatch

object

Der Bild-Batch, den die Aufgabe zur Sitzung hinzugefügt hat.

result.outputBatch.batchId

string

result.outputBatch.createdAt

number

result.outputBatch.kind

string

result.outputBatch.manifest

object

result.outputBatch.manifest.url

string

Download-URL, 3 Stunden gültig.

result.outputBatch.views

object[]

result.outputBatch.views[].c2w

number[][]

4 × 4 Kamera-zu-Welt-Matrix.

result.outputBatch.views[].index

integer

result.outputBatch.views[].intrinsic

number[]

Intrinsische Kameraparameter.

result.outputBatch.views[].url

string

Download-URL des Ansichtsbilds, 3 Stunden gültig.

result.panorama

object

result.panorama.url

string

Download-URL, 3 Stunden gültig.

result.preview

object

result.preview.url

string

Download-URL, 3 Stunden gültig.

result.referenceViewCount

integer

result.sessionId

string

result.spz

object

result.spz.url

string

Download-URL, 3 Stunden gültig.

sessionId

string

status

string

Status: queued, processing, ready, failed oder cancelled.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "a sunlit atrium with tall plants and a stone floor",
      "quality": "low",
      "sessionId": "replace-with-a-new-random-id"
    }
    

### Ausgaben
    
    
    {
      "credits": 6,
      "error": null,
      "id": "scn_0199f0c2-6a1e-7c3d-9b2a-4f5e6d7c8b9a.replace-with-a-new-random-id",
      "operation": "pano",
      "result": {
        "newViewCount": 6,
        "operation": "pano",
        "outputBatch": {
          "batchId": "3f0a6c1e-8d2b-4b7a-9e5c-1a2b3c4d5e6f",
          "kind": "initial",
          "views": [
            {
              "index": 0,
              "url": "https://example.invalid/viggle/view-0.png"
            }
          ]
        },
        "panorama": {
          "url": "https://example.invalid/viggle/panorama.png"
        },
        "referenceViewCount": 0,
        "sessionId": "replace-with-a-new-random-id",
        "spz": {
          "url": "https://example.invalid/viggle/scene.spz"
        }
      },
      "sessionId": "replace-with-a-new-random-id",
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/viggle/jst-2-scene/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/viggle/jst-2-scene/code)

[Jst 2 Scene View](https://docs.comfy.org/de/development/comfy-router/models/viggle/jst-2-scene-view/code)[Motion Capture](https://docs.comfy.org/de/development/comfy-router/models/viggle/motion-capture/code)
