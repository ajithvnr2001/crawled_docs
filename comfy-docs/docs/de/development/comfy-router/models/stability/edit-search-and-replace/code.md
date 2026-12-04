---
url: https://docs.comfy.org/de/development/comfy-router/models/stability/edit-search-and-replace/code/
title: Edit Search And Replace mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:19.523826+00:00
---

# Edit Search And Replace mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/stability/edit-search-and-replace/code/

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

# Edit Search And Replace mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie stability/edit-search-and-replace über Comfy Router auf: Endpoint, Anfrageformat und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `stability/edit-search-and-replace`, bereitgestellt von Comfy Router von Stability. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `stability/edit-search-and-replace` **Endpunkt:** `POST https://api.comfy.org/v2/models/stability/edit-search-and-replace`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "stability/edit-search-and-replace",
            {
                "image": "https://storage.googleapis.com/example-bucket/source.png",
                "prompt": "a dog",
                "search_prompt": "the cat",
                "seed": 12345,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const { data } = await comfy.models.run("stability/edit-search-and-replace", {
      image: "https://storage.googleapis.com/example-bucket/source.png",
      prompt: "a dog",
      search_prompt: "the cat",
      seed: 12345,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/edit-search-and-replace \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"prompt\": \"a dog\", \"search_prompt\": \"the cat\", \"seed\": 12345}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/stability/edit-search-and-replace/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem oder einem anderen Prozess. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "stability/edit-search-and-replace",
                {
                    "image": "https://storage.googleapis.com/example-bucket/source.png",
                    "prompt": "a dog",
                    "search_prompt": "the cat",
                    "seed": 12345,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const handle = await comfy.models.submit("stability/edit-search-and-replace", {
      image: "https://storage.googleapis.com/example-bucket/source.png",
      prompt: "a dog",
      search_prompt: "the cat",
      seed: 12345,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/stability/edit-search-and-replace/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"prompt\": \"a dog\", \"search_prompt\": \"the cat\", \"seed\": 12345}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/edit-search-and-replace/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/stability/edit-search-and-replace/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

grow_mask

integer

Um wie viele Pixel der gefundene Bereich erweitert wird. Standard: 3.Bereich: `0` bis `20`

image

string (uri)

erforderlich

Eine von Comfy signierte Asset-URL des Quellbildes.Format: `uri`

negative_prompt

string

Was aus dem Ersatz herausgehalten werden soll.

output_format

string

Wird der Parameter weggelassen, ist der Wert `png`. `jpeg` und `webp` werden nur ausgeliefert, solange der Ausgabeformat-Schalter der stability-Bereitstellung aktiviert ist; andernfalls werden sie mit einem 400 abgelehnt, bevor eine Aufgabe ausgeführt wird. Das Format ändert den Preis nie.Mögliche Werte: `png`, `jpeg`, `webp`

prompt

string

erforderlich

Was an die Stelle des gefundenen Objekts gesetzt werden soll.

search_prompt

string

erforderlich

Was im Bild gesucht werden soll.

seed

integer

Bei 0 oder wenn der Parameter weggelassen wird, wird ein zufälliger Seed gewählt.Bereich: `0` bis `4294967294`

Generiert aus dem Schema, das Router unter `GET /v2/models/stability/edit-search-and-replace/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

finish_reason

string

erforderlich

Bei einer 200 immer SUCCESS.

image

string (uri)

erforderlich

Von Comfy signierte URL des (ersten) PNG-Bildes, gültig für bis zu 24 Stunden.Format: `uri`

images

string (uri)[]

Nur bei SDXL, wenn mehr als ein Bild zurückgegeben wurde. Jede von Comfy signierte Bild-URL in Ausgabereihenfolge, jeweils gültig für bis zu 24 Stunden.

seed

integer

erforderlich

Der Seed, mit dem das Bild generiert wurde.

## Beispiele

### Eingaben
    
    
    {
      "image": "https://storage.googleapis.com/example-bucket/source.png",
      "prompt": "a dog",
      "search_prompt": "the cat",
      "seed": 12345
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/stability/edit-search-and-replace/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/stability/edit-search-and-replace/code)

[Edit Search And Recolor](https://docs.comfy.org/de/development/comfy-router/models/stability/edit-search-and-recolor/code)[Generate Core](https://docs.comfy.org/de/development/comfy-router/models/stability/generate-core/code)
