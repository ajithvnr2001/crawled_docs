---
url: https://docs.comfy.org/de/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code/
title: Pika H3 Flex Reference To Video mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:15.929461+00:00
---

# Pika H3 Flex Reference To Video mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code/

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



Pika

# Pika H3 Flex Reference To Video mit Comfy Router verwenden

Seite kopierenSeite kopieren

pika/pika-h3-flex-reference-to-video über Comfy Router aufrufen: Endpoint, Anfrageform und Antwort des Routers.

Seite kopierenSeite kopieren

API-Referenz für `pika/pika-h3-flex-reference-to-video`, bereitgestellt von Comfy Router von Pika. **Eingabe:** Text, Bild, Video, Audio · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `pika/pika-h3-flex-reference-to-video` **Endpunkt:** `POST https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn für automatische Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "pika/pika-h3-flex-reference-to-video",
            {
                "duration": 5,
                "prompt": "The woman from the first image walks through the market from the video, humming the tune from the audio",
                "references": [
                    {
                        "type": "image",
                        "url": "https://example.invalid/pika/character.png",
                    },
                ],
                "resolution": "480p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn für automatische Wiederholungen erneut.
    const { data } = await comfy.models.run("pika/pika-h3-flex-reference-to-video", {
      duration: 5,
      prompt: "The woman from the first image walks through the market from the video, humming the tune from the audio",
      references: [
        {
          type: "image",
          url: "https://example.invalid/pika/character.png",
        },
      ],
      resolution: "480p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"prompt\": \"The woman from the first image walks through the market from the video, humming the tune from the audio\", \"references\": [{\"type\":\"image\",\"url\":\"https://example.invalid/pika/character.png\"}], \"resolution\": \"480p\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [In der Warteschlange zugestellt](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "pika/pika-h3-flex-reference-to-video",
                {
                    "duration": 5,
                    "prompt": "The woman from the first image walks through the market from the video, humming the tune from the audio",
                    "references": [
                        {
                            "type": "image",
                            "url": "https://example.invalid/pika/character.png",
                        },
                    ],
                    "resolution": "480p",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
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
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("pika/pika-h3-flex-reference-to-video", {
      duration: 5,
      prompt: "The woman from the first image walks through the market from the video, humming the tune from the audio",
      references: [
        {
          type: "image",
          url: "https://example.invalid/pika/character.png",
        },
      ],
      resolution: "480p",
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
    curl https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"prompt\": \"The woman from the first image walks through the market from the video, humming the tune from the audio\", \"references\": [{\"type\":\"image\",\"url\":\"https://example.invalid/pika/character.png\"}], \"resolution\": \"480p\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/pika/pika-h3-flex-reference-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Seitenverhältnis der Ausgabe. `auto` wählt eines aus dem Prompt und den Medien-Eingaben. Lassen Sie es weg, damit Pika wählt: `auto`, wenn `rewrite` aktiv ist, sonst das Seitenverhältnis der ersten Medien-Eingabe, sonst 16:9.Mögliche Werte: `auto`, `21:9`, `16:9`, `3:2`, `4:3`, `5:4`, `1:1`, `4:5`, `3:4`, `2:3`, `9:16`, `9:21`

channel_mode

string

Standard:"\"mono\""

Nur Audio-Stems. `mono` mischt vor der Trennung herunter; `stereo` behält beide Kanäle. Das Audio des Videos ändert sich nicht.Mögliche Werte: `stereo`, `mono`

duration

integer

Standard:"5"

Videolänge in ganzen Sekunden, 5 bis 15.Bereich: `5` bis `15`

output_mode

string

Standard:"\"video\""

`video` gibt nur das Video zurück. `audio-stems` gibt zusätzlich die WAV-Stems Dialogue, Music und Effect in `output.stems` zurück und fügt Pikas sekundenweise Abbuchung für die Stem-Trennung hinzu.Mögliche Werte: `video`, `audio-stems`

prompt

string

erforderlich

Text-Prompt, der das Video und dessen Audio beschreibt.

references

object[]

erforderlich

Geordnete Referenzmedien: bis zu 9 Bilder, 3 Videos und 3 Audiodateien, insgesamt 12. Mindestens ein Bild oder ein Video ist erforderlich. Jede Datei umfasst höchstens 24 MiB. Video- und Audioclips sind 2 bis 15 Sekunden lang und pro Typ insgesamt höchstens 15 Sekunden. Pika berechnet Referenzvideosekunden zusätzlich zu den Ausgabesekunden.

references[].type

string

erforderlich

Die Medienart der Datei.Mögliche Werte: `image`, `video`, `audio`

references[].url

string

erforderlich

URL der Referenzdatei. Bilder sind PNG, JPEG oder WebP.

resolution

string

Standard:"\"768p\""

Auflösung der Ausgabe. 480p und 768p sind nativ. 1080p, 2k und 4k werden mit 768p generiert und anschließend hochskaliert, wobei Audio und Bildrate erhalten bleiben.Mögliche Werte: `480p`, `768p`, `1080p`, `2k`, `4k`

rewrite

boolean

Standard:"true"

Verbessert den Prompt vor der Generierung. Setzen Sie es auf false, um den Prompt unverändert zu verwenden.

seed

integer

Standard:"0"

Seed für das Video, 0 oder mehr.Bereich: `0` bis `…`Format: `int64`

Generiert aus dem Schema, das Router unter `GET /v2/models/pika/pika-h3-flex-reference-to-video/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

object

Wird gesetzt, wenn die Aufgabe `failed` ist.

error.code

string

Maschinenlesbarer Fehlercode, etwa invalid_input, content_moderation oder provider_error.

error.message

string

Diagnosetext.

id

string

Job-ID, mit der der Status abgefragt wird.

model_id

string

Der Pika-Katalogeintrag, den die Aufgabe ausgeführt hat.

output

object

Die Medien der abgeschlossenen Aufgabe, gesetzt, wenn `status` `completed` ist.

output.audio

object

Eine generierte Mediendatei.

output.audio.content_type

string

MIME-Typ der Datei.

output.audio.url

string

Download-URL der generierten Datei.

output.media_type

string

Welches Feld die Datei enthält: video oder audio.

output.video

object

Eine generierte Mediendatei.

output.video.content_type

string

MIME-Typ der Datei.

output.video.url

string

Download-URL der generierten Datei.

status

string

Status der Aufgabe: queued, running, completed oder failed.

usage

object

Einheiten, die Pika für die Aufgabe gemeldet hat.

## Beispiele

### Eingaben
    
    
    {
      "duration": 5,
      "prompt": "The woman from the first image walks through the market from the video, humming the tune from the audio",
      "references": [
        {
          "type": "image",
          "url": "https://example.invalid/pika/character.png"
        }
      ],
      "resolution": "480p"
    }
    

### Ausgaben
    
    
    {
      "id": "media_8f3a2c91-5b7d-4e0a-9c26-31d4f2a8e6b0",
      "output": {
        "media_type": "video",
        "video": {
          "content_type": "video/mp4",
          "url": "https://example.invalid/pika/video.mp4"
        }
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code)

[Pika H3 Flex Image To Video](https://docs.comfy.org/de/development/comfy-router/models/pika/pika-h3-flex-image-to-video/code)[Pika H3 Flex Text To Video](https://docs.comfy.org/de/development/comfy-router/models/pika/pika-h3-flex-text-to-video/code)
