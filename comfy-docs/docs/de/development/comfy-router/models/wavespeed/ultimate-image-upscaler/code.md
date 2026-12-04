---
url: https://docs.comfy.org/de/development/comfy-router/models/wavespeed/ultimate-image-upscaler/code/
title: Ultimate Image Upscaler mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:26.536576+00:00
---

# Ultimate Image Upscaler mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/wavespeed/ultimate-image-upscaler/code/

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



WaveSpeed

# Ultimate Image Upscaler mit Comfy Router verwenden

Seite kopierenSeite kopieren

wavespeed/ultimate-image-upscaler über Comfy Router aufrufen: Endpunkt, Aufbau der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `wavespeed/ultimate-image-upscaler`, bereitgestellt von Comfy Router aus WaveSpeed. **Eingabe:** Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `wavespeed/ultimate-image-upscaler` **Endpunkt:** `POST https://api.comfy.org/v2/models/wavespeed/ultimate-image-upscaler`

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
            "wavespeed/ultimate-image-upscaler",
            {
                "image": "https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg",
                "target_resolution": "4k",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("wavespeed/ultimate-image-upscaler", {
      image: "https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg",
      target_resolution: "4k",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/wavespeed/ultimate-image-upscaler \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg\", \"target_resolution\": \"4k\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/wavespeed/ultimate-image-upscaler/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "wavespeed/ultimate-image-upscaler",
                {
                    "image": "https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg",
                    "target_resolution": "4k",
                },
            )
            print("request_id:", handle.request_id)  # mit der Model ID alles, was ein anderer Prozess benötigt
    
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
    const handle = await comfy.models.submit("wavespeed/ultimate-image-upscaler", {
      image: "https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg",
      target_resolution: "4k",
    });
    console.log("requestId:", handle.requestId); // mit der Model ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/wavespeed/ultimate-image-upscaler/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg\", \"target_resolution\": \"4k\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/wavespeed/ultimate-image-upscaler/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/wavespeed/ultimate-image-upscaler/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

enable_base64_output

boolean

Standard:"false"

Wenn aktiviert, wird die Ausgabe in einen BASE64-String kodiert statt in eine URL.

image

string

erforderlich

Die URL des Bildes, das hochskaliert werden soll.

output_format

string

Standard:"\"jpeg\""

Das Format des Ausgabebildes.Mögliche Werte: `jpeg`, `png`, `webp`

target_resolution

string

Standard:"\"4k\""

Die Zielauflösung des Ausgabebildes.Mögliche Werte: `2k`, `4k`, `8k`

Generiert aus dem Schema, das der Router unter `GET /v2/models/wavespeed/ultimate-image-upscaler/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

integer

Der eigene Envelope-Statuscode von WavespeedAI, der einen HTTP-Status spiegelt (200 im Dokument, das dieses Schema beschreibt). Wavespeed meldet einige Fehler hier statt im Transportstatus.

data

object

erforderlich

data.created_at

string

ISO-8601-Zeitstempel, wann Wavespeed die Vorhersage erstellt hat.

data.error

string

Der Freitext-Fehlergrund von Wavespeed, ein leerer String, wenn keiner vorliegt. Eine Vorhersage, die tatsächlich fehlgeschlagen ist, erreicht einen Router-Aufrufer als Comfy Router-Fehler und nicht als dieses Dokument.

data.id

string

Wavespeeds Bezeichner für die Vorhersage, die der Router übermittelt und abgefragt hat.

data.model

string

Die Wavespeed-Modell-ID, mit der die Vorhersage ausgeführt wurde.

data.outputs

string[]

erforderlich

Die fertige Generierung. Im Dokument, das der Router zurückgibt, vorhanden und nicht leer; diese Liste IST das Ergebnis. Jedes Element ist eine URL zum generierten Inhalt: ein MP4 für `wavespeed/flashvsr`, ein Bild für die beiden Upscaler, oder bei den beiden Bild-IDs, wenn die Anfrage `enable_base64_output` gesetzt hat, die base64-kodierten Bytes selbst. Die Hyperlinks stammen von Wavespeed und laufen ab.

data.status

string

erforderlich

Der Endzustand der Vorhersage, so wie Wavespeed ihn geschrieben hat. Hier nicht auf ein Enum eingeschränkt: Der Router reicht den Wert unverändert weiter und der Poll-Classifier wandelt ihn vor dem Vergleich in Kleinbuchstaben um, daher kann ein Erfolg legitimerweise als `completed`, `succeeded`, `success` oder `done` ankommen, in beliebiger Groß- und Kleinschreibung.

data.timings

object

Wavespeeds eigene Zeitmessungen.

data.timings.inference

integer

Inferenzzeit in Millisekunden. Wavespeeds Zahl, nicht die Abbuchung von Comfy.

data.urls

object

Wavespeeds eigene Hyperlinks für die Vorhersage.

data.urls.get

string

Die URL des Vorhersageergebnisses, die der Router abgefragt hat.

message

string

Statusmeldung des Envelopes, zum Beispiel `success`.

## Beispiele

### Eingaben
    
    
    {
      "image": "https://images.pexels.com/photos/346529/pexels-photo-346529.jpeg",
      "target_resolution": "4k"
    }
    

### Ausgaben
    
    
    {
      "code": 200,
      "data": {
        "created_at": "2027-01-01T00:00:00Z",
        "error": "",
        "id": "3f6c1a90-2b47-4d18-9a55-7c0e8b21d4f3",
        "outputs": [
          "https://example.invalid/wavespeed/ultimate-image-upscaler/upscaled.png"
        ],
        "status": "completed",
        "timings": {
          "inference": 9100
        }
      },
      "message": "success"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/wavespeed/ultimate-image-upscaler/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/wavespeed/ultimate-image-upscaler/code)

[Seedvr 2](https://docs.comfy.org/de/development/comfy-router/models/wavespeed/seedvr2/code)[Grok Imagine Image 2.0](https://docs.comfy.org/de/development/comfy-router/models/xai/grok-imagine-image-2-0/code)
