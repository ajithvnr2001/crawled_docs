---
url: https://docs.comfy.org/de/development/comfy-router/models/moss/moss-image-base-1-0/code/
title: Moss Image Base 1.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-19T13:00:19.605035+00:00
---

# Moss Image Base 1.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/moss/moss-image-base-1-0/code/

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



Moss

# Moss Image Base 1.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie moss/moss-image-base-1.0 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `moss/moss-image-base-1.0`, bereitgestellt über Comfy Router von Moss. **Eingabe:** Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `moss/moss-image-base-1.0` **Endpunkt:** `POST https://api.comfy.org/v2/models/moss/moss-image-base-1.0`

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
            "moss/moss-image-base-1.0",
            {
                "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
                "size": "1024x1024",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("moss/moss-image-base-1.0", {
      prompt: "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      size: "1024x1024",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"An orange cat sitting by the window, a garden after the rain outside, soft natural light\", \"size\": \"1024x1024\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "moss/moss-image-base-1.0",
                {
                    "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
                    "size": "1024x1024",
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
    const handle = await comfy.models.submit("moss/moss-image-base-1.0", {
      prompt: "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      size: "1024x1024",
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
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"An orange cat sitting by the window, a garden after the rain outside, soft natural light\", \"size\": \"1024x1024\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

guidance_scale

number

Guidance-Skala, von 0 bis 10.

model

string

Modell-ID, moss-image-base-1.0 oder moss-image-sft-1.0, oder eine Snapshot-ID (moss-image-base-1.0-2026-10-09, moss-image-sft-1.0-2026-10-09). Auf der Comfy-Router-Route wird sie aus dem Pfad übernommen und kann weggelassen werden; Comfy Router stellt nur die beiden stabilen IDs bereit.

n

integer

Anzahl der zu generierenden Bilder. Nur 1 wird unterstützt.

negative_prompt

string

Inhalt, der nicht im Bild erscheinen soll, höchstens 4,000 Zeichen.

num_inference_steps

integer

Anzahl der Inferenzschritte, von 1 bis 100.

output_watermark

object

Einstellungen für das sichtbare Wasserzeichen. Das Wasserzeichen ist aktiv, wenn dies weggelassen wird.

output_watermark.enabled

boolean

Auf false setzen, um das sichtbare Wasserzeichen zu deaktivieren.

prompt

string

erforderlich

Textbeschreibung des Bildes, höchstens 4,000 Zeichen. Für layout-to-image das Layout-JSON (summary, items mit bbox, bbox_format yxyx und bbox_coord_space abs_centralized), als Zeichenkette serialisiert.

prompt_enhance

boolean

Verbessert den Prompt vor der Bilderzeugung. Der Standard ist false. Bei true berechnet die Anfrage auch den Preis für die Prompt-Verbesserung.

response_format

string

Format des zurückgegebenen Bildes. Nur url wird unterstützt.

seed

integer

Zufalls-Seed, von 0 bis 2^53-1. Wird bei Weglassen zufällig erzeugt.Format: `int64`

size

string

Bildgröße als widthxheight. Der Standard ist 1024x1024. Jede Seite liegt zwischen 256 und 2048, ist ein Vielfaches von 16, und die Pixelzahl beträgt höchstens 2097152. Ein Bild mit bis zu 1048576 Pixeln wird zum 1K-Preis berechnet; ein größeres Bild zum 2K-Preis.

Generiert aus dem Schema, das Router unter `GET /v2/models/moss/moss-image-base-1.0/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created

integer

erforderlich

Unix-Zeitstempel (Sekunden) für den Zeitpunkt, zu dem das Bild erstellt wurde.

data

object[]

erforderlich

Array der generierten Bilder, ein Eintrag pro Bild

data[].url

string

Temporäre URL des generierten Bildes.

usage

object

erforderlich

Die Bildgenerierungsnutzung, die den Preis festlegt.

usage.generated_images

integer

erforderlich

Anzahl der generierten Bilder.

usage.output_height

integer

erforderlich

Bildhöhe in Pixeln.

usage.output_width

integer

erforderlich

Bildbreite in Pixeln.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      "size": "1024x1024"
    }
    

### Ausgaben
    
    
    {
      "created": 1792380763,
      "data": [
        {
          "url": "https://example.com/generated-image.png"
        }
      ],
      "usage": {
        "generated_images": 1,
        "output_height": 1024,
        "output_width": 1024
      }
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/moss/moss-image-base-1-0/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/moss/moss-image-base-1-0/code)

[MiniMax H3](https://docs.comfy.org/de/development/comfy-router/models/minimax/minimax-h3/code)[Moss Image Sft 1.0](https://docs.comfy.org/de/development/comfy-router/models/moss/moss-image-sft-1-0/code)
