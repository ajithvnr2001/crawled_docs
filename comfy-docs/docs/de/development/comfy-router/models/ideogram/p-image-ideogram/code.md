---
url: https://docs.comfy.org/de/development/comfy-router/models/ideogram/p-image-ideogram/code/
title: P Image Ideogram mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:07.677549+00:00
---

# P Image Ideogram mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/ideogram/p-image-ideogram/code/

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



Ideogram

# P Image Ideogram mit Comfy Router verwenden

Seite kopierenSeite kopieren

ideogram/p-image-ideogram über Comfy Router aufrufen: Endpoint, Aufbau der Anfrage und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `ideogram/p-image-ideogram`, bereitgestellt von Comfy Router von Ideogram. **Eingabe:** Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `ideogram/p-image-ideogram` **Endpunkt:** `POST https://api.comfy.org/v2/models/ideogram/p-image-ideogram`

  * Auf das Ergebnis warten

  * In Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "ideogram/p-image-ideogram",
            {
                "prompt": "A beautiful mountain landscape",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("ideogram/p-image-ideogram", {
      prompt: "A beautiful mountain landscape",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/ideogram/p-image-ideogram \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A beautiful mountain landscape\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/ideogram/p-image-ideogram/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "ideogram/p-image-ideogram",
                {
                    "prompt": "A beautiful mountain landscape",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
            # Fragt ab, bis die Anfrage abgeschlossen ist, und wartet dabei jeweils die vom Server genannte Retry-After ab.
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
    const handle = await comfy.models.submit("ideogram/p-image-ideogram", {
      prompt: "A beautiful mountain landscape",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
    // Fragt ab, bis die Anfrage abgeschlossen ist, und wartet dabei jeweils die vom Server genannte Retry-After ab.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/ideogram/p-image-ideogram/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A beautiful mountain landscape\"}"
    
    # 2. Abfragen, bis status COMPLETED ist, und dabei jeweils die genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ideogram/p-image-ideogram/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/ideogram/p-image-ideogram/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Seitenverhältnis im Format WxH. Unterstützte Werte: 1x3, 3x1, 1x2, 2x1, 9x16, 16x9, 10x16, 16x10, 2x3, 3x2, 3x4, 4x3, 4x5, 5x4, 1x1. Standardwert ist 1x1.

enable_copyright_detection

boolean

Aktiviert die Urheberrechtserkennung nach der Generierung (Hive-Prüfung auf Ähnlichkeiten und Logos).

prompt

string

erforderlich

Der Prompt für die Bildgenerierung, entweder in natürlicher Sprache oder als strukturierter JSON-Prompt für Ideogram 4.0.

prompt_upsampling

string

Modus für Prompt-Upsampling. Unterstützte Werte sind AUTO, ON und OFF. Standardwert ist AUTO.

quality

string

Qualitätsstufe der Generierung. Unterstützte Werte sind VERY_LOW, LOW, MEDIUM und HIGH. Standardwert ist MEDIUM.

resolution

string

Auflösung der Ausgabe. Unterstützte Werte sind 1K und 2K. Standardwert ist 1K.

seed

integer

Seed-Wert für eine reproduzierbare Generierung

Generiert aus dem Schema, das der Router unter `GET /v2/models/ideogram/p-image-ideogram/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created

string (date-time)

Zeitstempel, zu dem die Generierung erstellt wurde.Format: `date-time`

data

object[]

Array mit Informationen zu den generierten Bildern.

data[].is_image_safe

boolean

Gibt an, ob das Bild als sicher eingestuft wird.

data[].prompt

string

Der Prompt, mit dem dieses Bild generiert wurde.

data[].resolution

string

Die Auflösung des generierten Bildes (z. B. ‘1024x1024’).

data[].seed

integer

Der für diese Generierung verwendete Seed-Wert.

data[].style_type

string

Der für die Generierung verwendete Stiltyp (z. B. ‘REALISTIC’, ‘ANIME’).

data[].url

string

URL zum generierten Bild.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "A beautiful mountain landscape"
    }
    

### Ausgaben
    
    
    {
      "created": "2026-01-01T00:00:00Z",
      "data": [
        {
          "is_image_safe": true,
          "prompt": "A poster for a jazz festival, bold typography, warm colours",
          "resolution": "1024x1024",
          "seed": 918273645,
          "style_type": "REALISTIC",
          "url": "https://example.invalid/ideogram/p-image-ideogram/generated.png"
        }
      ]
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/ideogram/p-image-ideogram/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/ideogram/p-image-ideogram/code)

[Ideogram 4.0](https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-v4/code)[Kelly Kling 4.0](https://docs.comfy.org/de/development/comfy-router/models/kelly/kelly-kling-4-0/code)
