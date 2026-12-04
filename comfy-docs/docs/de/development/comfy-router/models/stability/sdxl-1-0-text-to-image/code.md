---
url: https://docs.comfy.org/de/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code/
title: Sdxl 1.0 Text To Image mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:20.309034+00:00
---

# Sdxl 1.0 Text To Image mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code/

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



Stability

# Sdxl 1.0 Text To Image mit Comfy Router verwenden

Seite kopierenSeite kopieren

stability/sdxl-1.0-text-to-image über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `stability/sdxl-1.0-text-to-image`, bereitgestellt von Comfy Router von Stability. **Eingabe:** Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über direktes HTTP. **Modell-ID:** `stability/sdxl-1.0-text-to-image` **Endpunkt:** `POST https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image`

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
            "stability/sdxl-1.0-text-to-image",
            {
                "samples": 1,
                "seed": 12345,
                "steps": 30,
                "text_prompts": [
                    {
                        "text": "a lighthouse on a cliff at sunset, oil painting",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("stability/sdxl-1.0-text-to-image", {
      samples: 1,
      seed: 12345,
      steps: 30,
      text_prompts: [
        {
          text: "a lighthouse on a cliff at sunset, oil painting",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"samples\": 1, \"seed\": 12345, \"steps\": 30, \"text_prompts\": [{\"text\":\"a lighthouse on a cliff at sunset, oil painting\"}]}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgerufen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "stability/sdxl-1.0-text-to-image",
                {
                    "samples": 1,
                    "seed": 12345,
                    "steps": 30,
                    "text_prompts": [
                        {
                            "text": "a lighthouse on a cliff at sunset, oil painting",
                        },
                    ],
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("stability/sdxl-1.0-text-to-image", {
      samples: 1,
      seed: 12345,
      steps: 30,
      text_prompts: [
        {
          text: "a lighthouse on a cliff at sunset, oil painting",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"samples\": 1, \"seed\": 12345, \"steps\": 30, \"text_prompts\": [{\"text\":\"a lighthouse on a cliff at sunset, oil painting\"}]}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden abwarten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/stability/sdxl-1.0-text-to-image/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

cfg_scale

number

Wie streng das Bild dem Prompt folgt. Standard: 7.Bereich: `0` bis `35`

clip_guidance_preset

string

Stabilitys CLIP-Guidance-Preset, zum Beispiel `NONE`.

extras

object

Wird aus Kompatibilitätsgründen akzeptiert und ignoriert.

height

integer

Nur für Text zu Bild. Ausgabehöhe; muss zusammen mit `width` eine von SDXL 1.0 unterstützte Größe ergeben. Standard: 1024.

image_strength

number

Nur für Bild zu Bild. Wie viel vom Quellbild behalten wird.Bereich: `0` bis `1`

init_image

string (uri)

Nur für Bild zu Bild, dort erforderlich. Eine von Comfy signierte Asset-URL des Quellbilds.Format: `uri`

init_image_mode

string

Nur für Bild zu Bild. Ob `image_strength` oder der Schrittplan steuert, wie viel vom Quellbild behalten wird. Standard: IMAGE_STRENGTH.Mögliche Werte: `IMAGE_STRENGTH`, `STEP_SCHEDULE`

sampler

string

Stabilitys Sampler-Name, zum Beispiel `K_DPMPP_2M`.

samples

integer

Anzahl der zu generierenden Bilder. Standard: 1. Jedes zurückgegebene Bild wird abgerechnet.Bereich: `1` bis `10`

seed

integer

Seed für den gesamten Batch. 0 oder ausgelassen wählt einen zufälligen Seed.Bereich: `0` bis `…`

step_schedule_end

number

Nur für Bild zu Bild, mit `init_image_mode` STEP_SCHEDULE.Bereich: `0` bis `1`

step_schedule_start

number

Nur für Bild zu Bild, mit `init_image_mode` STEP_SCHEDULE.Bereich: `0` bis `1`

steps

integer

Schritte der Diffusion. Standard: 30.Bereich: `10` bis `30`

style_preset

string

Stability-Stil-Preset, zum Beispiel `photographic`.

text_prompts

object[]

erforderlich

Prompts, jeweils mit optionaler Gewichtung. Eine negative Gewichtung macht daraus einen Negativ-Prompt.

text_prompts[].text

string

erforderlich

text_prompts[].weight

number

width

integer

Nur für Text zu Bild. Ausgabebreite; muss zusammen mit `height` eine von SDXL 1.0 unterstützte Größe ergeben. Standard: 1024.

Generiert aus dem Schema, das Router unter `GET /v2/models/stability/sdxl-1.0-text-to-image/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

finish_reason

string

erforderlich

Bei einer 200 immer SUCCESS.

image

string (uri)

erforderlich

Von Comfy signierte URL des (ersten) PNG-Bilds, gültig für bis zu 24 Stunden.Format: `uri`

images

string (uri)[]

Nur SDXL, wenn mehr als ein Bild zurückgegeben wurde. Jede von Comfy signierte Bild-URL in Ausgabereihenfolge, jeweils gültig für bis zu 24 Stunden.

seed

integer

erforderlich

Der Seed, mit dem das Bild generiert wurde.

## Beispiele

### Eingaben
    
    
    {
      "samples": 1,
      "seed": 12345,
      "steps": 30,
      "text_prompts": [
        {
          "text": "a lighthouse on a cliff at sunset, oil painting"
        }
      ]
    }
    

### Ausgaben
    
    
    {
      "finish_reason": "SUCCESS",
      "image": "https://example.invalid/stability/image.png",
      "seed": 12345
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code)

[Sdxl 1.0 Masking](https://docs.comfy.org/de/development/comfy-router/models/stability/sdxl-1-0-masking/code)[Stable Fast 3D](https://docs.comfy.org/de/development/comfy-router/models/stability/stable-fast-3d/code)
