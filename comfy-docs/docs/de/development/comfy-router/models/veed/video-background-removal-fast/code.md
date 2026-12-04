---
url: https://docs.comfy.org/de/development/comfy-router/models/veed/video-background-removal-fast/code/
title: Video Background Removal Fast mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:23.059392+00:00
---

# Video Background Removal Fast mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/veed/video-background-removal-fast/code/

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



Veed

# Video Background Removal Fast mit Comfy Router verwenden

Seite kopierenSeite kopieren

veed/video-background-removal-fast über Comfy Router aufrufen: Endpoint, Anfrageform und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `veed/video-background-removal-fast` von Veed, bereitgestellt von Comfy Router. **Eingabe:** Video · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `veed/video-background-removal-fast` **Endpunkt:** `POST https://api.comfy.org/v2/models/veed/video-background-removal-fast`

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
            "veed/video-background-removal-fast",
            {
                "output_codec": "vp9",
                "refine_foreground_edges": True,
                "subject_is_person": True,
                "video_url": "https://static-assets.veed.io/api-examples/bg-v2v-input.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("veed/video-background-removal-fast", {
      output_codec: "vp9",
      refine_foreground_edges: true,
      subject_is_person: true,
      video_url: "https://static-assets.veed.io/api-examples/bg-v2v-input.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/veed/video-background-removal-fast \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"output_codec\": \"vp9\", \"refine_foreground_edges\": true, \"subject_is_person\": true, \"video_url\": \"https://static-assets.veed.io/api-examples/bg-v2v-input.mp4\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/veed/video-background-removal-fast/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung Schritt für Schritt.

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
                "veed/video-background-removal-fast",
                {
                    "output_codec": "vp9",
                    "refine_foreground_edges": True,
                    "subject_is_person": True,
                    "video_url": "https://static-assets.veed.io/api-examples/bg-v2v-input.mp4",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("veed/video-background-removal-fast", {
      output_codec: "vp9",
      refine_foreground_edges: true,
      subject_is_person: true,
      video_url: "https://static-assets.veed.io/api-examples/bg-v2v-input.mp4",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Derselbe Wert, den models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/veed/video-background-removal-fast/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"output_codec\": \"vp9\", \"refine_foreground_edges\": true, \"subject_is_person\": true, \"video_url\": \"https://static-assets.veed.io/api-examples/bg-v2v-input.mp4\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veed/video-background-removal-fast/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/veed/video-background-removal-fast/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

output_codec

string

Standard:"\"vp9\""

Ausgabecodierung: vp9 (ein WebM mit Alpha) oder h264 (das RGB-Video und eine Alpha-Matte).

refine_foreground_edges

boolean

Standard:"true"

Verbessert die Qualität der Kanten des Motivs.

subject_is_person

boolean

Standard:"true"

Auf false setzen, wenn das Motiv keine Person ist.

video_url

string

erforderlich

Öffentliche http(s)-URL des Quellvideos.

Generiert aus dem Schema, das Router unter `GET /v2/models/veed/video-background-removal-fast/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

data

object

data.credits_charged

integer

Credits, die VEED für die Aufgabe berechnet hat. Vorhanden, sobald die Aufgabe den Status COMPLETED hat.

data.credits_estimated

integer

Credits, die VEED vor der Ausführung der Aufgabe angegeben hat. Nur in der Antwort auf das Absenden vorhanden.

data.error

object

Informationen zum Fehler. Vorhanden, sobald die Aufgabe den Status FAILED hat.

data.error.code

string

Maschinenlesbarer Fehlercode.

data.error.details

object[]

data.error.message

string

Für Menschen lesbare Fehlermeldung.

data.job_id

string

Job-ID, mit der der Status abgefragt wird.

data.result

object

Die erzeugten Medien. Vorhanden, sobald die Aufgabe den Status COMPLETED hat. Video-Routen liefern `video`, Clean Audio liefert `audio` und Video Background Removal liefert `files`.

data.result.audio

object

data.result.audio.content_type

string

MIME-Typ der Datei.

data.result.audio.file_name

string

Name der Datei.

data.result.audio.file_size

integer

Größe der Datei in Byte.Format: `int64`

data.result.audio.url

string

URL, von der die Datei heruntergeladen werden kann.

data.result.files

object[]

Ausgabe von Video Background Removal. Ein WebM mit Alpha bei `vp9` oder das RGB-Video und eine Alpha-Matte bei `h264`.

data.result.files[].content_type

string

MIME-Typ der Datei.

data.result.files[].file_name

string

Name der Datei.

data.result.files[].file_size

integer

Größe der Datei in Byte.Format: `int64`

data.result.files[].url

string

URL, von der die Datei heruntergeladen werden kann.

data.result.video

object

data.result.video.content_type

string

MIME-Typ der Datei.

data.result.video.file_name

string

Name der Datei.

data.result.video.file_size

integer

Größe der Datei in Byte.Format: `int64`

data.result.video.url

string

URL, von der die Datei heruntergeladen werden kann.

data.status

string

Status der Aufgabe: PROCESSING, COMPLETED, FAILED oder CANCELLED.

## Beispiele

### Eingaben
    
    
    {
      "output_codec": "vp9",
      "refine_foreground_edges": true,
      "subject_is_person": true,
      "video_url": "https://static-assets.veed.io/api-examples/bg-v2v-input.mp4"
    }
    

### Ausgaben
    
    
    {
      "data": {
        "credits_charged": 23,
        "job_id": "2a8065b6-9f4e-4132-bb7f-e99db65726bd",
        "result": {
          "files": [
            {
              "content_type": "application/octet-stream",
              "url": "https://example.invalid/veed/foreground.webm"
            }
          ]
        },
        "status": "COMPLETED"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/veed/video-background-removal-fast/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/veed/video-background-removal-fast/code)

[Lipsync 2.0](https://docs.comfy.org/de/development/comfy-router/models/veed/lipsync-2-0/code)[Video Background Removal Green Screen](https://docs.comfy.org/de/development/comfy-router/models/veed/video-background-removal-green-screen/code)
