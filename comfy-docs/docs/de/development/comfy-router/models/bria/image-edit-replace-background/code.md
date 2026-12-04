---
url: https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-replace-background/code/
title: Image Edit Replace Background mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:59.985984+00:00
---

# Image Edit Replace Background mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-replace-background/code/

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

# Image Edit Replace Background mit Comfy Router verwenden

Seite kopierenSeite kopieren

bria/image-edit-replace-background über Comfy Router aufrufen: Endpoint, Anfrageform und Antwort des Routers.

Seite kopierenSeite kopieren

API-Referenz für `bria/image-edit-replace-background`, bereitgestellt von Comfy Router von Bria. **Eingabe:** Bild, Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `bria/image-edit-replace-background` **Endpunkt:** `POST https://api.comfy.org/v2/models/bria/image-edit-replace-background`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "bria/image-edit-replace-background",
            {
                "image": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
                "prompt": "A sunny beach with palm trees and a clear blue sky",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("bria/image-edit-replace-background", {
      image: "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
      prompt: "A sunny beach with palm trees and a clear blue sky",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bria/image-edit-replace-background \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80\", \"prompt\": \"A sunny beach with palm trees and a clear blue sky\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bria/image-edit-replace-background/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bria/image-edit-replace-background",
                {
                    "image": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
                    "prompt": "A sunny beach with palm trees and a clear blue sky",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die native Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("bria/image-edit-replace-background", {
      image: "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
      prompt: "A sunny beach with palm trees and a clear blue sky",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bria/image-edit-replace-background/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80\", \"prompt\": \"A sunny beach with palm trees and a clear blue sky\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bria/image-edit-replace-background/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/bria/image-edit-replace-background/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

enhance_ref_images

boolean

Wenn true (Standard), verbessert eine zusätzliche Verarbeitung der Referenzbilder das Ergebnis.

force_background_detection

boolean

Wenn true, werden Hintergrunderkennung und -entfernung auch dann erzwungen, wenn das Eingabebild einen Alpha-Kanal besitzt.

image

string

erforderlich

Das zu bearbeitende Bild. Unterstützte Eingabetypen sind eine Base64-kodierte Zeichenkette oder eine URL, die auf eine öffentlich zugängliche Bilddatei verweist. Akzeptierte Formate: JPEG, JPG, PNG, WEBP.

mode

string

Der Modus für die Hintergrundgenerierung, einer von „base“, „high_control“ (Standard) oder „fast“. Gilt nur, wenn ein Prompt angegeben wird.

negative_prompt

string

Ein Text-Prompt, der Konzepte, Stile oder Objekte benennt, die aus dem generierten Hintergrund ausgeschlossen werden sollen.

original_quality

boolean

Wenn true, behält die Ausgabe die ursprüngliche Bildgröße. Wenn false (Standard), wird die Ausgabe auf 1 MP skaliert.

prompt

string

Eine Textbeschreibung des neuen Hintergrunds. Mindestens eines von prompt oder ref_images ist erforderlich; Bria bittet darum, nicht beide zu senden, und ein Body, der beide enthält, wird an Bria weitergeleitet, damit Bria ihn auflöst, statt hier abgelehnt zu werden. Ein Hex-Farbcode im Prompt (zum Beispiel „#FF5733“) erzeugt einen einfarbigen Hintergrund.

prompt_content_moderation

boolean

Wenn aktiviert, wird die Inhaltsmoderation auf den Prompt angewendet. Gibt 422 zurück, wenn der Prompt die Moderation nicht besteht.

ref_images

string | string[]

Ein Referenzbild oder eine Liste von Referenzbildern, die die Hintergrundgenerierung steuern, jeweils eine Base64-kodierte Zeichenkette oder eine URL, die auf eine öffentlich zugängliche Bilddatei verweist. Mindestens eines von prompt oder ref_images ist erforderlich; Bria bittet darum, nicht beide zu senden, und ein Body, der beide enthält, wird an Bria weitergeleitet, damit Bria ihn auflöst, statt hier abgelehnt zu werden.

refine_prompt

boolean

Wenn true (Standard), wird der Prompt automatisch für optimale Generierungsergebnisse angepasst.

seed

integer

Seed für eine deterministische Generierung. Wenn er weggelassen wird, wird ein zufälliger Seed verwendet.

sync

boolean

Muss false sein oder weggelassen werden. Der synchrone Modus von Bria (true) wird abgelehnt statt weitergeleitet, sowohl bei Comfy Router als auch auf der eigenen `/proxy/`-Route dieser Operation: Comfy Router legt den Rückgabemodus vor dem Dispatch fest und fragt das Ergebnis innerhalb des Aufrufs ab, und die `/proxy/`-Route gibt die request_id und die status_url zum Abfragen zurück.

visual_output_content_moderation

boolean

Wenn aktiviert, wird die Inhaltsmoderation auf das visuelle Ergebnis angewendet. Gibt 422 zurück, wenn die Ausgabe die Moderation nicht besteht.

Generiert aus dem Schema, das Router unter `GET /v2/models/bria/image-edit-replace-background/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

object

Fehlerobjekt (nur vorhanden, wenn status ERROR ist)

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

Ergebnisobjekt (nur vorhanden, wenn status COMPLETED ist)

result.image_url

string

URL des generierten bzw. bearbeiteten Bildes.

result.prompt

string

Ursprünglicher Prompt.

result.refined_prompt

string

Verfeinerte Version des Prompts oder null bei einer COMPLETED-Generierung, die Bria nicht verfeinert hat. Nullable, weil der Schlüssel VORHANDEN ist und null trägt, statt weggelassen zu werden; live beobachtet bei bria/image-edit-gen-fill.

result.seed

integer

Für die Generierung verwendeter Seed.

result.structured_instruction

string

Die strukturierte Anweisung, ein als Zeichenkette serialisiertes JSON-Dokument, das `/v2/structured_instruction/generate` zurückgibt. Diese Operation füllt keine der beiden URLs.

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
      "image": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
      "prompt": "A sunny beach with palm trees and a clear blue sky"
    }
    

### Ausgaben
    
    
    {
      "request_id": "0b3f9d7e-2c41-4a8b-9f10-6d5c8e2a4b71",
      "result": {
        "image_url": "https://example.invalid/bria/image-edit-replace-background/generated.png",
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/bria/image-edit-replace-background/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/bria/image-edit-replace-background/code)

[Image Edit Remove Background](https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-remove-background/code)[Image Edit Replace Object By Text](https://docs.comfy.org/de/development/comfy-router/models/bria/image-edit-replace-object-by-text/code)
