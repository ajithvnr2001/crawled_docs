---
url: https://docs.comfy.org/de/development/comfy-router/models/meshy/rigging/code/
title: Rigging mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:11.090152+00:00
---

# Rigging mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meshy/rigging/code/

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

# Rigging mit Comfy Router verwenden

Seite kopierenSeite kopieren

meshy/rigging über Comfy Router aufrufen: Endpoint, Aufbau der Anfrage und Antwort des Routers.

Seite kopierenSeite kopieren

API-Referenz für `meshy/rigging`, bereitgestellt von Comfy Router von Meshy. **Eingabe:** 3D · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet führt denselben Aufruf über reines HTTP aus. **Modell-ID:** `meshy/rigging` **Endpunkt:** `POST https://api.comfy.org/v2/models/meshy/rigging`

  * Auf das Ergebnis warten

  * Absenden und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "meshy/rigging",
            {
                "height_meters": 1.8,
                "input_task_id": "0193abcd-0000-0000-0000-000000000000",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("meshy/rigging", {
      height_meters: 1.8,
      input_task_id: "0193abcd-0000-0000-0000-000000000000",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/rigging \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"height_meters\": 1.8, \"input_task_id\": \"0193abcd-0000-0000-0000-000000000000\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meshy/rigging/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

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
                "meshy/rigging",
                {
                    "height_meters": 1.8,
                    "input_task_id": "0193abcd-0000-0000-0000-000000000000",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("meshy/rigging", {
      height_meters: 1.8,
      input_task_id: "0193abcd-0000-0000-0000-000000000000",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meshy/rigging/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"height_meters\": 1.8, \"input_task_id\": \"0193abcd-0000-0000-0000-000000000000\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/rigging/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/meshy/rigging/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

height_meters

number

Standard:"1.7"

Die ungefähre Höhe des Charaktermodells in Metern. Muss eine positive Zahl sein.Bereich: `0` bis `…`

include_fingers

boolean

Standard:"false"

Ob den Händen des Charakters Fingerknochen hinzugefügt werden. Nur Biped-Rig; mit texture_image_url, einem Quadruped-Rig oder einer input_task_id mit Quad-Topologie lehnt Meshy die Anfrage mit 400 ab, und ein Modell, das nur ohne Finger geriggt werden kann, mit 422 (keine Abrechnung). Fingerknochen ändern nichts an den Credit-Kosten. Standardwert ist false.

input_task_id

string

Die Eingabe-Aufgabe, die geriggt werden soll. Erforderlich, wenn model_url nicht angegeben ist.

model_url

string

Eine öffentlich erreichbare URL oder Data-URI zu einer texturierten humanoiden GLB-Datei. Erforderlich, wenn input_task_id nicht angegeben ist.

skeleton_template

string

Standard:"\"meshyrig\""

Das Skelett für den geriggten Charakter, das dessen Knochennamen und Hierarchie festlegt. Nur Biped-Rig. Bei einem anderen Wert als meshyrig (oder include_fingers true) liegen die Ausgabedateien in Metern vor und verwenden die Knochen dieses Skeletts statt der standardmäßigen 24-Knochen-Dateien von meshyrig in Zentimetern; eine Animationsaufgabe, die aus diesem Rig erstellt wird, verwendet dasselbe Skelett. Jeder andere Wert wird abgelehnt. Standardwert ist meshyrig.Mögliche Werte: `meshyrig`, `mixamo`, `ue5_mannequin`, `max_biped`, `unity_humanoid`, `maya_human_ik`, `blender_rigify_basic_human`, `cc5_hd_neutral_base`, `daz_genesis9`

texture_image_url

string

Die UV-entfaltete Grundfarben-Textur des Modells. Öffentlich erreichbare URL oder Data-URI. Unterstützt das Format .png.

Generiert aus dem Schema, das der Router unter `GET /v2/models/meshy/rigging/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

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

Die Anzahl der vorangehenden Aufgaben. Nur aussagekräftig, wenn status PENDING ist.

progress

integer

Fortschritt der Aufgabe (0-100). 0, wenn nicht gestartet, 100, wenn erfolgreich.Bereich: `0` bis `100`

result

object

Enthält die URLs der Ausgabe-Assets, wenn die Aufgabe SUCCEEDED ist.

result.basic_animations

object

Enthält URLs für Standardanimationen.

result.basic_animations.running_armature_glb_url

string

Herunterladbare URL für das Armature der Laufanimation im GLB-Format.

result.basic_animations.running_fbx_url

string

Herunterladbare URL für die Laufanimation im FBX-Format (mit Skin).

result.basic_animations.running_glb_url

string

Herunterladbare URL für die Laufanimation im GLB-Format (mit Skin).

result.basic_animations.walking_armature_glb_url

string

Herunterladbare URL für das Armature der Gehanimation im GLB-Format.

result.basic_animations.walking_fbx_url

string

Herunterladbare URL für die Gehanimation im FBX-Format (mit Skin).

result.basic_animations.walking_glb_url

string

Herunterladbare URL für die Gehanimation im GLB-Format (mit Skin).

result.rigged_character_fbx_url

string

Herunterladbare URL für den geriggten Charakter im FBX-Format.

result.rigged_character_glb_url

string

Herunterladbare URL für den geriggten Charakter im GLB-Format.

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

Typ der Rigging-Aufgabe.Mögliche Werte: `rig`

## Beispiele

### Eingaben
    
    
    {
      "height_meters": 1.8,
      "input_task_id": "0193abcd-0000-0000-0000-000000000000"
    }
    

### Ausgaben
    
    
    {
      "created_at": 1767225600000,
      "expires_at": 1767830400000,
      "finished_at": 1767225712000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "progress": 100,
      "result": {
        "basic_animations": {
          "running_glb_url": "https://example.invalid/meshy/rigging/running.glb",
          "walking_glb_url": "https://example.invalid/meshy/rigging/walking.glb"
        },
        "rigged_character_fbx_url": "https://example.invalid/meshy/rigging/character.fbx",
        "rigged_character_glb_url": "https://example.invalid/meshy/rigging/character.glb"
      },
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "type": "rig"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meshy/rigging/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meshy/rigging/code)

[Remesh](https://docs.comfy.org/de/development/comfy-router/models/meshy/remesh/code)[MiniMax H3 Image Highspeed](https://docs.comfy.org/de/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)
