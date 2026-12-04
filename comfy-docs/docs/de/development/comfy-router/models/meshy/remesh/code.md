---
url: https://docs.comfy.org/de/development/comfy-router/models/meshy/remesh/code/
title: Remesh mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:11.568841+00:00
---

# Remesh mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meshy/remesh/code/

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

# Remesh mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie meshy/remesh über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `meshy/remesh` von Meshy, bereitgestellt von Comfy Router. **Eingabe:** 3D · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `meshy/remesh` **Endpunkt:** `POST https://api.comfy.org/v2/models/meshy/remesh`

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
            "meshy/remesh",
            {
                "input_task_id": "0193abcd-0000-0000-0000-000000000000",
                "origin_at": "bottom",
                "resize_height": 1,
                "target_formats": ["glb", "fbx"],
                "target_polycount": 50000,
                "topology": "quad",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("meshy/remesh", {
      input_task_id: "0193abcd-0000-0000-0000-000000000000",
      origin_at: "bottom",
      resize_height: 1,
      target_formats: ["glb", "fbx"],
      target_polycount: 50000,
      topology: "quad",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/remesh \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"0193abcd-0000-0000-0000-000000000000\", \"origin_at\": \"bottom\", \"resize_height\": 1, \"target_formats\": [\"glb\",\"fbx\"], \"target_polycount\": 50000, \"topology\": \"quad\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meshy/remesh/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erklärt Status, Abbruch und Abholung im Detail.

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
                "meshy/remesh",
                {
                    "input_task_id": "0193abcd-0000-0000-0000-000000000000",
                    "origin_at": "bottom",
                    "resize_height": 1,
                    "target_formats": ["glb", "fbx"],
                    "target_polycount": 50000,
                    "topology": "quad",
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage wirft hier den typisierten Router-Fehler.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("meshy/remesh", {
      input_task_id: "0193abcd-0000-0000-0000-000000000000",
      origin_at: "bottom",
      resize_height: 1,
      target_formats: ["glb", "fbx"],
      target_polycount: 50000,
      topology: "quad",
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meshy/remesh/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"0193abcd-0000-0000-0000-000000000000\", \"origin_at\": \"bottom\", \"resize_height\": 1, \"target_formats\": [\"glb\",\"fbx\"], \"target_polycount\": 50000, \"topology\": \"quad\"}"
    
    # 2. Pollen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden abwarten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/remesh/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/meshy/remesh/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

convert_format_only

boolean

Standard:"false"

Wenn true, wird nur das Format der Eingabemodell-Datei geändert; andere Eingaben wie topology, resize_height und target_polycount werden ignoriert.

input_task_id

string

Die ID der abgeschlossenen Image to 3D- oder Text to 3D-Aufgabe, die Sie remeshen möchten. Erforderlich, wenn model_url nicht angegeben ist.

model_url

string

Eine öffentlich zugängliche URL oder ein Daten-URI zu einem 3D-Modell. Unterstützte Formate: glb, gltf, obj, fbx, stl. Erforderlich, wenn input_task_id nicht angegeben ist.

origin_at

string

Position des Ursprungs.Mögliche Werte: `bottom`, `center`, “

resize_height

number

Standard:"0"

Ändert die Größe des Modells auf eine bestimmte Höhe in Metern. 0 bedeutet keine Größenänderung.

target_formats

`glb`, `fbx`, `obj`, `usdz`, `blend`, `stl`[]

Standard:"[\"glb\"]"

Eine Liste der Zielformate für das Remesh-Modell.

target_polycount

integer

Standard:"30000"

Geben Sie die Zielanzahl der Polygone im generierten Modell an. Der gültige Bereich liegt zwischen 100 und 300.000.Bereich: `100` bis `300000`

topology

string

Standard:"\"triangle\""

Geben Sie die Topologie des generierten Modells an.Mögliche Werte: `quad`, `triangle`

Generiert aus dem Schema, das der Router unter `GET /v2/models/meshy/remesh/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created_at

integer

Zeitstempel der Erstellung der Aufgabe in Millisekunden.Format: `int64`

finished_at

integer

Zeitstempel der Beendigung der Aufgabe in Millisekunden. 0, wenn nicht abgeschlossen.Format: `int64`

id

string

erforderlich

Eindeutige Kennung der Aufgabe.

model_urls

object

Herunterladbare URLs zu den 3D-Modell-Dateien aus dem Remesh.

model_urls.blend

string

Herunterladbare URL zur Blender-Datei.

model_urls.fbx

string

Herunterladbare URL zur FBX-Datei.

model_urls.glb

string

Herunterladbare URL zur GLB-Datei.

model_urls.obj

string

Herunterladbare URL zur OBJ-Datei.

model_urls.stl

string

Herunterladbare URL zur STL-Datei.

model_urls.usdz

string

Herunterladbare URL zur USDZ-Datei.

preceding_tasks

integer

Die Anzahl der vorhergehenden Aufgaben. Nur aussagekräftig, wenn der Status PENDING ist.

progress

integer

Fortschritt der Aufgabe. 0, wenn nicht gestartet, 100 bei Erfolg.Bereich: `0` bis `100`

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

Typ der Remesh-Aufgabe.Mögliche Werte: `remesh`

## Beispiele

### Eingaben
    
    
    {
      "input_task_id": "0193abcd-0000-0000-0000-000000000000",
      "origin_at": "bottom",
      "resize_height": 1,
      "target_formats": [
        "glb",
        "fbx"
      ],
      "target_polycount": 50000,
      "topology": "quad"
    }
    

### Ausgaben
    
    
    {
      "created_at": 1767225600000,
      "finished_at": 1767225663000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "model_urls": {
        "fbx": "https://example.invalid/meshy/remesh/model.fbx",
        "glb": "https://example.invalid/meshy/remesh/model.glb",
        "obj": "https://example.invalid/meshy/remesh/model.obj"
      },
      "progress": 100,
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "type": "remesh"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meshy/remesh/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meshy/remesh/code)

[Relief](https://docs.comfy.org/de/development/comfy-router/models/meshy/relief/code)[Rigging](https://docs.comfy.org/de/development/comfy-router/models/meshy/rigging/code)
