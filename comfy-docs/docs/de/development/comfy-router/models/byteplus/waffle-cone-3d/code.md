---
url: https://docs.comfy.org/de/development/comfy-router/models/byteplus/waffle-cone-3d/code/
title: Waffle Cone 3D mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:48.600054+00:00
---

# Waffle Cone 3D mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/byteplus/waffle-cone-3d/code/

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



BytePlus

# Waffle Cone 3D mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie byteplus/waffle-cone-3d über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `byteplus/waffle-cone-3d`, bereitgestellt über Comfy Router von BytePlus. **Eingabe:** Bild · **Ausgabe:** 3D

Dieses Modell ist nur über die Warteschlange verfügbar. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests` ab und fragen Sie das Ergebnis ab, wie die Snippets unten zeigen. Die synchrone Route (`POST /v2/models/byteplus/waffle-cone-3d`) antwortet mit `403` / `not_enabled`. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `byteplus/waffle-cone-3d` **Endpunkt:** `POST https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests` Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt.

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
                "byteplus/waffle-cone-3d",
                {
                    "content": [
                        {
                            "image_url": {
                                "url": "https://example.invalid/seed3d-3.0/front.png",
                            },
                            "role": "front_view",
                            "type": "image_url",
                        },
                    ],
                    "file_format": "glb",
                    "geometry_quality": "high",
                    "texture": True,
                    "texture_resolution": "4k",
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
    const handle = await comfy.models.submit("byteplus/waffle-cone-3d", {
      content: [
        {
          image_url: {
            url: "https://example.invalid/seed3d-3.0/front.png",
          },
          role: "front_view",
          type: "image_url",
        },
      ],
      file_format: "glb",
      geometry_quality: "high",
      texture: true,
      texture_resolution: "4k",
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
    curl https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"image_url\":{\"url\":\"https://example.invalid/seed3d-3.0/front.png\"},\"role\":\"front_view\",\"type\":\"image_url\"}], \"file_format\": \"glb\", \"geometry_quality\": \"high\", \"texture\": true, \"texture_resolution\": \"4k\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

content

object[]

erforderlich

Referenzbilder eines Objekts. Platzieren Sie die Vorderansicht zuerst; ergänzen Sie Rück- und Seitenansichten, um die Bereiche zu verbessern, die die Vorderansicht nicht zeigen kann.

content[].image_url

object

content[].image_url.url

string

erforderlich

Eine http(s)-URL oder eine base64-Daten-URL des Bildes.

content[].role

string

Die Ansicht, die das Bild zeigt: `front_view`, `back_view`, `left_view`, `right_view`, `top_view` oder `bottom_view`.

content[].type

string

erforderlich

Inhaltstyp. Verwenden Sie image_url.

file_format

string

Ausgabeformat, eines von glb, obj, fbx, usd, usdz, 3mf oder stl. stl ist nur für untexturierte Modelle vorgesehen.

geometry_detail

string

Bei high, xhigh und ultra: ob glattere Oberflächen oder feine Oberflächendetails bevorzugt werden.

geometry_quality

string

Geometriedetailstufe: low, medium, high, xhigh oder ultra. Jede Stufe verwendet eine feste Anzahl von Tokens.

model

string

Modell-ID. Der Router füllt sie aus dem Pfad.

preserve_uv

boolean

Legt fest, ob das vorhandene UV-Layout beibehalten wird.

texture

boolean

Ob PBR-Texturen generiert werden sollen. Setzen Sie false für ein untextiertes Mesh.

texture_resolution

string

Textur-Auflösung, 4k (Standard) oder 8k.

Generiert aus dem Schema, das Router unter `GET /v2/models/byteplus/waffle-cone-3d/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

content

object

content.file_url

string

URL des ZIP-Archivs, das die Modelldatei und ihre Textur-Maps enthält.

created_at

integer

id

string

Task-ID.

model

string

Modell-ID.

status

string

Der Aufgabenstatus. Bei einer abgeschlossenen Aufgabe steht succeeded.

updated_at

integer

usage

object

usage.completion_tokens

integer

usage.total_tokens

integer

## Beispiele

### Eingaben
    
    
    {
      "content": [
        {
          "image_url": {
            "url": "https://example.invalid/seed3d-3.0/front.png"
          },
          "role": "front_view",
          "type": "image_url"
        }
      ],
      "file_format": "glb",
      "geometry_quality": "high",
      "texture": true,
      "texture_resolution": "4k"
    }
    

### Ausgaben
    
    
    {
      "content": {
        "file_url": "https://example.invalid/seed3d-3.0/result.zip"
      },
      "created_at": 1796745600,
      "id": "cgt-20261208000000-abcde",
      "model": "waffle-cone-3d",
      "status": "succeeded",
      "updated_at": 1796746000,
      "usage": {
        "completion_tokens": 58000,
        "total_tokens": 58000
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/byteplus/waffle-cone-3d/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/byteplus/waffle-cone-3d/code)

[Seedream 5.5 261028](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seedream-5-5-261028/code)[Omnihuman 2.0](https://docs.comfy.org/de/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code)
