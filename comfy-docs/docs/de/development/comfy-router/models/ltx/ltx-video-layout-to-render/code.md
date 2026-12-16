---
url: https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-video-layout-to-render/code/
title: LTX Video Layout To Render mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:29.780624+00:00
---

# LTX Video Layout To Render mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-video-layout-to-render/code/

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



LTX

# LTX Video Layout To Render mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie ltx/ltx-video-layout-to-render über Comfy Router auf: Endpunkt, Anfrageform und die Antwort von Router.

Seite kopierenSeite kopieren

API-Referenz für `ltx/ltx-video-layout-to-render`, bereitgestellt von Comfy Router von LTX. **Eingabe:** Text, Bild, Video · **Ausgabe:** Video + Audio

Dieses Modell ist nur über die Warteschlange verfügbar. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/ltx/ltx-video-layout-to-render/requests` ab und fragen Sie das Ergebnis ab, wie es die Snippets unten tun. Die synchrone Route (`POST /v2/models/ltx/ltx-video-layout-to-render`) antwortet mit `403` / `not_enabled`. [Auslieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `ltx/ltx-video-layout-to-render` **Endpunkt:** `POST https://api.comfy.org/v2/models/ltx/ltx-video-layout-to-render/requests` Der Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wird, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgerufen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und nutzt ihn für automatische erneute Versuche.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "ltx/ltx-video-layout-to-render",
                {
                    "look_uri": "https://example.com/look.png",
                    "prompt": "A knight walks through a misty forest at dawn.",
                    "video_uri": "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4",
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und nutzt ihn für automatische erneute Versuche.
    const handle = await comfy.models.submit("ltx/ltx-video-layout-to-render", {
      look_uri: "https://example.com/look.png",
      prompt: "A knight walks through a misty forest at dawn.",
      video_uri: "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4",
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Der Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/ltx/ltx-video-layout-to-render/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"look_uri\": \"https://example.com/look.png\", \"prompt\": \"A knight walks through a misty forest at dawn.\", \"video_uri\": \"https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden abwarten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ltx/ltx-video-layout-to-render/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, während sie noch läuft.
    curl https://api.comfy.org/v2/models/ltx/ltx-video-layout-to-render/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

keyframes

object[]

Standbilder, die das Rendern zu bestimmten Zeitpunkten lenken, in beliebiger Reihenfolge.

keyframes[].image_uri

string

erforderlich

Standbild als öffentlich zugängliche HTTPS-URL oder als base64-Daten-URI. PNG, JPEG oder WebP, mit einem Seitenverhältnis, das innerhalb von 1 % des Layout-Videos liegt.

keyframes[].strength

number

Standard:"1"

Wie stark das Standbild seinen Frame lenkt.Format: `double`

keyframes[].time

number

erforderlich

Zeit im Layout-Video, in Sekunden ab dessen Beginn, die dieses Standbild lenkt. Sie wird auf den nächstgelegenen Quell-Frame gerundet, und jeder Keyframe muss auf einen anderen Frame abgebildet werden.Format: `double`

look_uri

string

erforderlich

Look-Referenzbild als öffentlich zugängliche HTTPS-URL oder base64-Daten-URI. Es wird mittig zugeschnitten und auf die Größe des Layout-Videos skaliert.

prompt

string

erforderlich

Die Aktion und der Look des Renders.

video_uri

string

erforderlich

Layout-Video als öffentlich zugängliche HTTPS-URL oder base64-Daten-URI, bis zu 200 MB per URL oder 15 MB als Daten-URI. H.264 oder H.265 in MP4, MOV oder MKV, konstant 20 bis 60 fps, höchstens 385 Frames, höchstens 1920 Pixel auf der langen Seite und mindestens 512 auf der kurzen Seite.

Generiert aus dem Schema, das Router unter `GET /v2/models/ltx/ltx-video-layout-to-render/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

completed_at

string

Zeitstempel des Aufgabenabschlusses (ISO 8601)

created_at

string

Zeitstempel der Aufgabenerstellung (ISO 8601)

error

object

Vorhanden, wenn status failed ist

error.message

string

error.type

string

id

string

Eindeutige Aufgaben-ID

result

object

Vorhanden, wenn status completed ist; Ausgabe-URLs verfallen 24 Stunden nach Abschluss

result.video_url

string

URL des generierten Videos

status

string

Aufgabenstatus (pending, processing, completed, failed)

## Beispiele

### Eingaben
    
    
    {
      "look_uri": "https://example.com/look.png",
      "prompt": "A knight walks through a misty forest at dawn.",
      "video_uri": "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4"
    }
    

### Ausgaben
    
    
    {
      "completed_at": "2026-01-01T00:03:00Z",
      "created_at": "2026-01-01T00:00:00Z",
      "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
      "result": {
        "video_url": "https://example.invalid/ltx/layout-to-render.mp4"
      },
      "status": "completed"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/ltx/ltx-video-layout-to-render/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/ltx/ltx-video-layout-to-render/code)

[LTX Video Compositing](https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-video-compositing/code)[LTX Video Shot Edit](https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-video-shot-edit/code)
