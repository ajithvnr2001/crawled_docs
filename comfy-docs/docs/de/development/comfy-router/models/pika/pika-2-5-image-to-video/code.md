---
url: https://docs.comfy.org/de/development/comfy-router/models/pika/pika-2-5-image-to-video/code/
title: Pika 2.5 Image To Video mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:14.479810+00:00
---

# Pika 2.5 Image To Video mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/pika/pika-2-5-image-to-video/code/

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

# Pika 2.5 Image To Video mit Comfy Router verwenden

Seite kopierenSeite kopieren

pika/pika-2.5-image-to-video über Comfy Router aufrufen: Endpoint, Form der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `pika/pika-2.5-image-to-video`, bereitgestellt von Comfy Router von Pika. **Eingabe:** Text, Bild · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets nutzen die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet zeigt denselben Aufruf über reines HTTP. **Modell-ID:** `pika/pika-2.5-image-to-video` **Endpunkt:** `POST https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video`

  * Auf das Ergebnis warten

  * Einreihen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "pika/pika-2.5-image-to-video",
            {
                "duration_s": 5,
                "image": "https://example.invalid/pika/source.png",
                "prompt": "The camera slowly pushes in as the leaves begin to sway",
                "resolution": "720p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("pika/pika-2.5-image-to-video", {
      duration_s: 5,
      image: "https://example.invalid/pika/source.png",
      prompt: "The camera slowly pushes in as the leaves begin to sway",
      resolution: "720p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_s\": 5, \"image\": \"https://example.invalid/pika/source.png\", \"prompt\": \"The camera slowly pushes in as the leaves begin to sway\", \"resolution\": \"720p\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "pika/pika-2.5-image-to-video",
                {
                    "duration_s": 5,
                    "image": "https://example.invalid/pika/source.png",
                    "prompt": "The camera slowly pushes in as the leaves begin to sway",
                    "resolution": "720p",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Wartezeit einhalten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Nutzlast des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("pika/pika-2.5-image-to-video", {
      duration_s: 5,
      image: "https://example.invalid/pika/source.png",
      prompt: "The camera slowly pushes in as the leaves begin to sway",
      resolution: "720p",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Wartezeit einhalten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_s\": 5, \"image\": \"https://example.invalid/pika/source.png\", \"prompt\": \"The camera slowly pushes in as the leaves begin to sway\", \"resolution\": \"720p\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/pika/pika-2.5-image-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

duration_s

integer

Standard:"5"

Videolänge in Sekunden.Mögliche Werte: `5`, `10`

image

string

erforderlich

Öffentliche https-URL des Quellbilds, das animiert werden soll. Das Bild trägt das Motiv. Einfaches `http://` wird abgelehnt: Pika ruft die URL im Rahmen einer Anfrage ab, die unter dem Schlüssel von Comfy gesendet wird.

negative_prompt

string

Text, der beschreibt, was im Video vermieden werden soll.

prompt

string

Text-Prompt, der die Bewegung steuert.

resolution

string

Standard:"\"1080p\""

Auflösung der Ausgabe.Mögliche Werte: `720p`, `1080p`

seed

integer

Seed für eine reproduzierbare Generierung. Lassen Sie ihn weg (oder senden Sie null), um einen zufälligen Seed zu erhalten.

Generiert aus dem Schema, das Router unter `GET /v2/models/pika/pika-2.5-image-to-video/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

object

Strukturierte Fehleraufzeichnung von Pika, gesetzt bei einer `failed`-Aufgabe. Router beantwortet eine fehlgeschlagene Aufgabe mit seiner eigenen Fehlerantwort, daher enthält ein von Router zurückgegebener Body sie nicht; sie ist deklariert, weil sie Teil von Pikas Aufgaben-Dokument ist.

error.code

string

erforderlich

Mögliche Werte: `invalid_input`, `content_moderation`, `provider_error`, `provider_timeout`, `provider_unavailable`, `rate_limited`, `insufficient_balance`, `membership_required`, `cycle_limit_exceeded`, `admission_suspended`, `usage_limit_exceeded`, `timed_out`, `internal`

error.message

string

erforderlich

id

string

erforderlich

Die Job-ID von Pika.

model_id

string

Der Pika-Katalogeintrag, mit dem die Aufgabe ausgeführt wurde.

output

object

Die Medien der abgeschlossenen Aufgabe, gesetzt, wenn `status` `completed` ist. `media_type` gibt an, welches Feld sie enthält: `image` füllt `images`, `video` füllt `video` und `videos` füllt `videos`.

output.images

object[]

Generierte Bilder, für ein Bildmodell.

output.images[].content_type

string

MIME-Typ der Datei.

output.images[].height

integer

Höhe in Pixeln.

output.images[].url

string

Download-URL der generierten Datei.

output.images[].width

integer

Breite in Pixeln.

output.media_type

string

Mögliche Werte: `image`, `video`, `videos`

output.seed

integer

Der Seed, den die Video-Aufgabe tatsächlich verwendet hat, sofern gemeldet.

output.video

object

Eine generierte Mediendatei.

output.video.content_type

string

MIME-Typ der Datei.

output.video.height

integer

Höhe in Pixeln.

output.video.url

string

Download-URL der generierten Datei.

output.video.width

integer

Breite in Pixeln.

output.videos

object[]

Generierte Videos, für eine Auslieferung mit mehreren Videos.

output.videos[].content_type

string

MIME-Typ der Datei.

output.videos[].height

integer

Höhe in Pixeln.

output.videos[].url

string

Download-URL der generierten Datei.

output.videos[].width

integer

Breite in Pixeln.

runtime_s

number

Sekunden, die die Generierung gedauert hat, von der Auslösung bis zum Endzustand. Best-Effort; kann null sein.

status

string

erforderlich

Lebenszyklus-Zustand. Ein von Router zurückgegebener Body liest sich immer als `completed`; eine `failed`-Aufgabe wird stattdessen mit der Fehlerantwort von Router beantwortet.Mögliche Werte: `queued`, `running`, `completed`, `failed`

usage

object

Vom Anbieter gemeldete Einheiten für die Aufgabe. Die Schlüssel sind spärlich besetzt; nur die Einheiten, die die Aufgabe meldet, sind vorhanden.

## Beispiele

### Eingaben
    
    
    {
      "duration_s": 5,
      "image": "https://example.invalid/pika/source.png",
      "prompt": "The camera slowly pushes in as the leaves begin to sway",
      "resolution": "720p"
    }
    

### Ausgaben
    
    
    {
      "id": "2d8e4b71-9c05-4f3a-b6d2-81e7a5c09f44",
      "model_id": "pika/pika-2.5/image-to-video",
      "output": {
        "media_type": "video",
        "seed": 42,
        "video": {
          "content_type": "video/mp4",
          "height": 720,
          "url": "https://example.invalid/pika/pika-2.5-image-to-video/generated.mp4",
          "width": 1280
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/pika/pika-2-5-image-to-video/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/pika/pika-2-5-image-to-video/code)

[Bilder](https://docs.comfy.org/de/development/comfy-router/models/openrouter/images/code)[Pika 2.5 Text zu Video](https://docs.comfy.org/de/development/comfy-router/models/pika/pika-2-5-text-to-video/code)
