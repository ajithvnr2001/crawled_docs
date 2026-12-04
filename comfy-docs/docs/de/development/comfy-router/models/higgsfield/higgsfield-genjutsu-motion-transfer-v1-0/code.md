---
url: https://docs.comfy.org/de/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code/
title: Higgsfield Genjutsu Motion Transfer V1.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:07.233637+00:00
---

# Higgsfield Genjutsu Motion Transfer V1.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code/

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



Higgsfield

# Higgsfield Genjutsu Motion Transfer V1.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie higgsfield/higgsfield-genjutsu-motion-transfer-v1.0 über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `higgsfield/higgsfield-genjutsu-motion-transfer-v1.0`, bereitgestellt von Comfy Router aus Higgsfield. **Eingabe:** Video, Bild, Text · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `higgsfield/higgsfield-genjutsu-motion-transfer-v1.0` **Endpunkt:** `POST https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "higgsfield/higgsfield-genjutsu-motion-transfer-v1.0",
            {
                "image_urls": ["https://cdn.example.com/character.jpg"],
                "prompt": "Keep the camera move and recast the dancer as the character in the reference image",
                "resolution": "720p",
                "video_url": "https://cdn.example.com/source.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("higgsfield/higgsfield-genjutsu-motion-transfer-v1.0", {
      image_urls: ["https://cdn.example.com/character.jpg"],
      prompt: "Keep the camera move and recast the dancer as the character in the reference image",
      resolution: "720p",
      video_url: "https://cdn.example.com/source.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_urls\": [\"https://cdn.example.com/character.jpg\"], \"prompt\": \"Keep the camera move and recast the dancer as the character in the reference image\", \"resolution\": \"720p\", \"video_url\": \"https://cdn.example.com/source.mp4\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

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
                "higgsfield/higgsfield-genjutsu-motion-transfer-v1.0",
                {
                    "image_urls": ["https://cdn.example.com/character.jpg"],
                    "prompt": "Keep the camera move and recast the dancer as the character in the reference image",
                    "resolution": "720p",
                    "video_url": "https://cdn.example.com/source.mp4",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server genannten Retry-After-Sekunden abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Nutzlast des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("higgsfield/higgsfield-genjutsu-motion-transfer-v1.0", {
      image_urls: ["https://cdn.example.com/character.jpg"],
      prompt: "Keep the camera move and recast the dancer as the character in the reference image",
      resolution: "720p",
      video_url: "https://cdn.example.com/source.mp4",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server genannten Retry-After-Sekunden abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage führt hier zu einer Ablehnung.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_urls\": [\"https://cdn.example.com/character.jpg\"], \"prompt\": \"Keep the camera move and recast the dancer as the character in the reference image\", \"resolution\": \"720p\", \"video_url\": \"https://cdn.example.com/source.mp4\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist; dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

image_urls

string[]

erforderlich

URLs von 1 bis 8 Referenzbildern für Besetzung, Ort und Stil.

prompt

string

Optionale Guidance für die Neubesetzung.

resolution

string

Standard:"\"720p\""

Ausgabeauflösung: 480p, 720p oder 1080p.

video_url

string

erforderlich

URL des Quellvideos, dessen Bewegung, Kamera und Timing beibehalten werden. Mindestens 4 Sekunden; ein längeres Video wird auf 30 Sekunden gekürzt.

Generiert aus dem Schema, das Router unter `GET /v2/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cancel_url

string

Absolute URL zum Abbrechen einer Anfrage, bevor die Verarbeitung beginnt.

error

string

Fehlerdetails, gesetzt, wenn `status` `failed` ist.

request_id

string

erforderlich

Stabile Kennung für Polling, Abbruch und Support.

status

string

erforderlich

Aktueller Status der Anfrage.Mögliche Werte: `queued`, `in_progress`, `nsfw`, `failed`, `completed`, `canceled`

status_url

string

Absolute URL zum Abfragen, bis die Anfrage einen Endzustand erreicht.

video

object

Eine Medienausgabe von Higgsfield.

video.url

string

erforderlich

URL zum Herunterladen der generierten Medien.

## Beispiele

### Eingaben
    
    
    {
      "image_urls": [
        "https://cdn.example.com/character.jpg"
      ],
      "prompt": "Keep the camera move and recast the dancer as the character in the reference image",
      "resolution": "720p",
      "video_url": "https://cdn.example.com/source.mp4"
    }
    

### Ausgaben
    
    
    {
      "cancel_url": "https://api.higgsfield.ai/requests/2e9b7c44-81d3-4f0a-a6e5-3b9d0c71f5a8/cancel",
      "request_id": "2e9b7c44-81d3-4f0a-a6e5-3b9d0c71f5a8",
      "status": "completed",
      "status_url": "https://api.higgsfield.ai/requests/2e9b7c44-81d3-4f0a-a6e5-3b9d0c71f5a8/status",
      "video": {
        "url": "https://example.invalid/higgsfield/higgsfield-genjutsu-motion-transfer-v1.0/generated.mp4"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code)

[Starfish](https://docs.comfy.org/de/development/comfy-router/models/heygen/starfish/code)[Higgsfield Kling 3.4k](https://docs.comfy.org/de/development/comfy-router/models/higgsfield/higgsfield-kling-3-4k/code)
