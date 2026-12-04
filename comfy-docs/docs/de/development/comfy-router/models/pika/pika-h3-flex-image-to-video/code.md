---
url: https://docs.comfy.org/de/development/comfy-router/models/pika/pika-h3-flex-image-to-video/code/
title: Pika H3 Flex Image To Video mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:15.182095+00:00
---

# Pika H3 Flex Image To Video mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/pika/pika-h3-flex-image-to-video/code/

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

# Pika H3 Flex Image To Video mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie pika/pika-h3-flex-image-to-video über Comfy Router auf: Endpunkt, Aufbau der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `pika/pika-h3-flex-image-to-video`, bereitgestellt von Comfy Router von Pika. **Eingabe:** Text, Bild · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `pika/pika-h3-flex-image-to-video` **Endpunkt:** `POST https://api.comfy.org/v2/models/pika/pika-h3-flex-image-to-video`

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
            "pika/pika-h3-flex-image-to-video",
            {
                "duration": 5,
                "image": "https://example.invalid/pika/first-frame.png",
                "prompt": "The camera slowly pushes in as the leaves begin to sway in the wind",
                "resolution": "480p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("pika/pika-h3-flex-image-to-video", {
      duration: 5,
      image: "https://example.invalid/pika/first-frame.png",
      prompt: "The camera slowly pushes in as the leaves begin to sway in the wind",
      resolution: "480p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pika/pika-h3-flex-image-to-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"image\": \"https://example.invalid/pika/first-frame.png\", \"prompt\": \"The camera slowly pushes in as the leaves begin to sway in the wind\", \"resolution\": \"480p\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/pika/pika-h3-flex-image-to-video/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "pika/pika-h3-flex-image-to-video",
                {
                    "duration": 5,
                    "image": "https://example.invalid/pika/first-frame.png",
                    "prompt": "The camera slowly pushes in as the leaves begin to sway in the wind",
                    "resolution": "480p",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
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
    const handle = await comfy.models.submit("pika/pika-h3-flex-image-to-video", {
      duration: 5,
      image: "https://example.invalid/pika/first-frame.png",
      prompt: "The camera slowly pushes in as the leaves begin to sway in the wind",
      resolution: "480p",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/pika/pika-h3-flex-image-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"image\": \"https://example.invalid/pika/first-frame.png\", \"prompt\": \"The camera slowly pushes in as the leaves begin to sway in the wind\", \"resolution\": \"480p\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden abwarten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pika/pika-h3-flex-image-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/pika/pika-h3-flex-image-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Seitenverhältnis der Ausgabe. `auto` wählt eines aus dem Prompt und den Medien-Eingaben. Lassen Sie den Parameter weg, damit Pika wählt: `auto`, wenn `rewrite` aktiv ist, sonst das Verhältnis der ersten Medien-Eingabe, sonst 16:9.Mögliche Werte: `auto`, `21:9`, `16:9`, `3:2`, `4:3`, `5:4`, `1:1`, `4:5`, `3:4`, `2:3`, `9:16`, `9:21`

channel_mode

string

Standard:"\"mono\""

Nur Audio-Stems. `mono` mischt vor der Trennung herunter; `stereo` behält beide Kanäle. Das Audio des Videos ändert sich nicht.Mögliche Werte: `stereo`, `mono`

duration

integer

Standard:"5"

Videolänge in ganzen Sekunden, 5 bis 15.Bereich: `5` bis `15`

image

string

URL des Bilds für das erste Frame, ein statisches JPEG, PNG oder WebP mit höchstens 24 MiB und 40 Millionen Pixeln.

last_frame_image

string

URL des Bilds für das letzte Frame, mit denselben Format- und Größenbeschränkungen wie `image`.

output_mode

string

Standard:"\"video\""

`video` gibt nur das Video zurück. `audio-stems` gibt zusätzlich die WAV-Stems für Dialogue, Music und Effect in `output.stems` zurück und fügt Pikas sekundengenaue Abbuchung für die Stem-Trennung hinzu.Mögliche Werte: `video`, `audio-stems`

prompt

string

erforderlich

Text-Prompt, der das Video und dessen Audio beschreibt.

resolution

string

Standard:"\"768p\""

Auflösung der Ausgabe. 480p und 768p sind nativ. 1080p, 2k und 4k werden mit 768p generiert und anschließend hochskaliert, wobei Audio und Bildrate erhalten bleiben.Mögliche Werte: `480p`, `768p`, `1080p`, `2k`, `4k`

rewrite

boolean

Standard:"true"

Verbessert den Prompt vor der Generierung. Setzen Sie den Parameter auf false, um den Prompt unverändert zu verwenden.

seed

integer

Standard:"0"

Seed für das Video, 0 oder mehr.Bereich: `0` bis `…`Format: `int64`

Generiert aus dem Schema, das Router unter `GET /v2/models/pika/pika-h3-flex-image-to-video/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

object

Wird bei einer Aufgabe mit Status `failed` gesetzt.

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
      "image": "https://example.invalid/pika/first-frame.png",
      "prompt": "The camera slowly pushes in as the leaves begin to sway in the wind",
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/pika/pika-h3-flex-image-to-video/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/pika/pika-h3-flex-image-to-video/code)

[Pika 2.5 Text zu Video](https://docs.comfy.org/de/development/comfy-router/models/pika/pika-2-5-text-to-video/code)[Pika H3 Flex Reference To Video](https://docs.comfy.org/de/development/comfy-router/models/pika/pika-h3-flex-reference-to-video/code)
