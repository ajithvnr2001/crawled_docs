---
url: https://docs.comfy.org/de/development/comfy-router/models/veed/fabric-2-0/code/
title: Fabric 2.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:31.271717+00:00
---

# Fabric 2.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/veed/fabric-2-0/code/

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

# Fabric 2.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie veed/fabric-2.0 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router liefert.

Seite kopierenSeite kopieren

API-Referenz für `veed/fabric-2.0`, bereitgestellt von Comfy Router von Veed. **Eingabe:** Bild, Audio · **Ausgabe:** Video + Audio

Dieses Modell ist nur über die Warteschlange verfügbar. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/veed/fabric-2.0/requests` und fragen Sie das Ergebnis ab, wie die Snippets unten zeigen. Die synchrone Route (`POST /v2/models/veed/fabric-2.0`) antwortet mit `403` / `not_enabled`. Die [Auslieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `veed/fabric-2.0` **Endpunkt:** `POST https://api.comfy.org/v2/models/veed/fabric-2.0/requests` Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen.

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
                "veed/fabric-2.0",
                {
                    "audio_url": "https://static-assets.veed.io/api-examples/fabric-input.mp3",
                    "image_url": "https://static-assets.veed.io/api-examples/fabric-input.png",
                    "resolution": "720p",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Nutzlast des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("veed/fabric-2.0", {
      audio_url: "https://static-assets.veed.io/api-examples/fabric-input.mp3",
      image_url: "https://static-assets.veed.io/api-examples/fabric-input.png",
      resolution: "720p",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/veed/fabric-2.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://static-assets.veed.io/api-examples/fabric-input.mp3\", \"image_url\": \"https://static-assets.veed.io/api-examples/fabric-input.png\", \"resolution\": \"720p\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden abwarten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veed/fabric-2.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/veed/fabric-2.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

audio_url

string

erforderlich

Öffentliche http(s)-URL der Sprachspur für das Lip-Sync. Das Video ist so lang wie das Audio, höchstens 5 Minuten; bei einer längeren Spur lässt VEED die Aufgabe mit `audio_too_long` fehlschlagen und berechnet nichts. Eine Videodatei wird abgelehnt, selbst wenn sie eine Audiospur enthält.

image_url

string

erforderlich

Öffentliche http(s)-URL des Bildes, das animiert werden soll. Das Bild benötigt ein klares Gesicht.

resolution

string

Optionale Ausgabeauflösung. VEED rendert 1080p, wenn sie fehlt. Der Preis pro Sekunde steigt mit der Auflösung.Mögliche Werte: `720p`, `1080p`, `2k`

Generiert aus dem Schema, das Router unter `GET /v2/models/veed/fabric-2.0/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

data

object

data.credits_charged

integer

Credits, die VEED für die Aufgabe abgerechnet hat. Vorhanden, sobald die Aufgabe COMPLETED ist.

data.credits_estimated

integer

Credits, die VEED vor dem Start der Aufgabe genannt hat. Nur in der Antwort auf das Absenden vorhanden.

data.error

object

Fehlerinformationen. Vorhanden, sobald die Aufgabe FAILED ist.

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

Größe der Datei in Bytes.Format: `int64`

data.result.audio.url

string

URL, von der die Datei heruntergeladen werden kann.

data.result.files

object[]

Ausgabe von Video Background Removal. Ein WebM mit Alpha für `vp9` oder das RGB-Video und eine Alpha-Matte für `h264`.

data.result.files[].content_type

string

MIME-Typ der Datei.

data.result.files[].file_name

string

Name der Datei.

data.result.files[].file_size

integer

Größe der Datei in Bytes.Format: `int64`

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

Größe der Datei in Bytes.Format: `int64`

data.result.video.url

string

URL, von der die Datei heruntergeladen werden kann.

data.status

string

Aufgabenstatus: PROCESSING, COMPLETED, FAILED oder CANCELLED.

## Beispiele

### Eingaben
    
    
    {
      "audio_url": "https://static-assets.veed.io/api-examples/fabric-input.mp3",
      "image_url": "https://static-assets.veed.io/api-examples/fabric-input.png",
      "resolution": "720p"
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

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/veed/fabric-2-0/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/veed/fabric-2-0/code)

[Fabric 1.0](https://docs.comfy.org/de/development/comfy-router/models/veed/fabric-1-0/code)[Fabric H3](https://docs.comfy.org/de/development/comfy-router/models/veed/fabric-h3/code)
