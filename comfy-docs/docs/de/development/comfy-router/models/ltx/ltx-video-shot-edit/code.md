---
url: https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-video-shot-edit/code/
title: LTX Video Shot Edit mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:34.573319+00:00
---

# LTX Video Shot Edit mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-video-shot-edit/code/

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

# LTX Video Shot Edit mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie ltx/ltx-video-shot-edit über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `ltx/ltx-video-shot-edit`, bereitgestellt von Comfy Router von LTX. **Eingabe:** Text, Bild, Video · **Ausgabe:** Video + Audio

Dieses Modell ist nur über die Warteschlange verfügbar. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests` und fragen Sie das Ergebnis ab, wie es die Snippets unten tun. Die synchrone Route (`POST /v2/models/ltx/ltx-video-shot-edit`) antwortet mit `403` / `not_enabled`. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und das Abholen der Ergebnisse.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über direktes HTTP. **Modell-ID:** `ltx/ltx-video-shot-edit` **Endpunkt:** `POST https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests` Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde. Das Ergebnis wird abgerufen, sobald es bereit ist, und zwar aus diesem Prozess oder aus einem anderen.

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
                "ltx/ltx-video-shot-edit",
                {
                    "keyframes": [
                        {
                            "image_uri": "https://example.com/edited-first-frame.png",
                            "time": 0,
                        },
                    ],
                    "prompt": "Change the jacket from blue to red.",
                    "video_uri": "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Wartezeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("ltx/ltx-video-shot-edit", {
      keyframes: [
        {
          image_uri: "https://example.com/edited-first-frame.png",
          time: 0,
        },
      ],
      prompt: "Change the jacket from blue to red.",
      video_uri: "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Wartezeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"keyframes\": [{\"image_uri\":\"https://example.com/edited-first-frame.png\",\"time\":0}], \"prompt\": \"Change the jacket from blue to red.\", \"video_uri\": \"https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/ltx/ltx-video-shot-edit/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

edit_strength

number

Standard:"1"

Wie stark die Bearbeitung angewendet wird.Format: `double`

keyframes

object[]

erforderlich

Bearbeitete Standbilder, in beliebiger Reihenfolge.

keyframes[].image_uri

string

erforderlich

Bearbeitetes Standbild als öffentlich zugängliche HTTPS-URL oder als Base64-Daten-URI. PNG, JPEG oder WebP, mit einem angezeigten Seitenverhältnis, das um höchstens 1% vom Quellvideo abweicht.

keyframes[].time

number

erforderlich

Die Zeit im Quellvideo, in Sekunden ab dessen Beginn, die dieses Standbild ersetzt. Sie wird auf den nächstgelegenen Quellframe gerundet, und jedes Keyframe muss einem anderen Frame zugeordnet werden.Format: `double`

prompt

string

erforderlich

Die visuelle Änderung, die die bearbeiteten Standbilder zeigen.

video_uri

string

erforderlich

Quellvideo als öffentlich zugängliche HTTPS-URL oder als Base64-Daten-URI, bis zu 200 MB per URL oder 15 MB als Daten-URI. Konstant 20 bis 30 fps, höchstens 241 Frames, höchstens 1920 Pixel auf der langen Seite und 1080 auf der kurzen Seite.

Generiert aus dem Schema, das Router unter `GET /v2/models/ltx/ltx-video-shot-edit/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

completed_at

string

Zeitstempel der Fertigstellung der Aufgabe (ISO 8601)

created_at

string

Zeitstempel der Erstellung der Aufgabe (ISO 8601)

error

object

Vorhanden, wenn der Status den Wert failed hat

error.message

string

error.type

string

id

string

Eindeutige Kennung der Aufgabe

result

object

Vorhanden, wenn der Status den Wert completed hat; Ausgabe-URLs verfallen 24 Stunden nach Abschluss

result.video_url

string

URL des generierten Videos

status

string

Status der Aufgabe (pending, processing, completed, failed)

## Beispiele

### Eingaben
    
    
    {
      "keyframes": [
        {
          "image_uri": "https://example.com/edited-first-frame.png",
          "time": 0
        }
      ],
      "prompt": "Change the jacket from blue to red.",
      "video_uri": "https://test-videos.co.uk/vids/sintel/mp4/h264/720/Sintel_720_10s_1MB.mp4"
    }
    

### Ausgaben
    
    
    {
      "completed_at": "2026-01-01T00:02:30Z",
      "created_at": "2026-01-01T00:00:00Z",
      "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
      "result": {
        "video_url": "https://example.invalid/ltx/shot-edit.mp4"
      },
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/ltx/ltx-video-shot-edit/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/ltx/ltx-video-shot-edit/code)

[LTX Video Compositing](https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-video-compositing/code)[LTX Video To Video Hdr](https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-video-to-video-hdr/code)
