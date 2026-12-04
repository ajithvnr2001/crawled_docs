---
url: https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-image-3-5/code/
title: Hunyuan Image 3.5 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:21.118671+00:00
---

# Hunyuan Image 3.5 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-image-3-5/code/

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



Tencent

# Hunyuan Image 3.5 mit Comfy Router verwenden

Seite kopierenSeite kopieren

tencent/hunyuan-image-3.5 über Comfy Router aufrufen: Endpoint, Anfrageform und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `tencent/hunyuan-image-3.5`, bereitgestellt von Comfy Router von Tencent. **Eingabe:** Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `tencent/hunyuan-image-3.5` **Endpunkt:** `POST https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5`

  * Auf das Ergebnis warten

  * In Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "tencent/hunyuan-image-3.5",
            {
                "aspect_ratio": "16:9",
                "output_format": "png",
                "prompt": "a serene mountain lake at sunrise, ultra detailed, cinematic lighting",
                "resolution": "1080p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("tencent/hunyuan-image-3.5", {
      aspect_ratio: "16:9",
      output_format: "png",
      prompt: "a serene mountain lake at sunrise, ultra detailed, cinematic lighting",
      resolution: "1080p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"output_format\": \"png\", \"prompt\": \"a serene mountain lake at sunrise, ultra detailed, cinematic lighting\", \"resolution\": \"1080p\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "tencent/hunyuan-image-3.5",
                {
                    "aspect_ratio": "16:9",
                    "output_format": "png",
                    "prompt": "a serene mountain lake at sunrise, ultra detailed, cinematic lighting",
                    "resolution": "1080p",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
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
    const handle = await comfy.models.submit("tencent/hunyuan-image-3.5", {
      aspect_ratio: "16:9",
      output_format: "png",
      prompt: "a serene mountain lake at sunrise, ultra detailed, cinematic lighting",
      resolution: "1080p",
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
    curl https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"output_format\": \"png\", \"prompt\": \"a serene mountain lake at sunrise, ultra detailed, cinematic lighting\", \"resolution\": \"1080p\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei in jeder Antwort die genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange er noch läuft.
    curl https://api.comfy.org/v2/models/tencent/hunyuan-image-3.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Seitenverhältnis als W:H-Verhältnis, zum Beispiel 16:9.

images

string (uri)[]

Referenzbilder, angegeben als öffentliche HTTPS-URL. Auf dieser Route ABGELEHNT: Hunyuan Image 3.5 wurde text-only gestartet, daher wird ein nicht leeres `images` mit einem 400 abgelehnt. MPS ruft ein Referenzbild nur über eine für Crawler erreichbare URL ab und kann keine bereinigten Bytes entgegennehmen; deshalb kann bei Bildern des Aufrufers die EXIF-Standortangabe nicht vorab entfernt werden. Bildeingabe wird noch nicht unterstützt. Senden Sie nur einen Prompt.

n

integer

Standard:"1"

Anzahl der zu generierenden Bilder. Es wird nur 1 ausgeliefert (die abgerechnete Menge).Mögliche Werte: `1`

negative_prompt

string

Text, der beschreibt, was das Bild vermeiden soll.

output_format

string

Bildkodierung der generierten Ausgabe. Entweder png oder jpeg.Mögliche Werte: `png`, `jpeg`

prompt

string

erforderlich

Der Text-Prompt, der das zu generierende Bild beschreibt. Erforderlich: Diese Route ist text-only, daher ist ein Prompt die einzige akzeptierte Eingabe. Er wird vor dem Signieren getrimmt.

resolution

string

Standard:"\"1080p\""

Ausgabestufe der Auflösung, die zugleich die abgerechnete Stufe ist. Eine von 720p, 1080p, 2k oder 4k.Mögliche Werte: `720p`, `1080p`, `2k`, `4k`

Generiert aus dem Schema, das der Router unter `GET /v2/models/tencent/hunyuan-image-3.5/openapi.json` ausliefert, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

Response

object

erforderlich

Response.ImageUrls

string (uri)[]

erforderlich

Die Download-URLs der generierten Bilder. Im Dokument, das der Router zurückgibt, vorhanden und nicht leer; mindestens ein Eintrag ist eine abrufbare URL. Es sind Tencent-eigene Links, die laut Dokumentation etwa 12 Stunden lang gültig sind.

Response.Message

string

Statusmeldung von Tencent, laut Dokumentation ein leerer String, wenn kein Fehler vorliegt.

Response.RequestId

string

Tencents eigener Request-Bezeichner für die Fehlersuche bei Tencent. Er ist weder die Task-ID noch ein Asset.

Response.Status

string

erforderlich

Terminaler Erfolgsstatus. Dieses Dokument wird nur für `DONE` zurückgegeben; andere MPS-Status erreichen einen Aufrufer des Routers als Fehler.Mögliche Werte: `DONE`

## Beispiele

### Eingaben
    
    
    {
      "aspect_ratio": "16:9",
      "output_format": "png",
      "prompt": "a serene mountain lake at sunrise, ultra detailed, cinematic lighting",
      "resolution": "1080p"
    }
    

### Ausgaben
    
    
    {
      "Response": {
        "ImageUrls": [
          "https://example.invalid/tencent/hunyuan-image-3.5/generated.png"
        ],
        "Message": "",
        "RequestId": "9a1c0d4e-77b2-4e0c-8f2e-2f9a1c0d4e77",
        "Status": "DONE"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/tencent/hunyuan-image-3-5/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/tencent/hunyuan-image-3-5/code)

[Hunyuan 3D Uv](https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-3d-uv/code)[Hy 3D 3.6](https://docs.comfy.org/de/development/comfy-router/models/tencent/hy-3d-3-6/code)
