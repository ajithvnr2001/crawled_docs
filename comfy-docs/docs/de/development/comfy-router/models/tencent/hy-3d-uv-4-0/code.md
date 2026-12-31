---
url: https://docs.comfy.org/de/development/comfy-router/models/tencent/hy-3d-uv-4-0/code/
title: Hy 3D Uv 4.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-31T15:08:47.059740+00:00
---

# Hy 3D Uv 4.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/tencent/hy-3d-uv-4-0/code/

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

# Hy 3D Uv 4.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie tencent/hy-3d-uv-4.0 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `tencent/hy-3d-uv-4.0`, bereitgestellt über Comfy Router von Tencent. **Eingabe:** 3D · **Ausgabe:** 3D

Dieses Modell ist nur über die Warteschlange verfügbar. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/tencent/hy-3d-uv-4.0/requests` ab und fragen Sie das Ergebnis ab, wie die Snippets unten zeigen. Die synchrone Route (`POST /v2/models/tencent/hy-3d-uv-4.0`) antwortet mit `403` / `not_enabled`. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `tencent/hy-3d-uv-4.0` **Endpunkt:** `POST https://api.comfy.org/v2/models/tencent/hy-3d-uv-4.0/requests` Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt.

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
                "tencent/hy-3d-uv-4.0",
                {
                    "file": {
                        "type": "GLB",
                        "url": "https://example.invalid/tencent/hy-3d-uv-4.0/input.glb",
                    },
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
    const handle = await comfy.models.submit("tencent/hy-3d-uv-4.0", {
      file: {
        type: "GLB",
        url: "https://example.invalid/tencent/hy-3d-uv-4.0/input.glb",
      },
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
    curl https://api.comfy.org/v2/models/tencent/hy-3d-uv-4.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"file\": {\"type\":\"GLB\",\"url\":\"https://example.invalid/tencent/hy-3d-uv-4.0/input.glb\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hy-3d-uv-4.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-uv-4.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

enable_auto_smoothing

boolean

Standard:"false"

Aktiviert Glättungsgruppen.

file

object

erforderlich

Das 3D-Eingabemodell.

file.type

string

erforderlich

Format des Eingabemodells. Groß- und Kleinschreibung wird beachtet.Mögliche Werte: `FBX`, `OBJ`, `GLB`

file.url

string

erforderlich

URL des Eingabemodells. Die Datei darf höchstens 60 MB groß sein und höchstens 30.000 dreieckige Flächen sowie weniger als 100 separate Teile enthalten.

model

string

Das Modell, das ausgeführt werden soll. Auf der Comfy Router-Route wird es über den Pfad (`/v2/models/tencent/{model}`) bereitgestellt und kann weggelassen oder als null gesendet werden; Router schreibt das Modell aus dem Pfad nach der Validierung hier hinein.

Generiert aus dem Schema, das Router unter `GET /v2/models/tencent/hy-3d-uv-4.0/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created_at

integer

Unix-Zeitstempel in SekundenFormat: `int64`

data

object

Ergebnisdateien einer abgeschlossenen hy-3d-uv-4.0-Aufgabe

data.fbx_url

string

URL der FBX-Datei des Modells nach dem UV-Unwrapping, 24 Stunden lang gültig

data.image_url

string

URL eines gerenderten Bildes des Ausgabemodells

data.obj_url

string

URL der OBJ-Datei des Modells nach dem UV-Unwrapping, 24 Stunden lang gültig

data.quads_info

string

Vertex-, UV- und Flächendaten des Ausgabemodells als JSON-String

data.uv_image_url

string

URL eines Bildes des UV-Layouts

error

object

Fehlerdetails. Nur bei einer fehlgeschlagenen Anfrage vorhanden.

error.code

string

Fehlercode

error.message

string

Fehlermeldung

error.request_id

string

Eindeutige Anfragekennung

error.type

string

Fehlertyp

object

string

Objekttyp. Der Wert ist 3d_job

request_id

string

Eindeutige Anfragekennung

status

string

Aufgabenstatus. Einer von queued, in_progress, completed, failed

## Beispiele

### Eingaben
    
    
    {
      "file": {
        "type": "GLB",
        "url": "https://example.invalid/tencent/hy-3d-uv-4.0/input.glb"
      }
    }
    

### Ausgaben
    
    
    {
      "created_at": 1784884900,
      "data": {
        "fbx_url": "https://example.invalid/tencent/hy-3d-uv-4.0/model.fbx",
        "image_url": "https://example.invalid/tencent/hy-3d-uv-4.0/render.png",
        "obj_url": "https://example.invalid/tencent/hy-3d-uv-4.0/model.obj",
        "uv_image_url": "https://example.invalid/tencent/hy-3d-uv-4.0/uv.png"
      },
      "object": "3d_job",
      "request_id": "0d5a2f0c-7b1e-4c0a-9a53-3f1c1f0a7d11",
      "status": "completed"
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 31. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/tencent/hy-3d-uv-4-0/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/tencent/hy-3d-uv-4-0/code)

[Hy 3D Polygen Mesh 3.0](https://docs.comfy.org/de/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code)[P1 20260311 Image To Model](https://docs.comfy.org/de/development/comfy-router/models/tripo/p1-20260311-image-to-model/code)
