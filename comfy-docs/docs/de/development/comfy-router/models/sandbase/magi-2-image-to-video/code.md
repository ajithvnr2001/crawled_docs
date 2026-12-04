---
url: https://docs.comfy.org/de/development/comfy-router/models/sandbase/magi-2-image-to-video/code/
title: Magi 2 Image To Video mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:18.143123+00:00
---

# Magi 2 Image To Video mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/sandbase/magi-2-image-to-video/code/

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



Sandbase

# Magi 2 Image To Video mit Comfy Router verwenden

Seite kopierenSeite kopieren

sandbase/magi-2-image-to-video über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `sandbase/magi-2-image-to-video`, bereitgestellt von Comfy Router über Sandbase. **Eingabe:** Bild, Text · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `sandbase/magi-2-image-to-video` **Endpunkt:** `POST https://api.comfy.org/v2/models/sandbase/magi-2-image-to-video`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "sandbase/magi-2-image-to-video",
            {
                "aspect_ratio": "16:9",
                "duration": 5,
                "generate_audio": True,
                "image": "https://cdn.example.com/first-frame.jpg",
                "prompt": "The jazz band starts playing; the camera slowly pushes in.",
                "resolution": "1080p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("sandbase/magi-2-image-to-video", {
      aspect_ratio: "16:9",
      duration: 5,
      generate_audio: true,
      image: "https://cdn.example.com/first-frame.jpg",
      prompt: "The jazz band starts playing; the camera slowly pushes in.",
      resolution: "1080p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/sandbase/magi-2-image-to-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"generate_audio\": true, \"image\": \"https://cdn.example.com/first-frame.jpg\", \"prompt\": \"The jazz band starts playing; the camera slowly pushes in.\", \"resolution\": \"1080p\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/sandbase/magi-2-image-to-video/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "sandbase/magi-2-image-to-video",
                {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "generate_audio": True,
                    "image": "https://cdn.example.com/first-frame.jpg",
                    "prompt": "The jazz band starts playing; the camera slowly pushes in.",
                    "resolution": "1080p",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("sandbase/magi-2-image-to-video", {
      aspect_ratio: "16:9",
      duration: 5,
      generate_audio: true,
      image: "https://cdn.example.com/first-frame.jpg",
      prompt: "The jazz band starts playing; the camera slowly pushes in.",
      resolution: "1080p",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/sandbase/magi-2-image-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"generate_audio\": true, \"image\": \"https://cdn.example.com/first-frame.jpg\", \"prompt\": \"The jazz band starts playing; the camera slowly pushes in.\", \"resolution\": \"1080p\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden jeder Antwort abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/sandbase/magi-2-image-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/sandbase/magi-2-image-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"16:9\""

Seitenverhältnis der Ausgabe.Mögliche Werte: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`

duration

integer

Standard:"5"

Dauer des Videos in Sekunden, von 4 bis 30. Die Abbuchung erfolgt pro Sekunde.Bereich: `4` bis `30`

end_image

string

Optionale öffentliche HTTPS-URL des letzten Frames.

generate_audio

boolean

Standard:"true"

Audio zusammen mit dem Video generieren. Der Preis ist mit und ohne Audio gleich.

image

string

erforderlich

Öffentliche HTTPS-URL des ersten Frames. JPEG, PNG, WebP, BMP, TIFF, GIF oder HEIC, unter 30 MB.

prompt

string

erforderlich

Beschreiben Sie die Bewegung und den Ton.

resolution

string

Standard:"\"1080p\""

Auflösung der Ausgabe. Es wird nur 1080p angeboten.Mögliche Werte: `1080p`

seed

integer

Optionaler Seed für Reproduzierbarkeit. Lassen Sie ihn weg, um einen zufälligen Seed zu erhalten.Bereich: `0` bis `4294967295`Format: `int64`

Generiert aus dem Schema, das Router unter `GET /v2/models/sandbase/magi-2-image-to-video/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

object

Wird bei einem fehlgeschlagenen oder in eine Zeitüberschreitung gelaufenen Lauf gesetzt.

error.message

string

error.type

string

id

string

erforderlich

Opake Run-ID. Verwenden Sie sie genau so, wie sie zurückgegeben wurde.

model

string

Die Sandbase-Modell-ID, zum Beispiel `sandai/magi-2/text-to-video`.

outputs

object[]

Die generierten Ausgänge. Wird weggelassen, solange der Lauf nicht abgeschlossen ist, und ebenso bei einem abgeschlossenen Lauf, dessen Ausgabe Sandbase noch nicht übertragen hat.

outputs[].content_type

string

Der MIME-Typ des Ausgangs.

outputs[].url

string

Die URL des Ausgangs.

status

string

erforderlich

Status: pending, running, completed, failed oder timeout.

usage

object

Modellspezifische Details zur Nutzung, sofern Sandbase sie meldet.

## Beispiele

### Eingaben
    
    
    {
      "aspect_ratio": "16:9",
      "duration": 5,
      "generate_audio": true,
      "image": "https://cdn.example.com/first-frame.jpg",
      "prompt": "The jazz band starts playing; the camera slowly pushes in.",
      "resolution": "1080p"
    }
    

### Ausgaben
    
    
    {
      "id": "7b14644a-2110-4c80-951a-b216233e04fb",
      "model": "sandai/magi-2/text-to-video",
      "outputs": [
        {
          "content_type": "video/mp4",
          "url": "https://example.invalid/sandbase/magi-2/output.mp4"
        }
      ],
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/sandbase/magi-2-image-to-video/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/sandbase/magi-2-image-to-video/code)

[Gen 4 Turbo](https://docs.comfy.org/de/development/comfy-router/models/runway/gen4-turbo/code)[Magi 2 Reference To Video](https://docs.comfy.org/de/development/comfy-router/models/sandbase/magi-2-reference-to-video/code)
