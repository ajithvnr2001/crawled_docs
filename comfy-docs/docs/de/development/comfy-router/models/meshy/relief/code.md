---
url: https://docs.comfy.org/de/development/comfy-router/models/meshy/relief/code/
title: Relief mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:11.252677+00:00
---

# Relief mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meshy/relief/code/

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

# Relief mit Comfy Router verwenden

Seite kopierenSeite kopieren

meshy/relief über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `meshy/relief`, bereitgestellt von Comfy Router aus Meshy. **Eingabe:** Bild · **Ausgabe:** Bild + 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `meshy/relief` **Endpunkt:** `POST https://api.comfy.org/v2/models/meshy/relief`

  * Auf das Ergebnis warten

  * In die Warteschlange legen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "meshy/relief",
            {
                "image_url": "https://example.invalid/meshy/relief/logo.png",
                "variant": "low",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("meshy/relief", {
      image_url: "https://example.invalid/meshy/relief/logo.png",
      variant: "low",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/relief \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/relief/logo.png\", \"variant\": \"low\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meshy/relief/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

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
                "meshy/relief",
                {
                    "image_url": "https://example.invalid/meshy/relief/logo.png",
                    "variant": "low",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("meshy/relief", {
      image_url: "https://example.invalid/meshy/relief/logo.png",
      variant: "low",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meshy/relief/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/relief/logo.png\", \"variant\": \"low\"}"
    
    # 2. Pollen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/relief/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/meshy/relief/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

base_thickness_mm

number

Stärke der Grundplatte in Millimetern, 0,1 bis 10. Bei remove_base true lassen Sie den Wert weg oder senden 0.Bereich: `0` bis `10`

bend_angle

number

Standard:"60"

Biegewinkel in Grad. Unter 1 bleibt das Relief flach.Bereich: `0` bis `360`

bend_axis

string

`xz` (Standard, biegt die linken und rechten Kanten) oder `yz` (biegt die oberen und unteren Kanten). Gilt nur, wenn bend_mode convex oder concave ist.

bend_mode

string

`off` (Standard), `convex` oder `concave`.

carving_depth_mm

number

Frästiefe in Millimetern. Der Standardwert ist 6 für variant high und 3 für variant low.Bereich: `0` bis `60`

carving_mode

string

`emboss` (Standard) oder `engrave`.

color_mapping

boolean

Standard:"false"

Färbt das Modell anhand des Bildes ein. GLB, OBJ, FBX und USDZ übernehmen die Farbe, STL und 3MF bleiben weiß. Die Kosten ändern sich nicht.

image_url

string

erforderlich

Eine öffentliche URL oder ein Data-URI eines Bildes im Format jpg, jpeg, png oder webp. Höchstens 20 MB und mindestens 32 x 32 Pixel. Transparente Bereiche werden mit Schwarz gefüllt.

mesh_resolution

integer

Standard:"1024"

Anzahl der Punkte entlang der längeren Seite. Größere Werte ergeben deutlich größere Dateien (etwa 150 MB GLB und 300 MB STL bei 2048).Bereich: `512` bis `2048`

removal_threshold

number

Standard:"0.01"

Schwellenwert für die Hintergrundentfernung. Gilt nur, wenn remove_base true ist.Bereich: `0.01` bis `1`

remove_base

boolean

Standard:"false"

Schneidet den Hintergrund weg, sodass das Relief keine Grundplatte hat.

should_generate_model

boolean

Standard:"true"

Auf false setzen, um nur eine Tiefenkarte zu erhalten, ohne Modell und ohne Vorschau. Die Kosten ändern sich nicht.

size_mm

number

Standard:"60"

Länge der längeren Seite in Millimetern.Bereich: `20` bis `250`

target_formats

string[]

Die zu generierenden Modellformate. Eines oder mehrere aus glb, obj, fbx, stl, usdz und 3mf. Der Standard ist glb und stl.

variant

string

`low` (Standard) liefert eine geringe Tiefe und feinere Details, für Laser- oder CNC-Arbeiten. `high` liefert ein tieferes, skulpturales Relief für den 3D-Druck. Es legt außerdem den Standardwert für carving_depth_mm fest.

Generiert aus dem Schema, das der Router unter `GET /v2/models/meshy/relief/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

consumed_credits

integer

Von Meshy verwendete Credits für die Aufgabe. 0 bei einer fehlgeschlagenen Aufgabe.

created_at

integer

Zeitstempel der Erstellung der Aufgabe in Millisekunden.Format: `int64`

depth_map_url

string

Herunterladbare URL zur 2k-PNG-Tiefenkarte in 16-Bit-Graustufen. Die Werte sind relativ, nicht in Millimetern.

expires_at

integer

Zeitstempel des Ablaufs des Aufgabenergebnisses in Millisekunden. 0, wenn die Aufgabe nicht abgeschlossen ist.Format: `int64`

finished_at

integer

Zeitstempel des Abschlusses der Aufgabe in Millisekunden. 0, wenn die Aufgabe nicht abgeschlossen ist.Format: `int64`

id

string

erforderlich

Eindeutige Kennung der Aufgabe.

model_urls

object

Herunterladbare URLs zu den Dateien des Relief-Modells, eine pro angefordertem Format. Leer, wenn die Aufgabe nur eine Tiefenkarte erzeugt.

model_urls.3mf

string

Herunterladbare URL zur 3MF-Datei.

model_urls.fbx

string

Herunterladbare URL zur FBX-Datei.

model_urls.glb

string

Herunterladbare URL zur GLB-Datei, in Metern.

model_urls.mtl

string

Herunterladbare URL zur MTL-Materialdatei für die OBJ-Datei.

model_urls.obj

string

Herunterladbare URL zur OBJ-Datei.

model_urls.stl

string

Herunterladbare URL zur binären STL-Datei, in Millimetern.

model_urls.usdz

string

Herunterladbare URL zur USDZ-Datei.

preceding_tasks

integer

Anzahl der vorangehenden Aufgaben. Nur aussagekräftig, wenn der Status PENDING ist.

progress

integer

Fortschritt der Aufgabe. 0, wenn nicht gestartet, 100 bei Erfolg.Bereich: `0` bis `100`

started_at

integer

Zeitstempel des Starts der Aufgabe in Millisekunden. 0, wenn nicht gestartet.Format: `int64`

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

texture_urls

object[]

Textur-URLs. Nur vorhanden, wenn `color_mapping` true ist.

texture_urls[].base_color

string

Herunterladbare URL zum Bild der Base-Color-Map.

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

Herunterladbare URL zur Bildvorschau. Leer, wenn die Aufgabe nur eine Tiefenkarte erzeugt.

type

string

Typ der Aufgabe. Immer `relief`.

## Beispiele

### Eingaben
    
    
    {
      "image_url": "https://example.invalid/meshy/relief/logo.png",
      "variant": "low"
    }
    

### Ausgaben
    
    
    {
      "consumed_credits": 20,
      "created_at": 1767225600000,
      "depth_map_url": "https://example.invalid/meshy/relief/depth.png",
      "finished_at": 1767225663000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "model_urls": {
        "glb": "https://example.invalid/meshy/relief/model.glb",
        "stl": "https://example.invalid/meshy/relief/model.stl"
      },
      "progress": 100,
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "thumbnail_url": "https://example.invalid/meshy/relief/preview.png",
      "type": "relief"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meshy/relief/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meshy/relief/code)

[Meshy N1](https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-n1/code)[Remesh](https://docs.comfy.org/de/development/comfy-router/models/meshy/remesh/code)
