---
url: https://docs.comfy.org/de/development/comfy-router/models/meshy/animations/code/
title: Animationen mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:10.717177+00:00
---

# Animationen mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meshy/animations/code/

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



Meshy

# Animationen mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie meshy/animations über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `meshy/animations`, bereitgestellt von Comfy Router aus Meshy. **Eingabe:** 3D · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `meshy/animations` **Endpunkt:** `POST https://api.comfy.org/v2/models/meshy/animations`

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
            "meshy/animations",
            {
                "action_id": 92,
                "post_process": {
                    "fps": 60,
                    "operation_type": "change_fps",
                },
                "rig_task_id": "0193abcd-0000-0000-0000-000000000000",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("meshy/animations", {
      action_id: 92,
      post_process: {
        fps: 60,
        operation_type: "change_fps",
      },
      rig_task_id: "0193abcd-0000-0000-0000-000000000000",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/animations \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"action_id\": 92, \"post_process\": {\"fps\":60,\"operation_type\":\"change_fps\"}, \"rig_task_id\": \"0193abcd-0000-0000-0000-000000000000\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meshy/animations/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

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
                "meshy/animations",
                {
                    "action_id": 92,
                    "post_process": {
                        "fps": 60,
                        "operation_type": "change_fps",
                    },
                    "rig_task_id": "0193abcd-0000-0000-0000-000000000000",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("meshy/animations", {
      action_id: 92,
      post_process: {
        fps: 60,
        operation_type: "change_fps",
      },
      rig_task_id: "0193abcd-0000-0000-0000-000000000000",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meshy/animations/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"action_id\": 92, \"post_process\": {\"fps\":60,\"operation_type\":\"change_fps\"}, \"rig_task_id\": \"0193abcd-0000-0000-0000-000000000000\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/animations/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange er noch läuft.
    curl https://api.comfy.org/v2/models/meshy/animations/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

action_id

integer

erforderlich

Die Kennung der anzuwendenden Animationsaktion.

post_process

object

Parameter für die Nachbearbeitung von Animationsdateien.

post_process.fps

integer

Standard:"30"

Die Ziel-Bildrate. Standard ist 30. Gilt nur, wenn operation_type gleich change_fps ist.Mögliche Werte: `24`, `25`, `30`, `60`

post_process.operation_type

string

erforderlich

Der Typ der auszuführenden Operation.Mögliche Werte: `change_fps`, `fbx2usdz`, `extract_armature`

rig_task_id

string

erforderlich

Die ID einer erfolgreich abgeschlossenen Rigging-Aufgabe (aus POST /openapi/v1/rigging). Die Figur aus dieser Aufgabe wird animiert.

Generiert aus dem Schema, das Router unter `GET /v2/models/meshy/animations/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created_at

integer

Zeitstempel der Erstellung der Aufgabe in Millisekunden.Format: `int64`

expires_at

integer

Zeitstempel des Ablaufs des Aufgabenergebnisses in Millisekunden.Format: `int64`

finished_at

integer

Zeitstempel des Abschlusses der Aufgabe in Millisekunden. 0, wenn nicht abgeschlossen.Format: `int64`

id

string

erforderlich

Eindeutige Kennung der Aufgabe.

preceding_tasks

integer

Die Anzahl der vorangehenden Aufgaben. Nur aussagekräftig, wenn status gleich PENDING ist.

progress

integer

Fortschritt der Aufgabe (0-100).Bereich: `0` bis `100`

result

object

Enthält die URLs der Ausgabeanimation, wenn die Aufgabe SUCCEEDED ist.

result.animation_fbx_url

string

Herunterladbare URL für die Animation im FBX-Format.

result.animation_glb_url

string

Herunterladbare URL für die Animation im GLB-Format.

result.processed_animation_fps_fbx_url

string

Herunterladbare URL für die Animation mit geänderter Bildrate im FBX-Format.

result.processed_armature_fbx_url

string

Herunterladbare URL für das verarbeitete Skelett (Armature) im FBX-Format.

result.processed_usdz_url

string

Herunterladbare URL für die verarbeitete Animation im USDZ-Format.

started_at

integer

Zeitstempel des Starts der Aufgabe in Millisekunden. 0, wenn nicht gestartet.Format: `int64`

status

string

erforderlich

Mögliche Werte: `SUCCEEDED`

task_error

object

Fehlerobjekt, das die Fehlermeldung enthält, wenn die Aufgabe fehlgeschlagen ist.

task_error.message

string

Detaillierte Fehlermeldung.

type

string

Typ der Animation-Aufgabe.Mögliche Werte: `animate`

## Beispiele

### Eingaben
    
    
    {
      "action_id": 92,
      "post_process": {
        "fps": 60,
        "operation_type": "change_fps"
      },
      "rig_task_id": "0193abcd-0000-0000-0000-000000000000"
    }
    

### Ausgaben
    
    
    {
      "created_at": 1767225600000,
      "expires_at": 1767830400000,
      "finished_at": 1767225648000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "progress": 100,
      "result": {
        "animation_fbx_url": "https://example.invalid/meshy/animations/animation.fbx",
        "animation_glb_url": "https://example.invalid/meshy/animations/animation.glb"
      },
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "type": "animate"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meshy/animations/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meshy/animations/code)

[Uni 1](https://docs.comfy.org/de/development/comfy-router/models/luma_2/uni-1/code)[Meshy 6](https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-6/code)
