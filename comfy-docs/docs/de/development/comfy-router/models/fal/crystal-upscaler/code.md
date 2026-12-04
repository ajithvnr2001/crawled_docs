---
url: https://docs.comfy.org/de/development/comfy-router/models/fal/crystal-upscaler/code/
title: Crystal Upscaler mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:03.537510+00:00
---

# Crystal Upscaler mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/fal/crystal-upscaler/code/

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



fal

# Crystal Upscaler mit Comfy Router verwenden

Seite kopierenSeite kopieren

fal/crystal-upscaler über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `fal/crystal-upscaler`, bereitgestellt von Comfy Router über fal. **Eingabe:** Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`). Das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `fal/crystal-upscaler` **Endpunkt:** `POST https://api.comfy.org/v2/models/fal/crystal-upscaler`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erzeugt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "fal/crystal-upscaler",
            {
                "image_url": "https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png",
                "scale_factor": 2,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erzeugt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("fal/crystal-upscaler", {
      image_url: "https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png",
      scale_factor: 2,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/fal/crystal-upscaler \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png\", \"scale_factor\": 2}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/fal/crystal-upscaler/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde. Das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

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
                "fal/crystal-upscaler",
                {
                    "image_url": "https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png",
                    "scale_factor": 2,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist. Dabei wird das vom Server genannte Retry-After abgewartet.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("fal/crystal-upscaler", {
      image_url: "https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png",
      scale_factor: 2,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist. Dabei wird das vom Server genannte Retry-After abgewartet.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/fal/crystal-upscaler/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png\", \"scale_factor\": 2}"
    
    # 2. Abfragen, bis der Status COMPLETED ist. Dabei werden die Retry-After-Sekunden abgewartet, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/fal/crystal-upscaler/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/fal/crystal-upscaler/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

creativity

number

Standard:"0"

Wie viele neue Details das Modell hinzuerfinden darf. 0 bleibt am nächsten an der Eingabe.Bereich: `0` bis `10`

image_url

string

erforderlich

URL des Eingabebildes (JPEG, PNG, WebP, GIF oder AVIF, höchstens 100 MB).

output_format

string

Standard:"\"jpg\""

Ausgabeformat des Bildes: png oder jpg.

scale_factor

number

Standard:"2"

Faktor, der auf jede Seite des Eingabebildes angewendet wird. fal rechnet pro Ausgabe-Megapixel ab, daher wächst der Preis mit dem Quadrat dieses Wertes.Bereich: `1` bis `200`

Generiert aus dem Schema, das Router unter `GET /v2/models/fal/crystal-upscaler/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

images

object[]

erforderlich

Die hochskalierten Bilder.

images[].content_type

string

MIME-Typ der Bilddatei.

images[].file_name

string

Name der Bilddatei.

images[].file_size

integer

Größe der Bilddatei in Bytes.

images[].height

integer

Höhe des Bildes in Pixeln. fal sendet null.

images[].url

string

erforderlich

URL des hochskalierten Bildes.

images[].width

integer

Breite des Bildes in Pixeln. fal sendet null.

## Beispiele

### Eingaben
    
    
    {
      "image_url": "https://storage.googleapis.com/falserverless/gallery/patina-blog-hero-render.png",
      "scale_factor": 2
    }
    

### Ausgaben
    
    
    {
      "images": [
        {
          "content_type": "image/png",
          "file_name": "upscaled.png",
          "file_size": 1412332,
          "height": null,
          "url": "https://example.invalid/fal/crystal-upscaler/upscaled.png",
          "width": null
        }
      ]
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/fal/crystal-upscaler/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/fal/crystal-upscaler/code)

[Eleven V4](https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-v4/code)[Crystal Video Upscaler](https://docs.comfy.org/de/development/comfy-router/models/fal/crystal-video-upscaler/code)
