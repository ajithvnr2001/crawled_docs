---
url: https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-n1/code/
title: Meshy N1 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:11.169283+00:00
---

# Meshy N1 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-n1/code/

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



Meshy

# Meshy N1 mit Comfy Router verwenden

Seite kopierenSeite kopieren

meshy/meshy-n1 über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `meshy/meshy-n1`, bereitgestellt von Comfy Router aus Meshy. **Eingabe:** Bild, 3D · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `meshy/meshy-n1` **Endpunkt:** `POST https://api.comfy.org/v2/models/meshy/meshy-n1`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "meshy/meshy-n1",
            {
                "image_style_url": "https://example.invalid/meshy/n1/front.png",
                "model_url": "https://cdn.meshy.ai/model/example_model_2.glb",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("meshy/meshy-n1", {
      image_style_url: "https://example.invalid/meshy/n1/front.png",
      model_url: "https://cdn.meshy.ai/model/example_model_2.glb",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-n1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_style_url\": \"https://example.invalid/meshy/n1/front.png\", \"model_url\": \"https://cdn.meshy.ai/model/example_model_2.glb\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meshy/meshy-n1/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "meshy/meshy-n1",
                {
                    "image_style_url": "https://example.invalid/meshy/n1/front.png",
                    "model_url": "https://cdn.meshy.ai/model/example_model_2.glb",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die Retry-After-Zeit abwarten, die der Server nennt.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("meshy/meshy-n1", {
      image_style_url: "https://example.invalid/meshy/n1/front.png",
      model_url: "https://cdn.meshy.ai/model/example_model_2.glb",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die Retry-After-Zeit abwarten, die der Server nennt.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-n1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_style_url\": \"https://example.invalid/meshy/n1/front.png\", \"model_url\": \"https://cdn.meshy.ai/model/example_model_2.glb\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden abwarten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-n1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/meshy/meshy-n1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

ai_model

string

Das auszuführende Meshy-Modell. Auf der Comfy Router-Route wird dies über den Pfad (`/v2/models/meshy/{model}`) bereitgestellt und kann weggelassen oder als null gesendet werden; Router schreibt das Modell aus dem Pfad nach der Validierung hier hinein.

enable_original_uv

boolean

Die ursprüngliche UV des Modells verwenden, statt neue UVs zu generieren.

enable_pbr

boolean

Standard:"false"

meshy-n1 generiert keine PBR-Maps, daher wird nur false akzeptiert.Mögliche Werte: `false`

image_style_url

string

Ein Referenzbild, das als Vorderansicht verwendet wird. Unterstützt jpg, jpeg, png und webp oder eine base64-Daten-URI. Nicht zusammen mit multiview_image_urls senden.

input_task_id

string

Die ID einer abgeschlossenen Meshy-Aufgabe, deren Mesh texturiert werden soll. Erforderlich, wenn model_url nicht angegeben ist.

model_url

string

Eine öffentlich zugängliche URL oder Daten-URI zu einem 3D-Modell. Unterstützte Formate: glb, gltf, obj, fbx, stl. Erforderlich, wenn input_task_id nicht angegeben ist. Höchstens 7.999.999 Dreiecksflächen.

multiview_image_urls

string[]

Ein bis vier Referenzbilder desselben Objekts. Das erste Bild ist die Vorderansicht. Nicht zusammen mit image_style_url senden.

target_formats

string[]

Die zu generierenden Modellformate. Eines oder mehrere von glb, obj, fbx, stl, usdz und 3mf.

texture_resolution

string

Standard:"\"2k\""

Texturauflösung der Basisfarb-Map. meshy-n1 unterstützt nur 2k.Mögliche Werte: `2k`

Generiert aus dem Schema, das Router unter `GET /v2/models/meshy/meshy-n1/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created_at

integer

Zeitstempel der Erstellung der Aufgabe in Millisekunden.

expires_at

integer

Zeitstempel des Ablaufs des Aufgabenergebnisses in Millisekunden.

finished_at

integer

Zeitstempel der Beendigung der Aufgabe in Millisekunden. 0, wenn nicht abgeschlossen.

id

string

erforderlich

Eindeutige Kennung der Aufgabe.

image_style_url

string

Die Bildeingabe, die zum Erstellen der Texturierungsaufgabe verwendet wurde.

model_urls

object

Herunterladbare URLs zu den texturierten 3D-Modell-Dateien.

model_urls.fbx

string

Herunterladbare URL zur FBX-Datei.

model_urls.glb

string

Herunterladbare URL zur GLB-Datei.

model_urls.mtl

string

Herunterladbare URL zur MTL-Materialdatei für die OBJ-Datei.

model_urls.obj

string

Herunterladbare URL zur OBJ-Datei.

model_urls.stl

string

Herunterladbare URL zur STL-Datei.

model_urls.usdz

string

Herunterladbare URL zur USDZ-Datei.

multiview_image_urls

string[]

Die Referenzbilder, die zum Erstellen der Texturierungsaufgabe verwendet wurden.

preceding_tasks

integer

Die Anzahl der vorangehenden Aufgaben. Nur aussagekräftig, wenn status PENDING ist.

progress

integer

Fortschritt der Aufgabe. 0, wenn nicht begonnen, 100 bei Erfolg.Bereich: `0` bis `100`

started_at

integer

Zeitstempel des Beginns der Aufgabe in Millisekunden. 0, wenn nicht begonnen.

status

string

erforderlich

Mögliche Werte: `SUCCEEDED`

task_error

object

Fehlerobjekt, das die Fehlermeldung enthält, wenn die Aufgabe fehlgeschlagen ist.

task_error.message

string

Detaillierte Fehlermeldung.

text_style_prompt

string

Der Text-Prompt, der zum Erstellen der Texturierungsaufgabe verwendet wurde.

texture_urls

object[]

Ein Array von Textur-URL-Objekten, die aus der Aufgabe generiert werden.

texture_urls[].base_color

string

Herunterladbare URL zum Bild der Basisfarb-Map.

texture_urls[].metallic

string

Herunterladbare URL zum Bild der Metallic-Map.

texture_urls[].normal

string

Herunterladbare URL zum Bild der Normal-Map.

texture_urls[].roughness

string

Herunterladbare URL zum Bild der Roughness-Map.

thumbnail_url

string

Herunterladbare URL zum Vorschaubild der Modelldatei.

type

string

Typ der Retexture-Aufgabe.Mögliche Werte: `retexture`

## Beispiele

### Eingaben
    
    
    {
      "image_style_url": "https://example.invalid/meshy/n1/front.png",
      "model_url": "https://cdn.meshy.ai/model/example_model_2.glb"
    }
    

### Ausgaben
    
    
    {
      "created_at": 1767225600000,
      "finished_at": 1767225621000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "model_urls": {
        "fbx": "https://example.invalid/meshy/retexture/model.fbx",
        "glb": "https://example.invalid/meshy/retexture/model.glb"
      },
      "progress": 100,
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "texture_urls": [
        {
          "base_color": "https://example.invalid/meshy/retexture/texture_0.png"
        }
      ],
      "thumbnail_url": "https://example.invalid/meshy/retexture/preview.png",
      "type": "retexture"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meshy/meshy-n1/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meshy/meshy-n1/code)

[Meshy 7](https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-7/code)[Relief](https://docs.comfy.org/de/development/comfy-router/models/meshy/relief/code)
