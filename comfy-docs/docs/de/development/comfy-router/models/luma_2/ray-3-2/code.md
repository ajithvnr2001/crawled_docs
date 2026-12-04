---
url: https://docs.comfy.org/de/development/comfy-router/models/luma_2/ray-3-2/code/
title: Ray 3.2 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:10.408387+00:00
---

# Ray 3.2 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/luma_2/ray-3-2/code/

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



Luma 2

# Ray 3.2 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie luma_2/ray-3.2 über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `luma_2/ray-3.2`, bereitgestellt von Comfy Router aus Luma 2. **Eingabe:** Text, Bild, Video · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `luma_2/ray-3.2` **Endpunkt:** `POST https://api.comfy.org/v2/models/luma_2/ray-3.2`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "luma_2/ray-3.2",
            {
                "prompt": "a paper boat drifting across a plain white background",
                "type": "video",
                "video": {
                    "duration": "5s",
                    "resolution": "360p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("luma_2/ray-3.2", {
      prompt: "a paper boat drifting across a plain white background",
      type: "video",
      video: {
        duration: "5s",
        resolution: "360p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/luma_2/ray-3.2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a paper boat drifting across a plain white background\", \"type\": \"video\", \"video\": {\"duration\":\"5s\",\"resolution\":\"360p\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/luma_2/ray-3.2/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "luma_2/ray-3.2",
                {
                    "prompt": "a paper boat drifting across a plain white background",
                    "type": "video",
                    "video": {
                        "duration": "5s",
                        "resolution": "360p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess benötigt
    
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("luma_2/ray-3.2", {
      prompt: "a paper boat drifting across a plain white background",
      type: "video",
      video: {
        duration: "5s",
        resolution: "360p",
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/luma_2/ray-3.2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a paper boat drifting across a plain white background\", \"type\": \"video\", \"video\": {\"duration\":\"5s\",\"resolution\":\"360p\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/luma_2/ray-3.2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/luma_2/ray-3.2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Seitenverhältnis der Ausgabe. Die ray-3.2 Videomodelle unterstützen die Teilmenge 9:16, 3:4, 1:1, 4:3, 16:9, 21:9.Mögliche Werte: `3:1`, `2:1`, `21:9`, `16:9`, `3:2`, `4:3`, `1:1`, `3:4`, `2:3`, `9:16`, `1:2`, `1:3`

image_ref

object[]

Referenzbilder für Style-/Content-Guidance. Bis zu 9 für Typ „image“, bis zu 8 für Typ „image_edit“.

image_ref[].data

string

Base64-kodierte Bild- oder Videodaten

image_ref[].generation_id

string

UUID einer früheren abgeschlossenen Generierung, die als Quelle wiederverwendet wird. Wird von ray-3.2 video_edit / video_reframe verwendet.

image_ref[].media_type

string

MIME-Typ. Erforderlich zusammen mit data (und mit url bei Videoquellen, z. B. video/mp4 bei video_edit / video_reframe).

image_ref[].url

string

Öffentlich erreichbare Bild- oder Video-URL

model

string

Zu verwendendes Modell. uni-1 / uni-1-max für die Bilderzeugung, ray-3.2 für Videogenerierung, -bearbeitung und Reframing.

output_format

string

Ausgabeformat des BildesMögliche Werte: `png`, `jpeg`

prompt

string

erforderlich

Text-Prompt

source

object

Referenz auf ein Bild oder ein Video. Wird für Style-/Content-Guidance, geführte Generierung, video-edit/video-reframe-Quellen und Guide-Keyframes verwendet. Geben Sie genau eines von generation_id, url oder data an.

source.data

string

Base64-kodierte Bild- oder Videodaten

source.generation_id

string

UUID einer früheren abgeschlossenen Generierung, die als Quelle wiederverwendet wird. Wird von ray-3.2 video_edit / video_reframe verwendet.

source.media_type

string

MIME-Typ. Erforderlich zusammen mit data (und mit url bei Videoquellen, z. B. video/mp4 bei video_edit / video_reframe).

source.url

string

Öffentlich erreichbare Bild- oder Video-URL

style

string

Style-PresetMögliche Werte: `auto`, `manga`

type

string

Die Art der auszuführenden Generierung. image/image_edit werden von den Modellen uni-1 / uni-1-max erzeugt; video/video_edit/video_reframe werden vom Modell ray-3.2 erzeugt.Mögliche Werte: `image`, `image_edit`, `video`, `video_edit`, `video_reframe`

video

object

Videoausgabe-Einstellungen für ray-3.2. Hier sind nur die Felder abgebildet, die Validierung und Abrechnung beeinflussen; zusätzliche Felder (Bearbeitungssteuerung, source_position) werden unverändert an Luma weitergegeben.

video.duration

string

Clip-Dauer für ray-3.2 video / video_edit. Standard ist 5s. Die HDR-Generierung (Typ video) ist auf 5s beschränkt.Mögliche Werte: `5s`, `10s`

video.end_frame

object

Referenz auf ein Bild oder ein Video. Wird für Style-/Content-Guidance, geführte Generierung, video-edit/video-reframe-Quellen und Guide-Keyframes verwendet. Geben Sie genau eines von generation_id, url oder data an.

video.end_frame.data

string

Base64-kodierte Bild- oder Videodaten

video.end_frame.generation_id

string

UUID einer früheren abgeschlossenen Generierung, die als Quelle wiederverwendet wird. Wird von ray-3.2 video_edit / video_reframe verwendet.

video.end_frame.media_type

string

MIME-Typ. Erforderlich zusammen mit data (und mit url bei Videoquellen, z. B. video/mp4 bei video_edit / video_reframe).

video.end_frame.url

string

Öffentlich erreichbare Bild- oder Video-URL

video.exr_export

boolean

Noch nicht verfügbar: Anfragen mit exr_export=true werden mit 400 abgelehnt, bis Luma die EXR-Auslieferung bereitstellt. Exportiert eine EXR-Datei zusammen mit der MP4 (erfordert hdr true). Bei video_reframe wird dies abgelehnt.

video.hdr

boolean

In HDR rendern. Erfordert 720p/1080p. Bei video_reframe wird dies abgelehnt.

video.keyframe_indexes

integer[]

Positionen der Ausgabeframes für `keyframes`, gleiche Länge; 0–120 für 5s, 0–240 für 10s. Wird unverändert weitergegeben.

video.keyframes

object[]

Guide-Frame-Bilder (1–64), nicht kombinierbar mit start_frame/end_frame. Wird mit der angeforderten Dauer abgerechnet; eine keyframes-Anfrage ist nie eine Erweiterung um ein einzelnes Keyframe.

video.keyframes[].data

string

Base64-kodierte Bild- oder Videodaten

video.keyframes[].generation_id

string

UUID einer früheren abgeschlossenen Generierung, die als Quelle wiederverwendet wird. Wird von ray-3.2 video_edit / video_reframe verwendet.

video.keyframes[].media_type

string

MIME-Typ. Erforderlich zusammen mit data (und mit url bei Videoquellen, z. B. video/mp4 bei video_edit / video_reframe).

video.keyframes[].url

string

Öffentlich erreichbare Bild- oder Video-URL

video.loop

boolean

Den generierten Clip in Schleife wiedergeben. Nur beim Erstellen (Typ video).

video.resolution

string

Ausgabeauflösung für ray-3.2 video. Standard ist 720p. 360p ist die Entwurfsstufe. HDR erfordert 720p oder 1080p.Mögliche Werte: `360p`, `540p`, `720p`, `1080p`

video.start_frame

object

Referenz auf ein Bild oder ein Video. Wird für Style-/Content-Guidance, geführte Generierung, video-edit/video-reframe-Quellen und Guide-Keyframes verwendet. Geben Sie genau eines von generation_id, url oder data an.

video.start_frame.data

string

Base64-kodierte Bild- oder Videodaten

video.start_frame.generation_id

string

UUID einer zuvor abgeschlossenen Generierung, die als Quelle wiederverwendet wird. Wird von ray-3.2 video_edit / video_reframe verwendet.

video.start_frame.media_type

string

MIME-Typ. Erforderlich mit data (und mit url für Videoquellen, z. B. video/mp4 bei video_edit / video_reframe).

video.start_frame.url

string

Öffentlich zugängliche Bild- oder Video-URL

web_search

boolean

Websuche-Grounding aktivieren

Generiert aus dem Schema, das Router unter `GET /v2/models/luma_2/ray-3.2/openapi.json` bereitstellt; es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created_at

string

Zeitstempel der Erstellung

failure_code

string

Maschinenlesbarer Fehlercode für die programmatische VerarbeitungMögliche Werte: `content_moderated`, `generation_failed`, `budget_exhausted`, `output_not_found`

failure_reason

string

Menschenlesbare Fehlerbeschreibung, nur bei einer fehlgeschlagenen Generierung befüllt. Bei einer erfolgreichen Generierung ist der Wert `null`.

id

string

Kennung der Generierung

model

string

Verwendetes Modell

output

object[]

Ein Eintrag einer generierten Ausgabe

output[].type

string

Medientyp (z. B. image)

output[].url

string

Vorab signierte URL (1 Stunde gültig)

state

string

Aktueller Status der GenerierungMögliche Werte: `queued`, `processing`, `completed`, `failed`

type

string

Die Art der auszuführenden Generierung. image/image_edit werden von den Modellen uni-1 / uni-1-max erzeugt; video/video_edit/video_reframe werden vom Modell ray-3.2 erzeugt.Mögliche Werte: `image`, `image_edit`, `video`, `video_edit`, `video_reframe`

## Beispiele

### Eingaben
    
    
    {
      "prompt": "a paper boat drifting across a plain white background",
      "type": "video",
      "video": {
        "duration": "5s",
        "resolution": "360p"
      }
    }
    

### Ausgaben
    
    
    {
      "created_at": "2027-01-01T00:00:00Z",
      "failure_code": null,
      "failure_reason": null,
      "id": "gen-luma-agents-ray32-9c1f3a0e7d52",
      "model": "ray-3.2",
      "output": [
        {
          "type": "video",
          "url": "https://example.invalid/luma_2/ray-3.2/generated.mp4"
        }
      ],
      "state": "completed",
      "type": "video"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/luma_2/ray-3-2/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/luma_2/ray-3-2/code)

[LTX Video Upscale](https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-video-upscale/code)[Uni 1 Max](https://docs.comfy.org/de/development/comfy-router/models/luma_2/uni-1-max/code)
