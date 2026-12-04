---
url: https://docs.comfy.org/de/development/comfy-router/models/tencent/hy-3d-3-6/code/
title: Hy 3D 3.6 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:21.459446+00:00
---

# Hy 3D 3.6 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/tencent/hy-3d-3-6/code/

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



Tencent

# Hy 3D 3.6 mit Comfy Router verwenden

Seite kopierenSeite kopieren

tencent/hy-3d-3.6 über Comfy Router aufrufen: Endpoint, Aufbau der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `tencent/hy-3d-3.6`, bereitgestellt von Comfy Router von Tencent. **Eingabe:** Text, Bild · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `tencent/hy-3d-3.6` **Endpunkt:** `POST https://api.comfy.org/v2/models/tencent/hy-3d-3.6`

  * Auf das Ergebnis warten

  * In Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "tencent/hy-3d-3.6",
            {
                "generate_type": "Geometry",
                "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("tencent/hy-3d-3.6", {
      generate_type: "Geometry",
      image_url: "https://example.invalid/tencent/hy-3d-3.6/input.png",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"generate_type\": \"Geometry\", \"image_url\": \"https://example.invalid/tencent/hy-3d-3.6/input.png\"}"
    

Derselbe Anfragekörper, gesendet an `POST https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgeholt. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "tencent/hy-3d-3.6",
                {
                    "generate_type": "Geometry",
                    "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server im Retry-After angegebene Wartezeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("tencent/hy-3d-3.6", {
      generate_type: "Geometry",
      image_url: "https://example.invalid/tencent/hy-3d-3.6/input.png",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server im Retry-After angegebene Wartezeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"generate_type\": \"Geometry\", \"image_url\": \"https://example.invalid/tencent/hy-3d-3.6/input.png\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

ao_strength

number

Stärke der Ambient Occlusion, 0 bis 1. Nur bei Multi-View-Eingabe. Standard 0.Bereich: `0` bis `1`

bake_lighting

boolean

True behält Beleuchtung und Schatten des Bildes bei. False entfernt sie. Nur bei Normal. Standard false.

enable_pbr

boolean

Liefert PBR-Texturergebnisse. Nur bei Normal. Standard false.

face_count

integer

Zielanzahl der Flächen. Standard 2000000.Bereich: `1000` bis `2000000`

face_strict_mode

boolean

True erzwingt die exakte Zielanzahl der Flächen. Andernfalls wird die Anzahl über den geometrischen Fehler angepasst.

generate_type

string

Normal (texturiertes Modell, Standard) oder Geometry (nur Geometrie). Groß- und Kleinschreibung wird unterschieden.Mögliche Werte: `Normal`, `Geometry`

image_base64

string

Base64-kodiertes Eingabebild. Gleiche Formate und Abmessungen wie bei image_url, bis zu 6 MB.

image_url

string

Bild-URL des Eingabebilds. JPG, PNG, JPEG oder WebP, 128 bis 5000 px pro Seite, unter 10 MB. Erforderlich als Vorderansicht zusammen mit multi_view_images.

model

string

Das auszuführende Modell. Auf der Comfy Router Route wird es über den Pfad (`/v2/models/tencent/{model}`) übergeben und kann weggelassen oder als null gesendet werden; Router schreibt das Modell aus dem Pfad nach der Validierung hier hinein.

multi_view_images

object[]

Zusätzliche Ansichten des Motivs, ein Bild pro Ansicht. Benötigt die Vorderansicht in image_url.

multi_view_images[].view_image_url

string

erforderlich

Bild-URL für diese Ansicht. JPG oder PNG

multi_view_images[].view_type

string

erforderlich

Die Ansicht. Eine von back, left, right, top, bottom, left_front, right_front. Jede Ansicht höchstens einmal

prompt

string

Text-to-3D-Prompt, bis zu 1024 UTF-8-Zeichen. Nicht zusammen mit einem Bild senden.

seam_less

boolean

True erzeugt weniger Nähte. False behält mehr Details. Nur bei Normal. Standard false.

style

string

Nur bei Texteingabe. Standard none.Mögliche Werte: `qinghuaci`, `china_style`, `sculpture`, `cartoon`, `cyberpunk`

tex_fmt

string

Texturformat. Nur bei Normal. Standard jpeg.Mögliche Werte: `png`, `jpeg`, `jpg`, `webp`

tex_res

string

Texturauflösung. Nur bei Normal. Standard 4k.Mögliche Werte: `2k`, `4k`, `8k`

Generiert aus dem Schema, das Router unter `GET /v2/models/tencent/hy-3d-3.6/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

completed_at

integer

Unix-Zeitstempel in SekundenFormat: `int64`

created_at

integer

Unix-Zeitstempel in SekundenFormat: `int64`

data

object[]

Ergebnisdateien einer abgeschlossenen Aufgabe

data[].preview_image_url

string

Bildvorschau-URL

data[].type

string

Dateityp, zum Beispiel obj oder glb

data[].url

string

Datei-URL, 24 Stunden gültig

error

object

Fehlerdetails. Nur bei einer fehlgeschlagenen Anfrage vorhanden

error.code

string

Fehlercode

error.message

string

Fehlermeldung

error.request_id

string

Eindeutige Anfrage-ID

error.type

string

Fehlertyp

id

string

Aufgaben-ID

object

string

Objekttyp. Der Wert ist 3d_job

request_id

string

Eindeutige Anfrage-ID

status

string

Aufgabenstatus. Einer von queued, in_progress, completed, failed

## Beispiele

### Eingaben
    
    
    {
      "generate_type": "Geometry",
      "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png"
    }
    

### Ausgaben
    
    
    {
      "completed_at": 1784884900,
      "created_at": 1784884760,
      "data": [
        {
          "preview_image_url": "https://example.invalid/tencent/hy-3d-3.6/preview_0.png",
          "type": "obj",
          "url": "https://example.invalid/tencent/hy-3d-3.6/model_0.zip"
        },
        {
          "preview_image_url": "https://example.invalid/tencent/hy-3d-3.6/preview_0.png",
          "type": "glb",
          "url": "https://example.invalid/tencent/hy-3d-3.6/model_0.glb"
        }
      ],
      "id": "1472100320",
      "object": "3d_job",
      "request_id": "ab3beaeb-b4aa-4387-b5aa-e2ec1bba4ef0",
      "status": "completed"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/tencent/hy-3d-3-6/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/tencent/hy-3d-3-6/code)

[Hunyuan Image 3.5](https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-image-3-5/code)[P1 20260311 Image To Model](https://docs.comfy.org/de/development/comfy-router/models/tripo/p1-20260311-image-to-model/code)
