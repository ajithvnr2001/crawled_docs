---
url: https://docs.comfy.org/de/development/comfy-router/models/stability/stable-fast-3d/code/
title: Stable Fast 3D mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:20.206970+00:00
---

# Stable Fast 3D mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/stability/stable-fast-3d/code/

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

# Stable Fast 3D mit Comfy Router verwenden

Seite kopierenSeite kopieren

stability/stable-fast-3d über Comfy Router aufrufen: Endpoint, Anfrageform und die vom Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `stability/stable-fast-3d`, bereitgestellt von Comfy Router von Stability. **Eingabe:** Bild · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `stability/stable-fast-3d` **Endpunkt:** `POST https://api.comfy.org/v2/models/stability/stable-fast-3d`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "stability/stable-fast-3d",
            {
                "foreground_ratio": 0.85,
                "image": "https://storage.googleapis.com/example-bucket/source.png",
                "remesh": "none",
                "texture_resolution": 1024,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("stability/stable-fast-3d", {
      foreground_ratio: 0.85,
      image: "https://storage.googleapis.com/example-bucket/source.png",
      remesh: "none",
      texture_resolution: 1024,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/stable-fast-3d \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"foreground_ratio\": 0.85, \"image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"remesh\": \"none\", \"texture_resolution\": 1024}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/stability/stable-fast-3d/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. Die [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "stability/stable-fast-3d",
                {
                    "foreground_ratio": 0.85,
                    "image": "https://storage.googleapis.com/example-bucket/source.png",
                    "remesh": "none",
                    "texture_resolution": 1024,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("stability/stable-fast-3d", {
      foreground_ratio: 0.85,
      image: "https://storage.googleapis.com/example-bucket/source.png",
      remesh: "none",
      texture_resolution: 1024,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/stability/stable-fast-3d/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"foreground_ratio\": 0.85, \"image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"remesh\": \"none\", \"texture_resolution\": 1024}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/stable-fast-3d/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/stability/stable-fast-3d/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

foreground_ratio

number

Wie viel des Bildrahmens das Motiv ausfüllt. Standardwert 0.85.Bereich: `0.1` bis `1`

image

string (uri)

erforderlich

Eine von Comfy signierte Asset-URL des Quellbilds.Format: `uri`

remesh

string

Remesh-Modus. Standardwert `none`.Mögliche Werte: `none`, `triangle`, `quad`

texture_resolution

integer

Texturgröße. Standardwert 1024.Mögliche Werte: `512`, `1024`, `2048`

vertex_count

integer

Zielanzahl der Vertices. -1 behält die Anzahl des Graphen selbst bei. Standardwert -1.Bereich: `-1` bis `20000`

Generiert aus dem Schema, das der Router unter `GET /v2/models/stability/stable-fast-3d/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

finish_reason

string

erforderlich

Bei einer 200 immer SUCCESS.

model

string (uri)

erforderlich

Von Comfy signierte URL der GLB-Datei, gültig für bis zu 24 Stunden.Format: `uri`

## Beispiele

### Eingaben
    
    
    {
      "foreground_ratio": 0.85,
      "image": "https://storage.googleapis.com/example-bucket/source.png",
      "remesh": "none",
      "texture_resolution": 1024
    }
    

### Ausgaben
    
    
    {
      "finish_reason": "SUCCESS",
      "model": "https://example.invalid/stability/model.glb"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/stability/stable-fast-3d/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/stability/stable-fast-3d/code)

[Sdxl 1.0 Text To Image](https://docs.comfy.org/de/development/comfy-router/models/stability/sdxl-1-0-text-to-image/code)[Stable Point Aware 3D](https://docs.comfy.org/de/development/comfy-router/models/stability/stable-point-aware-3d/code)
