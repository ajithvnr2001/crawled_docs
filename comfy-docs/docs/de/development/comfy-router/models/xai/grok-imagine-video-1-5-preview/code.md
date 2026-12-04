---
url: https://docs.comfy.org/de/development/comfy-router/models/xai/grok-imagine-video-1-5-preview/code/
title: Grok Imagine Video 1.5 Preview mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:27.329894+00:00
---

# Grok Imagine Video 1.5 Preview mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/xai/grok-imagine-video-1-5-preview/code/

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



xAI

# Grok Imagine Video 1.5 Preview mit Comfy Router verwenden

Seite kopierenSeite kopieren

xai/grok-imagine-video-1.5-preview über Comfy Router aufrufen: Endpoint, Aufbau der Anfrage und die Antwort von Router.

Seite kopierenSeite kopieren

API-Referenz für `xai/grok-imagine-video-1.5-preview`, bereitgestellt von Comfy Router von xAI. **Eingabe:** Text, Bild · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `xai/grok-imagine-video-1.5-preview` **Endpunkt:** `POST https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5-preview`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "xai/grok-imagine-video-1.5-preview",
            {
                "duration": 4,
                "prompt": "a single red maple leaf falling onto still water, slow motion",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("xai/grok-imagine-video-1.5-preview", {
      duration: 4,
      prompt: "a single red maple leaf falling onto still water, slow motion",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 4, \"prompt\": \"a single red maple leaf falling onto still water, slow motion\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5-preview/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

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
                "xai/grok-imagine-video-1.5-preview",
                {
                    "duration": 4,
                    "prompt": "a single red maple leaf falling onto still water, slow motion",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannten Retry-After abwarten.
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
    const handle = await comfy.models.submit("xai/grok-imagine-video-1.5-preview", {
      duration: 4,
      prompt: "a single red maple leaf falling onto still water, slow motion",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannten Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 4, \"prompt\": \"a single red maple leaf falling onto still water, slow motion\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/xai/grok-imagine-video-1.5-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"16:9\""

Seitenverhältnis des generierten VideosMögliche Werte: `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`, `2:3`

duration

integer

Standard:"8"

Dauer des Videos in Sekunden. Bereich [1, 15]. Standard 8.Bereich: `1` bis `15`

image

object

Objekt für das Eingabebild bei xAI-Endpunkten

image.type

string

Typ der BildeingabeMögliche Werte: `image_url`

image.url

string

erforderlich

URL des Eingabebilds (öffentliche URL oder base64-kodierte Data-URI)

model

string

Zu verwendendes Modell. Unterstützt: grok-imagine-video (Standard), grok-imagine-video-1.5-preview, grok-imagine-video-1.5, grok-imagine-video-1.5-lite. Die veraltete ID grok-imagine-video-beta ist ein Alias für grok-imagine-video.

output

object

Optionales Ausgabeziel für das generierte Video

prompt

string

erforderlich

Prompt für die Videogenerierung. Maximal 4.096 Zeichen.

reference_images

object[]

Ein oder mehrere Referenzbilder, die die Videogenerierung steuern (Referenz-zu-Video-Modus). Nicht mit image kombinierbar. Router leitet ausschließlich application/json weiter, und weder dieses Objekt noch XAIImageObject akzeptiert eine file_id, daher werden dateibasierte Bildeingaben auf dieser Route nicht unterstützt.

reference_images[].url

string

erforderlich

URL des Referenzbilds. Unterstützt HTTPS-URLs (öffentlich) oder base64-kodierte Daten-URLs (z. B. data:image/jpeg;base64,…).

resolution

string

Auflösung des Ausgabevideos

size

string

Größe des Ausgabevideos

user

string

Eine eindeutige Kennung, die Ihren Endbenutzer repräsentiert

Generiert aus dem Schema, das Router unter `GET /v2/models/xai/grok-imagine-video-1.5-preview/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

block_reason

string

Enthält in diesem Dokument nie einen Grund: Ein nicht leerer Blockierungsgrund ist eine Ablehnung durch die Eingabemoderation, die Router als Comfy Router-Fehler und nicht mit diesem Body beantwortet. Hier fehlt er, ist null oder leer.

model

string

Das Modell, mit dem das Video generiert wurde

status

string

In diesem Dokument fehlt er oder ist `done`. `pending` ist der Body einer Abfrage, die Router noch nicht abgeschlossen hat, und wird nie als `200` zurückgegeben; Router akzeptiert einen fehlenden Status, wenn `video.url` gefüllt ist, daher darf ein Aufrufer ihn nicht voraussetzen.Mögliche Werte: `done`

usage

object

Nutzungsinformationen für die Video-Generierungsanfrage

usage.cost_in_usd_ticks

integer

Die Kosten dieser Anfrage in USD-Ticks. Ein US-Cent entspricht 100.000.000 Ticks, ein US-Dollar also 10.000.000.000 Ticks.

video

object

erforderlich

Die abgeschlossene Generierung. Hier erforderlich, anders als im Abfrage-Dokument: Ein Endergebnis ohne `video.url` wird als Comfy Router-Fehler beantwortet, sodass ein `200` sie immer enthält.

video.duration

integer

Dauer des generierten Videos in Sekunden

video.respect_moderation

boolean

Ob das vom Modell generierte Video die Moderationsregeln einhält

video.url

string

erforderlich

In diesem Dokument nicht leer. Router meldet Erfolg nur, wenn dieses Blatt gefüllt ist; es ist die oben beschriebene erneut gehostete, von Comfy signierte URL oder xAIs eigene kurzlebige URL, wenn das erneute Hosten nicht durchgeführt werden konnte.

## Beispiele

### Eingaben
    
    
    {
      "duration": 4,
      "prompt": "a single red maple leaf falling onto still water, slow motion"
    }
    

### Ausgaben
    
    
    {
      "model": "grok-imagine-video-1.5",
      "status": "done",
      "usage": {
        "cost_in_usd_ticks": 3500000000
      },
      "video": {
        "duration": 4,
        "respect_moderation": true,
        "url": "https://example.invalid/xai/grok-imagine-video/generated.mp4"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/xai/grok-imagine-video-1-5-preview/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/xai/grok-imagine-video-1-5-preview/code)

[Grok Imagine Video 1.5 Lite](https://docs.comfy.org/de/development/comfy-router/models/xai/grok-imagine-video-1-5-lite/code)[Grok Imagine Video 1.5](https://docs.comfy.org/de/development/comfy-router/models/xai/grok-imagine-video-1-5/code)
