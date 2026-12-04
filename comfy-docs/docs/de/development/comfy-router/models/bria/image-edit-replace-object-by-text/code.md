---
url: https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-replace-object-by-text/code/
title: Image Edit Replace Object By Text mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:00.129383+00:00
---

# Image Edit Replace Object By Text mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-replace-object-by-text/code/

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



Bria

# Image Edit Replace Object By Text mit Comfy Router verwenden

Seite kopierenSeite kopieren

bria/image-edit-replace-object-by-text über Comfy Router aufrufen: Endpoint, Anfrageform und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `bria/image-edit-replace-object-by-text`, bereitgestellt von Comfy Router von Bria. **Eingabe:** Bild, Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `bria/image-edit-replace-object-by-text` **Endpunkt:** `POST https://api.comfy.org/v2/models/bria/image-edit-replace-object-by-text`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "bria/image-edit-replace-object-by-text",
            {
                "image": "https://img.freepik.com/free-psd/close-up-delicious-apple_23-2151868338.jpg",
                "instruction": "Replace the pie with a chocolate cake",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("bria/image-edit-replace-object-by-text", {
      image: "https://img.freepik.com/free-psd/close-up-delicious-apple_23-2151868338.jpg",
      instruction: "Replace the pie with a chocolate cake",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bria/image-edit-replace-object-by-text \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.freepik.com/free-psd/close-up-delicious-apple_23-2151868338.jpg\", \"instruction\": \"Replace the pie with a chocolate cake\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bria/image-edit-replace-object-by-text/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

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
                "bria/image-edit-replace-object-by-text",
                {
                    "image": "https://img.freepik.com/free-psd/close-up-delicious-apple_23-2151868338.jpg",
                    "instruction": "Replace the pie with a chocolate cake",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # So lange abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("bria/image-edit-replace-object-by-text", {
      image: "https://img.freepik.com/free-psd/close-up-delicious-apple_23-2151868338.jpg",
      instruction: "Replace the pie with a chocolate cake",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // So lange abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bria/image-edit-replace-object-by-text/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.freepik.com/free-psd/close-up-delicious-apple_23-2151868338.jpg\", \"instruction\": \"Replace the pie with a chocolate cake\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist; dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bria/image-edit-replace-object-by-text/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/bria/image-edit-replace-object-by-text/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

image

string

erforderlich

Das zu bearbeitende Bild. Unterstützte Eingabetypen sind ein Base64-kodierter String oder eine URL, die auf eine öffentlich zugängliche Bilddatei verweist. Akzeptierte Formate: JPEG, JPG, PNG, WEBP.

instruction

string

erforderlich

Eine Textanweisung, die die Ersetzung beschreibt (zum Beispiel „Ersetzen Sie den roten Apfel durch eine grüne Birne“).

Generiert aus dem Schema, das der Router unter `GET /v2/models/bria/image-edit-replace-object-by-text/openapi.json` bereitstellt, also demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

object

Fehlerobjekt (nur vorhanden, wenn der Status ERROR ist)

error.code

integer

Fehlercode.

error.details

string

Zusätzliche Fehlerdetails.

error.message

string

Fehlermeldung.

request_id

string

Eindeutige Kennung der Anfrage.

result

object

Ergebnisobjekt (nur vorhanden, wenn der Status COMPLETED ist)

result.image_url

string

URL des generierten/bearbeiteten Bildes.

result.prompt

string

Ursprünglicher Prompt.

result.refined_prompt

string

Überarbeitete Version des Prompts, oder null bei einer abgeschlossenen Generierung, die Bria nicht überarbeitet hat. Nullable, weil der Schlüssel vorhanden ist und null trägt, statt ausgelassen zu werden; live beobachtet bei bria/image-edit-gen-fill.

result.seed

integer

Der für die Generierung verwendete Seed.

result.structured_instruction

string

Die strukturierte Anweisung, ein als String serialisiertes JSON-Dokument, das `/v2/structured_instruction/generate` zurückgibt. Diese Operation füllt keine der beiden URLs.

result.structured_prompt

string

Der detaillierte strukturierte JSON-Prompt.

result.video_url

string

URL des generierten Videos.

status

string

Aktueller Status der Anfrage.Mögliche Werte: `IN_PROGRESS`, `COMPLETED`, `ERROR`, `UNKNOWN`

## Beispiele

### Eingaben
    
    
    {
      "image": "https://img.freepik.com/free-psd/close-up-delicious-apple_23-2151868338.jpg",
      "instruction": "Replace the pie with a chocolate cake"
    }
    

### Ausgaben
    
    
    {
      "request_id": "0b3f9d7e-2c41-4a8b-9f10-6d5c8e2a4b71",
      "result": {
        "image_url": "https://example.invalid/bria/image-edit-replace-object-by-text/generated.png",
        "seed": 42
      },
      "status": "COMPLETED"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/bria/image-edit-replace-object-by-text/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/bria/image-edit-replace-object-by-text/code)

[Image Edit Replace Background](https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-replace-background/code)[Image Edit Reseason](https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-reseason/code)
