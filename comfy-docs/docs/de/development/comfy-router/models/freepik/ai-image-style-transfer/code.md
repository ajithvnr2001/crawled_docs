---
url: https://docs.comfy.org/de/development/comfy-router/models/freepik/ai-image-style-transfer/code/
title: AI Image Style Transfer mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:04.226063+00:00
---

# AI Image Style Transfer mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/freepik/ai-image-style-transfer/code/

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



Freepik

# AI Image Style Transfer mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie freepik/ai-image-style-transfer über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router liefert.

Seite kopierenSeite kopieren

API-Referenz für `freepik/ai-image-style-transfer`, bereitgestellt von Comfy Router von Freepik. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy-SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `freepik/ai-image-style-transfer` **Endpunkt:** `POST https://api.comfy.org/v2/models/freepik/ai-image-style-transfer`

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
            "freepik/ai-image-style-transfer",
            {
                "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
                "reference_image": "https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80",
                "style_strength": 80,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("freepik/ai-image-style-transfer", {
      image: "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      reference_image: "https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80",
      style_strength: 80,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/freepik/ai-image-style-transfer \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\", \"reference_image\": \"https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80\", \"style_strength\": 80}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/freepik/ai-image-style-transfer/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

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
                "freepik/ai-image-style-transfer",
                {
                    "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
                    "reference_image": "https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80",
                    "style_strength": 80,
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("freepik/ai-image-style-transfer", {
      image: "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      reference_image: "https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80",
      style_strength: 80,
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/freepik/ai-image-style-transfer/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\", \"reference_image\": \"https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80\", \"style_strength\": 80}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/freepik/ai-image-style-transfer/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/freepik/ai-image-style-transfer/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

engine

string

Standard:"\"balanced\""

Engine-Preset für die StilübertragungMögliche Werte: `balanced`, `definio`, `illusio`, `3d_cartoon`, `colorful_anime`, `caricature`, `real`, `super_real`, `softy`

fixed_generation

boolean

Standard:"false"

Wenn aktiviert, erzeugt die Verwendung derselben Einstellungen konsistent dasselbe Bild.

flavor

string

Standard:"\"faithful\""

Variante des ÜbertragungsstilsMögliche Werte: `faithful`, `gen_z`, `psychedelia`, `detaily`, `clear`, `donotstyle`, `donotstyle_sharp`

image

string

erforderlich

Base64 oder URL des Bildes, auf das die Stilübertragung angewendet werden soll

is_portrait

boolean

Standard:"false"

Gibt an, ob das Bild als Porträt verarbeitet werden soll.

portrait_beautifier

string

Gesichtsverschönerung bei Porträtbildern. Wird nur verwendet, wenn `is_portrait` `true` ist.Mögliche Werte: `beautify_face`, `beautify_face_max`

portrait_style

string

Standard:"\"standard\""

Visueller Stil, der auf Porträtbilder angewendet wird. Wird nur verwendet, wenn `is_portrait` `true` ist.Mögliche Werte: `standard`, `pop`, `super_pop`

prompt

string

Prompt für das KI-Modell

reference_image

string

erforderlich

Base64 oder URL des Referenzbildes für die Stilübertragung

structure_strength

integer

Standard:"50"

Ermöglicht es, die Struktur des Originalbildes beizubehaltenBereich: `0` bis `100`

style_strength

integer

Standard:"100"

Prozentsatz der StilstärkeBereich: `0` bis `100`

webhook_url

string (uri)

Optionale Callback-URL für asynchrone Benachrichtigungen.Format: `uri`

Generiert aus dem Schema, das Router unter `GET /v2/models/freepik/ai-image-style-transfer/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

data

object

erforderlich

data.generated

string (uri)[]

erforderlich

Die Bild-URLs der abgeschlossenen Generierung. Im Dokument, das Router zurückgibt, vorhanden und nicht leer; diese Liste IST das Ergebnis. Die Hyperlinks stammen von Freepik selbst und laufen ab.

data.status

string

erforderlich

Mögliche Werte: `COMPLETED`

data.task_id

string (uuid)

Format: `uuid`

## Beispiele

### Eingaben
    
    
    {
      "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      "reference_image": "https://img.magnific.com/free-photo/beautiful-sunset_395237-33.jpg?w=740&q=80",
      "style_strength": 80
    }
    

### Ausgaben
    
    
    {
      "data": {
        "generated": [
          "https://example.invalid/freepik/ai-image-style-transfer/styled.png"
        ],
        "status": "COMPLETED",
        "task_id": "046b6c7f-0b8a-43b9-b35d-6489e6daee91"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/freepik/ai-image-style-transfer/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/freepik/ai-image-style-transfer/code)

[AI Image Relight](https://docs.comfy.org/de/development/comfy-router/models/freepik/ai-image-relight/code)[AI Image Upscaler Precision V2](https://docs.comfy.org/de/development/comfy-router/models/freepik/ai-image-upscaler-precision-v2/code)
