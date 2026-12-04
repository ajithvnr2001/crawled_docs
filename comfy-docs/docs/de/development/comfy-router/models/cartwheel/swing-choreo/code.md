---
url: https://docs.comfy.org/de/development/comfy-router/models/cartwheel/swing-choreo/code/
title: Swing Choreo mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:03.151620+00:00
---

# Swing Choreo mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/cartwheel/swing-choreo/code/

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



Cartwheel

# Swing Choreo mit Comfy Router verwenden

Seite kopierenSeite kopieren

cartwheel/swing-choreo über Comfy Router aufrufen: Endpoint, Form der Anfrage und die vom Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `cartwheel/swing-choreo`, bereitgestellt von Comfy Router aus Cartwheel. **Eingabe:** Text · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `cartwheel/swing-choreo` **Endpunkt:** `POST https://api.comfy.org/v2/models/cartwheel/swing-choreo`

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
            "cartwheel/swing-choreo",
            {
                "exportSettings": {
                    "characterID": "char-upload-MHR",
                    "exportType": "glb",
                    "forward": "-Z",
                    "frameRate": 30,
                    "frameStepSize": 1,
                    "up": "Y",
                },
                "prompts": ["two dancers spin and bow"],
                "swingChoreoProperties": {
                    "duration": 8,
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("cartwheel/swing-choreo", {
      exportSettings: {
        characterID: "char-upload-MHR",
        exportType: "glb",
        forward: "-Z",
        frameRate: 30,
        frameStepSize: 1,
        up: "Y",
      },
      prompts: ["two dancers spin and bow"],
      swingChoreoProperties: {
        duration: 8,
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/cartwheel/swing-choreo \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"exportSettings\": {\"characterID\":\"char-upload-MHR\",\"exportType\":\"glb\",\"forward\":\"-Z\",\"frameRate\":30,\"frameStepSize\":1,\"up\":\"Y\"}, \"prompts\": [\"two dancers spin and bow\"], \"swingChoreoProperties\": {\"duration\":8}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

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
                "cartwheel/swing-choreo",
                {
                    "exportSettings": {
                        "characterID": "char-upload-MHR",
                        "exportType": "glb",
                        "forward": "-Z",
                        "frameRate": 30,
                        "frameStepSize": 1,
                        "up": "Y",
                    },
                    "prompts": ["two dancers spin and bow"],
                    "swingChoreoProperties": {
                        "duration": 8,
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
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
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("cartwheel/swing-choreo", {
      exportSettings: {
        characterID: "char-upload-MHR",
        exportType: "glb",
        forward: "-Z",
        frameRate: 30,
        frameStepSize: 1,
        up: "Y",
      },
      prompts: ["two dancers spin and bow"],
      swingChoreoProperties: {
        duration: 8,
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"exportSettings\": {\"characterID\":\"char-upload-MHR\",\"exportType\":\"glb\",\"forward\":\"-Z\",\"frameRate\":30,\"frameStepSize\":1,\"up\":\"Y\"}, \"prompts\": [\"two dancers spin and bow\"], \"swingChoreoProperties\": {\"duration\":8}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die von jeder Antwort genannte Retry-After-Dauer in Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/cartwheel/swing-choreo/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

exportSettings

object

erforderlich

Exportformat der generierten Bewegung.

exportSettings.characterID

string

erforderlich

Charakter, auf den die Bewegung exportiert wird, zum Beispiel `char-upload-MHR`.

exportSettings.exportType

string

erforderlich

Exportformat, zum Beispiel `glb` oder `fbx-blender`.

exportSettings.forward

string

erforderlich

Vorwärtsachse, zum Beispiel `-Z`.

exportSettings.frameRate

number

erforderlich

Bildrate beim Export, zum Beispiel 24, 30, 60 oder 120.

exportSettings.frameStepSize

number

erforderlich

Schrittgröße in Frames, üblicherweise 1.

exportSettings.includeMesh

boolean

Schließt das Mesh des Charakters in den Export ein.

exportSettings.keyframeCleaning

string

`none`, `reduce` oder `simplify`.

exportSettings.moveInPlace

boolean

Hält den Charakter an Ort und Stelle.

exportSettings.restPose

boolean

Stellt die Ruhepose als Frame 0 voran. Standardwert ist true.

exportSettings.up

string

erforderlich

Aufwärtsachse, zum Beispiel `Y`.

prompts

string[]

erforderlich

Genau ein Prompt mit mindestens einem Zeichen, das kein Leerzeichen ist.

requestedModel

string

Lassen Sie es weg oder senden Sie null, wenn Sie Comfy Router verwenden; die Modell-ID wählt `swing_choreo`.

swingChoreoProperties

object

erforderlich

Einstellungen für Swing Choreo.

swingChoreoProperties.duration

integer

erforderlich

Szenenlänge in ganzen Sekunden, 5 bis 15.Bereich: `5` bis `15`

Generiert aus dem Schema, das Router unter `GET /v2/models/cartwheel/swing-choreo/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

items

object[]

Eine generierte Bewegung mit ihren Actor-Exporten.

items[].cameraFbxURL

string

Aufgezeichnete Kamera-FBX, 1 Stunde gültig.

items[].durationSeconds

number

Geplante Szenenlänge von Swing Choreo in Sekunden, zum Beispiel 7.416667. Sie kann von der angeforderten Dauer abweichen.

items[].errorMessage

string

items[].exportFilenames

string[]

items[].exportURLs

string[]

Ein Export pro Actor, in der Reihenfolge der Actors. 1 Stunde gültig.

items[].jobID

string

items[].outputs

object[]

Swing Choreo Actors in der Reihenfolge.

items[].outputs[].actorIndex

integer

items[].outputs[].bvhURL

string

items[].outputs[].exportFilename

string

items[].outputs[].exportURL

string

items[].outputs[].mhrFbxURL

string

items[].sourceVideoMediaID

string

items[].status

string

`QUEUED`, `GENERATING`, `COMPLETED`, `FAILED` oder `FLAGGED`.

items[].studioPreviewURL

string

MP4-Vorschau, 12 Stunden gültig.

items[].title

string

nextToken

string

Vorhanden, wenn weitere Seiten existieren.

## Beispiele

### Eingaben
    
    
    {
      "exportSettings": {
        "characterID": "char-upload-MHR",
        "exportType": "glb",
        "forward": "-Z",
        "frameRate": 30,
        "frameStepSize": 1,
        "up": "Y"
      },
      "prompts": [
        "two dancers spin and bow"
      ],
      "swingChoreoProperties": {
        "duration": 8
      }
    }
    

### Ausgaben
    
    
    {
      "items": [
        {
          "exportFilenames": [
            "actor0.glb"
          ],
          "exportURLs": [
            "https://example.invalid/cartwheel/actor0.glb"
          ],
          "jobID": "job-1",
          "status": "COMPLETED",
          "studioPreviewURL": "https://example.invalid/cartwheel/preview.mp4",
          "title": "a person waves with the right hand"
        }
      ]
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/cartwheel/swing-choreo/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/cartwheel/swing-choreo/code)

[Omnihuman 2.0](https://docs.comfy.org/de/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code)[Swing Sketch](https://docs.comfy.org/de/development/comfy-router/models/cartwheel/swing-sketch/code)
