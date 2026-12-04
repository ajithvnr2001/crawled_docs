---
url: https://docs.comfy.org/de/development/comfy-router/models/veed/lipsync-2-0/code/
title: Lipsync 2.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:23.150198+00:00
---

# Lipsync 2.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/veed/lipsync-2-0/code/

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

# Lipsync 2.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

veed/lipsync-2.0 über Comfy Router aufrufen: Endpoint, Anfrageform und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `veed/lipsync-2.0`, bereitgestellt von Comfy Router von Veed. **Eingabe:** Video, Audio · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `veed/lipsync-2.0` **Endpunkt:** `POST https://api.comfy.org/v2/models/veed/lipsync-2.0`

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
            "veed/lipsync-2.0",
            {
                "audio_url": "https://static-assets.veed.io/api-examples/lipsyncv2-input.mp3",
                "video_url": "https://static-assets.veed.io/api-examples/lipsyncv2-input.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("veed/lipsync-2.0", {
      audio_url: "https://static-assets.veed.io/api-examples/lipsyncv2-input.mp3",
      video_url: "https://static-assets.veed.io/api-examples/lipsyncv2-input.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/veed/lipsync-2.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://static-assets.veed.io/api-examples/lipsyncv2-input.mp3\", \"video_url\": \"https://static-assets.veed.io/api-examples/lipsyncv2-input.mp4\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/veed/lipsync-2.0/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wird, und das Ergebnis wird abgeholt, sobald es bereit ist, von diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "veed/lipsync-2.0",
                {
                    "audio_url": "https://static-assets.veed.io/api-examples/lipsyncv2-input.mp3",
                    "video_url": "https://static-assets.veed.io/api-examples/lipsyncv2-input.mp4",
                },
            )
            print("request_id:", handle.request_id)  # with the model ID, all another process needs
    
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("veed/lipsync-2.0", {
      audio_url: "https://static-assets.veed.io/api-examples/lipsyncv2-input.mp3",
      video_url: "https://static-assets.veed.io/api-examples/lipsyncv2-input.mp4",
    });
    console.log("requestId:", handle.requestId); // with the model ID, all another process needs
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/veed/lipsync-2.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://static-assets.veed.io/api-examples/lipsyncv2-input.mp3\", \"video_url\": \"https://static-assets.veed.io/api-examples/lipsyncv2-input.mp4\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veed/lipsync-2.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/veed/lipsync-2.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

audio_url

string

erforderlich

Öffentliche http(s)-URL der neuen Audiospur, auf die das Video lippensynchron gelegt werden soll. Wird mit 400 abgelehnt, wenn das Audio länger als die maximale Eingabelänge pro Aufruf ist.

video_url

string

erforderlich

Öffentliche http(s)-URL des Quellvideos mit einem Sprecher.

Generiert aus dem Schema, das Router unter `GET /v2/models/veed/lipsync-2.0/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

data

object

data.credits_charged

integer

Von VEED für die Aufgabe berechnete Credits. Vorhanden, sobald die Aufgabe COMPLETED ist.

data.credits_estimated

integer

Von VEED vor der Ausführung der Aufgabe angegebene Credits. Nur in der Antwort auf das Absenden vorhanden.

data.error

object

Informationen zum Fehlschlag. Vorhanden, sobald die Aufgabe FAILED ist.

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

Die erzeugten Medien. Vorhanden, sobald die Aufgabe COMPLETED ist. Video-Routen liefern `video`, Clean Audio liefert `audio` und Video Background Removal liefert `files`.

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

Ausgabe von Video Background Removal. Ein WebM mit Alpha für `vp9` oder das RGB-Video und eine Alpha-Maske für `h264`.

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
      "audio_url": "https://static-assets.veed.io/api-examples/lipsyncv2-input.mp3",
      "video_url": "https://static-assets.veed.io/api-examples/lipsyncv2-input.mp4"
    }
    

### Ausgaben
    
    
    {
      "data": {
        "credits_charged": 31,
        "job_id": "33250068-033e-4aa6-a4b5-a0de6e3bdc95",
        "result": {
          "video": {
            "content_type": "video/mp4",
            "url": "https://example.invalid/veed/video.mp4"
          }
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/veed/lipsync-2-0/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/veed/lipsync-2-0/code)

[Fabric H3](https://docs.comfy.org/de/development/comfy-router/models/veed/fabric-h3/code)[Video Background Removal Fast](https://docs.comfy.org/de/development/comfy-router/models/veed/video-background-removal-fast/code)
