---
url: https://docs.comfy.org/de/development/comfy-router/models/tripo/p1-20260311-multiview-to-model/code/
title: P1 20260311 Multiview To Model mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:21.279644+00:00
---

# P1 20260311 Multiview To Model mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/tripo/p1-20260311-multiview-to-model/code/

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



Tripo

# P1 20260311 Multiview To Model mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie tripo/p1-20260311-multiview-to-model über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `tripo/p1-20260311-multiview-to-model`, bereitgestellt von Comfy Router von Tripo. **Eingabe:** Bild · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `tripo/p1-20260311-multiview-to-model` **Endpunkt:** `POST https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model`

  * Auf das Ergebnis warten

  * In die Warteschlange legen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "tripo/p1-20260311-multiview-to-model",
            {
                "inputs": ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("tripo/p1-20260311-multiview-to-model", {
      inputs: ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [\"https://example.invalid/tripo/front.png\",\"\",\"https://example.invalid/tripo/back.png\",\"\"]}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "tripo/p1-20260311-multiview-to-model",
                {
                    "inputs": ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("tripo/p1-20260311-multiview-to-model", {
      inputs: ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [\"https://example.invalid/tripo/front.png\",\"\",\"https://example.invalid/tripo/back.png\",\"\"]}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/tripo/p1-20260311-multiview-to-model/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

auto_size

boolean

Standard:"false"

compress

string

export_orientation

string

Standard:"\"+x\""

export_uv

boolean

Standard:"true"

face_limit

integer

generate_parts

boolean

Standard:"false"

geometry_quality

string

Standard:"\"standard\""

inputs

object[]

erforderlich

Die Ansichtsbilder, als nach Ansicht verschlüsselte Objekte oder als vier positionelle Einträge in der Reihenfolge vorne, links, hinten, rechts.

model

string

Tripo-Modellversion. Lassen Sie sie weg oder senden Sie null, wenn Sie Comfy Router verwenden; die Version wird durch die Modell-ID ausgewählt (zum Beispiel `v3.1-20260211` für `tripo/v3.1-20260211-multiview-to-model`). Es wird empfohlen, sie wegzulassen. Eine angegebene Version muss die Version der ID in Tripos eigener Schreibweise nennen (zum Beispiel `P2-20260801` für `tripo/p2-20260801-multiview-to-model`), nicht die Kleinschreibung, die die ID verwendet.

model_seed

integer

orientation

string

Standard:"\"default\""

pbr

boolean

Standard:"true"

quad

boolean

Standard:"false"

smart_low_poly

boolean

Standard:"false"

texture

boolean

Standard:"true"

texture_alignment

string

Standard:"\"original_image\""

texture_quality

string

Standard:"\"standard\""

texture_seed

integer

Generiert aus dem Schema, das Router unter `GET /v2/models/tripo/p1-20260311-multiview-to-model/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

integer

erforderlich

Der Envelope-Code von Tripo; 0 bei Erfolg.Mögliche Werte: `0`

data

object

erforderlich

data.completed_at

string

data.created_at

string

erforderlich

data.credits_consumed

number

Tatsächlich von der Aufgabe verbrauchte Credits. Vorhanden, sobald der Status abgeschlossen ist; 0 bei fehlgeschlagenen Aufgaben.

data.error_code

integer

data.error_message

string

data.output

object

erforderlich

data.progress

integer

erforderlich

Bereich: `0` bis `100`

data.status

string

erforderlich

Mögliche Werte: `success`

data.task_id

string

erforderlich

data.type

string

erforderlich

## Beispiele

### Eingaben
    
    
    {
      "inputs": [
        "https://example.invalid/tripo/front.png",
        "",
        "https://example.invalid/tripo/back.png",
        ""
      ]
    }
    

### Ausgaben
    
    
    {
      "code": 0,
      "data": {
        "completed_at": "2026-01-01T00:01:00Z",
        "created_at": "2026-01-01T00:00:00Z",
        "credits_consumed": 30,
        "output": {
          "model_url": "https://example.invalid/tripo/out.glb",
          "rendered_image_url": "https://example.invalid/tripo/preview.webp"
        },
        "progress": 100,
        "status": "success",
        "task_id": "t-1",
        "type": "text_to_model"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/tripo/p1-20260311-multiview-to-model/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/tripo/p1-20260311-multiview-to-model/code)

[P1 20260311 Image To Model](https://docs.comfy.org/de/development/comfy-router/models/tripo/p1-20260311-image-to-model/code)[P1 20260311 Text To Model](https://docs.comfy.org/de/development/comfy-router/models/tripo/p1-20260311-text-to-model/code)
