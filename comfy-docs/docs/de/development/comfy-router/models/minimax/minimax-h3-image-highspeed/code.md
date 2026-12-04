---
url: https://docs.comfy.org/de/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code/
title: MiniMax H3 Image Highspeed mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:11.350684+00:00
---

# MiniMax H3 Image Highspeed mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code/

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



MiniMax

# MiniMax H3 Image Highspeed mit Comfy Router verwenden

Seite kopierenSeite kopieren

minimax/minimax-h3-image-highspeed über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `minimax/minimax-h3-image-highspeed`, bereitgestellt von Comfy Router von MiniMax. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `minimax/minimax-h3-image-highspeed` **Endpunkt:** `POST https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed`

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
            "minimax/minimax-h3-image-highspeed",
            {
                "area": "1K",
                "prompt": "A single red maple leaf resting on a plain white background.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("minimax/minimax-h3-image-highspeed", {
      area: "1K",
      prompt: "A single red maple leaf resting on a plain white background.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"area\": \"1K\", \"prompt\": \"A single red maple leaf resting on a plain white background.\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, von diesem Prozess oder von einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "minimax/minimax-h3-image-highspeed",
                {
                    "area": "1K",
                    "prompt": "A single red maple leaf resting on a plain white background.",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("minimax/minimax-h3-image-highspeed", {
      area: "1K",
      prompt: "A single red maple leaf resting on a plain white background.",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"area\": \"1K\", \"prompt\": \"A single red maple leaf resting on a plain white background.\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/minimax/minimax-h3-image-highspeed/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

area

string

Ebene des Ausgabebereichs, wenn `size` weggelassen wird oder `auto` ist. Einer von `1K`, `2K`, `4K` (Standard).

aspect_ratio

string

Seitenverhältnis der Ausgabe, wenn `size` weggelassen wird oder `auto` ist. `auto` (Standard) oder `X:Y` zwischen 1:3 und 3:1, zum Beispiel `16:9`.

disable_prompt_enhanced

boolean

Standard:"false"

Schaltet die Prompt-Erweiterung von MiniMax ab. Erfordert eine feste `size` oder ein `X:Y` `aspect_ratio`.

images

object[]

Optionale Referenzbilder. Sind sie vorhanden, läuft die Anfrage als Bildbearbeitung, genau wie auf der edits-Route.

images[].image_url

string

erforderlich

Eine öffentliche http(s)-URL oder eine `data:image/<format>;base64,`-URI. JPEG, PNG, WEBP, HEIC oder HEIF, jede Seite 128 bis 8192 px, die lange Seite höchstens 4-mal so lang wie die kurze Seite.

model

string

Modellname. `MiniMax-H3-Image` oder `MiniMax-H3-Image-Highspeed`. Router-Aufrufer können dieses Feld weglassen oder null senden; Router trägt das Modell ein, das durch den Anfragepfad ausgewählt wurde.

n

integer

Standard:"1"

Anzahl der Bilder. Eingabe-Tokens werden pro Bild einmal berechnet.Bereich: `1` bis `10`

output_compression

integer

Kompressionsqualität für `jpeg` und `webp`, Standard 95.Bereich: `0` bis `100`

output_format

string

Ausgabeformat des Bildes. Einer von `png`, `jpeg`, `jpg` (Standard), `webp`.

prompt

string

erforderlich

Textbeschreibung des Bildes. Mit `images` die Beschreibung der Bearbeitung; die Referenzbilder sind Bild 1, Bild 2 und so weiter, in der Reihenfolge des Arrays.

size

string

Ausgabegröße, `auto` (Standard) oder `WIDTHxHEIGHT`, zum Beispiel `2720x1536`. Eine feste Größe muss eine Fläche von 655,360 bis 20,000,000 Pixeln und ein Seitenverhältnis zwischen 1:3 und 3:1 haben und kann nicht mit `aspect_ratio` oder `area` kombiniert werden.

Generiert aus dem Schema, das Router unter `GET /v2/models/minimax/minimax-h3-image-highspeed/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created

integer

Format: `int64`

data

object[]

data[].error

object

Nur vorhanden, wenn dieses Bild fehlgeschlagen ist oder zurückgehalten wurde.

data[].error.code

string

data[].error.message

string

data[].revised_prompt

string

Der Prompt, den MiniMax für dieses Bild verwendet hat.

data[].size

string

Tatsächliche Bildgröße als `WIDTHxHEIGHT`.

data[].url

string

URL des generierten Bildes. Sie läuft ab, laden Sie das Bild daher herunter.

output_format

string

request_id

string

usage

object

Token-Nutzung der erfolgreichen Bilder. Sie bildet die Grundlage für die Abrechnung.

usage.generated_images

integer

usage.input_tokens

integer

usage.input_tokens_details

object

usage.input_tokens_details.image_tokens

integer

usage.input_tokens_details.text_tokens

integer

usage.output_tokens

integer

usage.output_tokens_details

object

usage.output_tokens_details.image_tokens

integer

usage.total_tokens

integer

## Beispiele

### Eingaben
    
    
    {
      "area": "1K",
      "prompt": "A single red maple leaf resting on a plain white background."
    }
    

### Ausgaben
    
    
    {
      "created": 1794300000,
      "data": [
        {
          "size": "1024x1024",
          "url": "https://example.invalid/minimax/minimax-h3-image/generated.jpg"
        }
      ],
      "output_format": "jpeg",
      "request_id": "06a1b2c3d4e5f60718293a4b5c6d7e8f",
      "usage": {
        "generated_images": 1,
        "input_tokens": 10,
        "input_tokens_details": {
          "image_tokens": 0,
          "text_tokens": 10
        },
        "output_tokens": 1024,
        "output_tokens_details": {
          "image_tokens": 1024
        },
        "total_tokens": 1034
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)

[Rigging](https://docs.comfy.org/de/development/comfy-router/models/meshy/rigging/code)[MiniMax H3 Image](https://docs.comfy.org/de/development/comfy-router/models/minimax/minimax-h3-image/code)
