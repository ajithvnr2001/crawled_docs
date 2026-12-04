---
url: https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code/
title: Hunyuan 3D Smart Topology mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:20.528238+00:00
---

# Hunyuan 3D Smart Topology mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code/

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

# Hunyuan 3D Smart Topology mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie tencent/hunyuan-3d-smart-topology über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `tencent/hunyuan-3d-smart-topology`, bereitgestellt von Comfy Router von Tencent. **Eingabe:** 3D · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `tencent/hunyuan-3d-smart-topology` **Endpunkt:** `POST https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "tencent/hunyuan-3d-smart-topology",
            {
                "File3D": {
                    "Type": "GLB",
                    "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("tencent/hunyuan-3d-smart-topology", {
      File3D: {
        Type: "GLB",
        Url: "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"File3D\": {\"Type\":\"GLB\",\"Url\":\"https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) führt durch Status, Abbruch und Abholung.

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
                "tencent/hunyuan-3d-smart-topology",
                {
                    "File3D": {
                        "Type": "GLB",
                        "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb",
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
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
    const handle = await comfy.models.submit("tencent/hunyuan-3d-smart-topology", {
      File3D: {
        Type: "GLB",
        Url: "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb",
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 zusammen mit request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"File3D\": {\"Type\":\"GLB\",\"Url\":\"https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden abwarten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-smart-topology/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

FaceLevel

string

Stufe der Polygonreduktion.Mögliche Werte: `high`, `medium`, `low`

File3D

object

erforderlich

3D-Dateieingabe für Smart Topology

File3D.Type

string

erforderlich

Formattyp der 3D-DateiMögliche Werte: `OBJ`, `GLB`

File3D.Url

string (uri)

erforderlich

URL der 3D-Datei, die retopologisiert werden sollFormat: `uri`

PolygonType

string

Polygontyp für das Ausgabe-Mesh. Standardwert ist triangle.Mögliche Werte: `triangle`, `quadrilateral`

Generiert aus dem Schema, das Router unter `GET /v2/models/tencent/hunyuan-3d-smart-topology/openapi.json` ausliefert, also demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

Response

object

erforderlich

Response.ErrorCode

string

Tencents Fehlercode, dokumentiert als leerer String, wenn kein Fehler vorliegt. Router liest ihn nicht mehr, sobald `Status` vorhanden ist.

Response.ErrorMessage

string

Tencents Fehlermeldung, dokumentiert als leerer String, wenn kein Fehler vorliegt. Router liest sie nicht mehr, sobald `Status` vorhanden ist.

Response.RequestId

string

Tencents eigene Anfrage-ID für die Fehlersuche mit Tencent. Sie ist weder die Job-ID noch ein Asset.

Response.ResultFile3Ds

object[]

erforderlich

Die generierten 3D-Dateien der abgeschlossenen Aufgabe. Im Dokument, das Router zurückgibt, vorhanden und nicht leer; mindestens ein Eintrag trägt eine abrufbare `Url`. Die Links stammen von Tencent und sind dokumentiert 24 Stunden lang gültig.

Response.ResultFile3Ds[].PreviewImageUrl

string (uri)

URL der BildvorschauFormat: `uri`

Response.ResultFile3Ds[].Type

string

Dateiformat. Eine abgeschlossene Aufgabe kann mehrere Einträge in keiner festen Reihenfolge zurückgeben, und nicht jeder Eintrag ist ein Mesh: Bei den UV- und Smart-Topology-Operationen wurden OBJ-, GLB- und FBX-Meshes neben einem IMAGE (einer PNG-Textur) beobachtet. Wählen Sie einen Eintrag über `Type` und nicht über die Position. Bewusst kein Enum: Die obigen Werte sind nur die beobachteten, diese Komponente wird mit Operationen geteilt, deren Ausgabe nie beobachtet wurde (part, texture-edit), und das Ausgabeschema ist deskriptiv, sodass ein nicht aufgelisteter Wert, den Tencent zurückgibt, ein gesundes Ergebnis nicht in eine Schemaverletzung verwandeln darf.

Response.ResultFile3Ds[].Url

string (uri)

Datei-URL (24 Stunden gültig)Format: `uri`

Response.Status

string

erforderlich

Mögliche Werte: `DONE`

## Beispiele

### Eingaben
    
    
    {
      "File3D": {
        "Type": "GLB",
        "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.glb"
      }
    }
    

### Ausgaben
    
    
    {
      "Response": {
        "ErrorCode": "",
        "ErrorMessage": "",
        "RequestId": "9a1c0d4e-77b2-4e0c-8f2e-2f9a1c0d4e77",
        "ResultFile3Ds": [
          {
            "PreviewImageUrl": "https://example.invalid/tencent/hunyuan-3d-smart-topology/preview.png",
            "Type": "GLB",
            "Url": "https://example.invalid/tencent/hunyuan-3d-smart-topology/retopologised.glb"
          }
        ],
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code)

[Hunyuan 3D Part](https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-3d-part/code)[Hunyuan 3D Texture Edit](https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code)
