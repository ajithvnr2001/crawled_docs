---
url: https://docs.comfy.org/de/development/comfy-router/models/meta/muse-video-2-0/code/
title: Muse Video 2.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:47.620170+00:00
---

# Muse Video 2.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meta/muse-video-2-0/code/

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



Meta

# Muse Video 2.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie meta/muse-video-2.0 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `meta/muse-video-2.0`, bereitgestellt über Comfy Router von Meta. **Eingabe:** Text, Bild, Video, Audio · **Ausgabe:** Video + Audio

Dieses Modell ist nur über die Warteschlange verfügbar. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/meta/muse-video-2.0/requests` ab und fragen Sie das Ergebnis ab, wie die Snippets unten zeigen. Die synchrone Route (`POST /v2/models/meta/muse-video-2.0`) antwortet mit `403` / `not_enabled`. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `meta/muse-video-2.0` **Endpunkt:** `POST https://api.comfy.org/v2/models/meta/muse-video-2.0/requests` Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "meta/muse-video-2.0",
                {
                    "duration": 4,
                    "prompt": "A paper boat drifts down a rain-filled street, close-up, soft light",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("meta/muse-video-2.0", {
      duration: 4,
      prompt: "A paper boat drifts down a rain-filled street, close-up, soft light",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Der Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meta/muse-video-2.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 4, \"prompt\": \"A paper boat drifts down a rain-filled street, close-up, soft light\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meta/muse-video-2.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/meta/muse-video-2.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

duration

integer

Ausgabelänge in ganzen Sekunden, 4 bis 30. Standardwert ist 10

model

string

Modell-ID, muse-video-2.0. Auf der Comfy Router-Route wird sie aus dem Pfad übernommen und kann weggelassen werden

previous_video

object

Ein Eingabevideo. Setzen Sie genau eines von video_url oder video_id

previous_video.video_id

string

Die id eines früher von Ihnen erstellten Videos

previous_video.video_url

string

Die URL eines MP4- oder MOV-Eingabevideos

prompt

string

erforderlich

Textbeschreibung des Videos. Benennen Sie Referenzen als @Image1, @Video1 und @Audio1

ratio

string

Seitenverhältnis: 16:9, 9:16, 4:3, 3:4, 1:1 oder 21:9. Standardwert ist 16:9

reference_audios

object[]

Referenz-Audioclips, bis zu 5. Jedes Element hat audio_url

reference_audios[].audio_url

string

Die URL oder base64-Daten-URL eines Eingabe-Audioclips

reference_images

object[]

Referenzbilder, bis zu 20. Jedes Element hat image_url

reference_images[].image_url

string

Die URL oder base64-Daten-URL eines Eingabebildes

reference_videos

object[]

Referenzvideos zum Bearbeiten oder als Vorlage, bis zu 5. Jedes Element hat video_url oder die video_id eines früheren Videos. Abrechnung pro Sekunde Eingabevideo

reference_videos[].video_id

string

Die id eines früher von Ihnen erstellten Videos

reference_videos[].video_url

string

Die URL eines MP4- oder MOV-Eingabevideos

resolution

string

Ausgabeauflösung. Nur 720p

safety_identifier

string

Eine stabile Endbenutzer-Kennung, die hilft, Missbrauch zu erkennen und einzudämmen

Generiert aus dem Schema, das Router unter `GET /v2/models/meta/muse-video-2.0/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

completed_at

integer

Unix-Zeitstempel (Sekunden) des Zeitpunkts, zu dem der Job abgeschlossen wurde

created_at

integer

Unix-Zeitstempel (Sekunden) des Zeitpunkts, zu dem der Job erstellt wurde

error

object

Vorhanden, wenn der Status Fehlgeschlagen ist

error.code

string

Fehlercode, zum Beispiel content_policy_violation oder service_overloaded

error.message

string

Fehlermeldung

error.retryable

boolean

Ob ein erneutes Senden der Anfrage erfolgreich sein kann

id

string

Die id des Videos

model

string

Das Modell, das das Video erstellt hat

object

string

Immer video

progress

integer

0, bis der Job abgeschlossen ist, danach 100

prompt

string

Der für das Video verwendete Prompt

seconds

string

Ausgabelänge in Sekunden

size

string

Ausgabegröße als width x height

status

string

queued, in_progress, completed oder failed

url

string

Signierte URL des fertigen MP4, die Comfy hinzufügt, wenn status completed ist. Sie läuft nach 12 Stunden ab

usage

object

Abgerechnete Mengen eines fertigen Videos

usage.input_images

integer

Anzahl der Eingabebilder

usage.input_video_seconds

number

Sekunden Eingabevideo aus reference_videos und previous_videoFormat: `double`

usage.output_video_seconds

number

Sekunden generiertes VideoFormat: `double`

## Beispiele

### Eingaben
    
    
    {
      "duration": 4,
      "prompt": "A paper boat drifts down a rain-filled street, close-up, soft light"
    }
    

### Ausgaben
    
    
    {
      "completed_at": 1797465655,
      "created_at": 1797465600,
      "id": "video_abc123",
      "model": "muse-video-2.0",
      "object": "video",
      "progress": 100,
      "seconds": "4",
      "size": "1280x720",
      "status": "completed",
      "url": "https://storage.googleapis.com/partner-nodes-assets/meta/user-video_abc123.mp4",
      "usage": {
        "input_images": 0,
        "input_video_seconds": 0,
        "output_video_seconds": 4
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meta/muse-video-2-0/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meta/muse-video-2-0/code)

[Muse Image 2.0](https://docs.comfy.org/de/development/comfy-router/models/meta/muse-image-2-0/code)[MiniMax H3 Image Highspeed](https://docs.comfy.org/de/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)
