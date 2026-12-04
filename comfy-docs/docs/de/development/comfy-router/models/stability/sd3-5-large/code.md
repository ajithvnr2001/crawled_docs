---
url: https://docs.comfy.org/de/development/comfy-router/models/stability/sd3-5-large/code/
title: Sd3.5 Large mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:21.193287+00:00
---

# Sd3.5 Large mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/stability/sd3-5-large/code/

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

# Sd3.5 Large mit Comfy Router verwenden

Seite kopierenSeite kopieren

stability/sd3.5-large über Comfy Router aufrufen: Endpoint, Aufbau der Anfrage und die zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `stability/sd3.5-large`, bereitgestellt von Comfy Router von Stability. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Beispiele verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Beispiel ist derselbe Aufruf über reines HTTP. **Modell-ID:** `stability/sd3.5-large` **Endpunkt:** `POST https://api.comfy.org/v2/models/stability/sd3.5-large`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "stability/sd3.5-large",
            {
                "aspect_ratio": "16:9",
                "prompt": "a lighthouse on a cliff at sunset, oil painting",
                "seed": 12345,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("stability/sd3.5-large", {
      aspect_ratio: "16:9",
      prompt: "a lighthouse on a cliff at sunset, oil painting",
      seed: 12345,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/sd3.5-large \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"prompt\": \"a lighthouse on a cliff at sunset, oil painting\", \"seed\": 12345}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/stability/sd3.5-large/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgerufen. Die [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abruf.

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
                "stability/sd3.5-large",
                {
                    "aspect_ratio": "16:9",
                    "prompt": "a lighthouse on a cliff at sunset, oil painting",
                    "seed": 12345,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Wiederholt abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("stability/sd3.5-large", {
      aspect_ratio: "16:9",
      prompt: "a lighthouse on a cliff at sunset, oil painting",
      seed: 12345,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Wiederholt abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/stability/sd3.5-large/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"prompt\": \"a lighthouse on a cliff at sunset, oil painting\", \"seed\": 12345}"
    
    # 2. Wiederholt abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden abwarten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/sd3.5-large/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/stability/sd3.5-large/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Nur Text zu Bild. Seitenverhältnis der Ausgabe bei etwa einem Megapixel. Standard ist 1:1.Mögliche Werte: `1:1`, `16:9`, `9:16`, `21:9`, `9:21`, `3:2`, `2:3`, `5:4`, `4:5`

cfg_scale

number

Wie streng sich das Bild an den Prompt hält.Bereich: `1` bis `10`

image

string (uri)

Nur Bild zu Bild. Eine von Comfy signierte Asset-URL des Quellbildes.Format: `uri`

mode

string

Standard ist Text zu Bild. Bild zu Bild erfordert `image` und `strength`.Mögliche Werte: `text-to-image`, `image-to-image`

negative_prompt

string

Was aus dem Bild herausgehalten werden soll.

output_format

string

Ohne Angabe ist es `png`. `jpeg` und `webp` werden nur ausgeliefert, solange der Ausgabeformat-Schalter für stability in der Bereitstellung eingeschaltet ist; andernfalls werden sie mit einem 400 abgelehnt, bevor eine Aufgabe startet. Das Format ändert nie den Preis.Mögliche Werte: `png`, `jpeg`, `webp`

prompt

string

erforderlich

Was generiert werden soll.

seed

integer

`0` oder keine Angabe wählt einen zufälligen Seed.Bereich: `0` bis `4294967294`

strength

number

Nur Bild zu Bild. Wie weit Sie sich vom Quellbild entfernen; `1` ignoriert es.Bereich: `0` bis `1`

style_preset

string

Stability-Stil-Preset, zum Beispiel `photographic`.

Generiert aus dem Schema, das Router unter `GET /v2/models/stability/sd3.5-large/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

finish_reason

string

erforderlich

Bei einer 200-Antwort immer SUCCESS.

image

string (uri)

erforderlich

Von Comfy signierte URL des (ersten) PNG-Bildes, gültig für bis zu 24 Stunden.Format: `uri`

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
      "aspect_ratio": "16:9",
      "prompt": "a lighthouse on a cliff at sunset, oil painting",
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/stability/sd3-5-large/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/stability/sd3-5-large/code)

[Sd3.5 Large Turbo](https://docs.comfy.org/de/development/comfy-router/models/stability/sd3-5-large-turbo/code)[Sd3.5 Medium](https://docs.comfy.org/de/development/comfy-router/models/stability/sd3-5-medium/code)
