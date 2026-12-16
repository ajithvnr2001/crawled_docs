---
url: https://docs.comfy.org/de/development/comfy-router/models/fal/flux-3-max-i2v/code/
title: FLUX 3 Max I2V mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:28.973990+00:00
---

# FLUX 3 Max I2V mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/fal/flux-3-max-i2v/code/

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

# FLUX 3 Max I2V mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie fal/flux-3-max-i2v über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `fal/flux-3-max-i2v`, bereitgestellt von Comfy Router von fal. **Eingabe:** Bild, Text · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `fal/flux-3-max-i2v` **Endpunkt:** `POST https://api.comfy.org/v2/models/fal/flux-3-max-i2v`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "fal/flux-3-max-i2v",
            {
                "duration": 5,
                "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg",
                "prompt": "The monkey leans into his microphone and says, \"Welcome back to the show!\" The polar bear laughs and nods along, tapping the desk.",
                "resolution": "720p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("fal/flux-3-max-i2v", {
      duration: 5,
      image_url: "https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg",
      prompt: "The monkey leans into his microphone and says, \"Welcome back to the show!\" The polar bear laughs and nods along, tapping the desk.",
      resolution: "720p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/fal/flux-3-max-i2v \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"image_url\": \"https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg\", \"prompt\": \"The monkey leans into his microphone and says, \\\"Welcome back to the show!\\\" The polar bear laughs and nods along, tapping the desk.\", \"resolution\": \"720p\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/fal/flux-3-max-i2v/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, ob aus diesem Prozess oder aus einem anderen. [Warteschlangenzustellung](https://docs.comfy.org/de/development/comfy-router/queue) führt durch Status, Abbruch und Abholung.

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
                "fal/flux-3-max-i2v",
                {
                    "duration": 5,
                    "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg",
                    "prompt": "The monkey leans into his microphone and says, \"Welcome back to the show!\" The polar bear laughs and nods along, tapping the desk.",
                    "resolution": "720p",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannten Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Nutzlast des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("fal/flux-3-max-i2v", {
      duration: 5,
      image_url: "https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg",
      prompt: "The monkey leans into his microphone and says, \"Welcome back to the show!\" The polar bear laughs and nods along, tapping the desk.",
      resolution: "720p",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannten Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/fal/flux-3-max-i2v/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"image_url\": \"https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg\", \"prompt\": \"The monkey leans into his microphone and says, \\\"Welcome back to the show!\\\" The polar bear laughs and nods along, tapping the desk.\", \"resolution\": \"720p\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/fal/flux-3-max-i2v/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/fal/flux-3-max-i2v/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"auto\""

Seitenverhältnis des generierten Videos. auto ist 16:9 für einen Text-Prompt und folgt ansonsten dem ersten Bild.Mögliche Werte: `auto`, `21:9`, `2:1`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`

duration

integer

Standard:"5"

Dauer des generierten Videos in Sekunden, 5 bis 20. fal berechnet pro Sekunde dieses Werts.Bereich: `5` bis `20`

end_image_url

string

URL des optionalen End-Frames (PNG, JPEG oder WebP).

generate_audio

boolean

Standard:"true"

Generiert synchrones Audio. Der Preis bleibt gleich.

image_url

string

erforderlich

URL des Start-Frames (PNG, JPEG oder WebP).

prompt

string

erforderlich

Text-Prompt, der beschreibt, wie sich das Video aus dem Bild entwickelt.

reasoning_level

string

Standard:"\"high\""

Wie stark das Modell den Prompt vor der Generierung durchdenkt und erweitert. high ist langsamer. Der Preis bleibt gleich.Mögliche Werte: `low`, `high`

resolution

string

Standard:"\"720p\""

Auflösung des generierten Videos. 1080p kostet pro Sekunde mehr als 720p.Mögliche Werte: `720p`, `1080p`

seed

integer

Zufälliger Seed. Wird kein Seed angegeben, wird einer zufällig ausgewählt.

Generiert aus dem Schema, das Router unter `GET /v2/models/fal/flux-3-max-i2v/openapi.json` bereitstellt, also demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

seed

integer

Der für die Generierung verwendete Seed.

timings

object

Aufschlüsselung der Zeiten in Sekunden.

video

object

erforderlich

Die generierte Videodatei.

video.content_type

string

MIME-Typ der Videodatei.

video.duration

number

Dauer des Videos in Sekunden.

video.file_name

string

Name der Videodatei.

video.file_size

integer

Größe der Videodatei in Bytes.

video.fps

number

Bildrate des Videos.

video.height

integer

Höhe des Videos in Pixeln.

video.num_frames

integer

Anzahl der Frames im Video.

video.url

string

erforderlich

URL des generierten Videos.

video.width

integer

Breite des Videos in Pixeln.

## Beispiele

### Eingaben
    
    
    {
      "duration": 5,
      "image_url": "https://storage.googleapis.com/falserverless/example_inputs/veo31_i2v_input.jpg",
      "prompt": "The monkey leans into his microphone and says, \"Welcome back to the show!\" The polar bear laughs and nods along, tapping the desk.",
      "resolution": "720p"
    }
    

### Ausgaben
    
    
    {
      "seed": 42,
      "video": {
        "content_type": "video/mp4",
        "duration": 5.041666666666667,
        "file_name": "video.mp4",
        "file_size": 4404019,
        "fps": 24,
        "height": 704,
        "num_frames": 121,
        "url": "https://example.invalid/fal/flux-3-max/video.mp4",
        "width": 1280
      }
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/fal/flux-3-max-i2v/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/fal/flux-3-max-i2v/code)

[Crystal Video Upscaler](https://docs.comfy.org/de/development/comfy-router/models/fal/crystal-video-upscaler/code)[FLUX 3 Max Keyframes](https://docs.comfy.org/de/development/comfy-router/models/fal/flux-3-max-keyframes/code)
