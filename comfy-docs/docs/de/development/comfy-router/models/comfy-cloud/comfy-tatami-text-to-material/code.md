---
url: https://docs.comfy.org/de/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code/
title: Comfy Tatami Text To Material mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:51:53.634022+00:00
---

# Comfy Tatami Text To Material mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code/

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



Comfy Cloud

# Comfy Tatami Text To Material mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie comfy-cloud/comfy-tatami-text-to-material über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `comfy-cloud/comfy-tatami-text-to-material`, bereitgestellt über Comfy Router von Comfy Cloud. **Eingabe:** Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `comfy-cloud/comfy-tatami-text-to-material` **Endpunkt:** `POST https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "comfy-cloud/comfy-tatami-text-to-material",
            {
                "prompt": "Weathered red brick with pale mortar",
                "seed": 42,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("comfy-cloud/comfy-tatami-text-to-material", {
      prompt: "Weathered red brick with pale mortar",
      seed: 42,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Weathered red brick with pale mortar\", \"seed\": 42}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "comfy-cloud/comfy-tatami-text-to-material",
                {
                    "prompt": "Weathered red brick with pale mortar",
                    "seed": 42,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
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
    const handle = await comfy.models.submit("comfy-cloud/comfy-tatami-text-to-material", {
      prompt: "Weathered red brick with pale mortar",
      seed: 42,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Der Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Weathered red brick with pale mortar\", \"seed\": 42}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

prompt

string

erforderlich

Beschreiben Sie das Material und seine Oberflächendetails. Geben Sie mindestens ein Zeichen an, das kein Leerzeichen ist.

seed

integer

Standard:"42"

Vorzeichenloser 64-Bit-Seed zum Generieren der Quelltextur. Verwenden Sie bei Anfragen in der Warteschlange 0 bis 9007199254740991, damit der Seed exakt erhalten bleibt.Bereich: `0` bis `…`

Generiert aus dem Schema, das Router unter `GET /v2/models/comfy-cloud/comfy-tatami-text-to-material/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

output_urls

object

erforderlich

output_urls.ao

string (uri)

erforderlich

Umgebungsverdeckung (Ambient Occlusion).Format: `uri`

output_urls.basecolor

string (uri)

erforderlich

Grundfarbe ohne Beleuchtung.Format: `uri`

output_urls.height

string (uri)

erforderlich

Oberflächenhöhe als 16-Bit-PNG.Format: `uri`

output_urls.normal

string (uri)

erforderlich

Oberflächennormalen.Format: `uri`

output_urls.roughness

string (uri)

erforderlich

Oberflächenrauheit.Format: `uri`

output_urls.texture

string (uri)

erforderlich

Aus dem Prompt generierte Quelltextur.Format: `uri`

progress

number

Vom Workflow gemeldeter Fortschritt, sofern verfügbar.

status

string

erforderlich

Mögliche Werte: `completed`

task_id

string

erforderlich

Kennung der abgeschlossenen Aufgabe.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "Weathered red brick with pale mortar",
      "seed": 42
    }
    

### Ausgaben
    
    
    {
      "output_urls": {
        "ao": "https://example.invalid/material/ao.png",
        "basecolor": "https://example.invalid/material/basecolor.png",
        "height": "https://example.invalid/material/height.png",
        "normal": "https://example.invalid/material/normal.png",
        "roughness": "https://example.invalid/material/roughness.png",
        "texture": "https://example.invalid/material/texture.png"
      },
      "progress": 100,
      "status": "completed",
      "task_id": "tok_synthetic_1"
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 22. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code)

[Comfy Tatami Image To Material](https://docs.comfy.org/de/development/comfy-router/models/comfy-cloud/comfy-tatami-image-to-material/code)[Eleven Multilingual V2](https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code)
