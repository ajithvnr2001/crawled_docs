---
url: https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code/
title: Hunyuan 3D Texture Edit mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:21.030030+00:00
---

# Hunyuan 3D Texture Edit mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code/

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

# Hunyuan 3D Texture Edit mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie tencent/hunyuan-3d-texture-edit über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `tencent/hunyuan-3d-texture-edit`, bereitgestellt von Comfy Router von Tencent. **Eingabe:** 3D, Text · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `tencent/hunyuan-3d-texture-edit` **Endpunkt:** `POST https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit`

  * Auf das Ergebnis warten

  * In Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "tencent/hunyuan-3d-texture-edit",
            {
                "File3D": {
                    "Type": "FBX",
                    "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx",
                },
                "Prompt": "a kitten",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("tencent/hunyuan-3d-texture-edit", {
      File3D: {
        Type: "FBX",
        Url: "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx",
      },
      Prompt: "a kitten",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"File3D\": {\"Type\":\"FBX\",\"Url\":\"https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx\"}, \"Prompt\": \"a kitten\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgeholt. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "tencent/hunyuan-3d-texture-edit",
                {
                    "File3D": {
                        "Type": "FBX",
                        "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx",
                    },
                    "Prompt": "a kitten",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("tencent/hunyuan-3d-texture-edit", {
      File3D: {
        Type: "FBX",
        Url: "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx",
      },
      Prompt: "a kitten",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"File3D\": {\"Type\":\"FBX\",\"Url\":\"https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx\"}, \"Prompt\": \"a kitten\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/tencent/hunyuan-3d-texture-edit/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

EnablePBR

boolean

Ob der PBR-Texturparameter aktiviert werden soll; wird nur bei Verwendung von Prompt unterstützt.

File3D

object

erforderlich

3D-Datei-Eingabe für die Texturbearbeitung

File3D.Type

string

erforderlich

Formattyp der 3D-DateiMögliche Werte: `FBX`

File3D.Url

string (uri)

erforderlich

URL der 3D-Datei, deren Textur bearbeitet wirdFormat: `uri`

Image

object

Referenzbild: Base64-Daten oder Bild-URL

Image.Base64

string

Base64-kodiertes Bild. Auflösung 128-4096 pro Seite, konvertiertes Base64 unter 10MB. Formate jpg, jpeg, png.

Image.Url

string (uri)

Bild-URL. Wenn sowohl Base64 als auch Url angegeben wird, hat Url Vorrang.Format: `uri`

Prompt

string

Beschreibt die Texturbearbeitung. Entweder Image oder Prompt ist erforderlich; beide können nicht gemeinsam verwendet werden.

Generiert aus dem Schema, das Router unter `GET /v2/models/tencent/hunyuan-3d-texture-edit/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

Response

object

erforderlich

Response.ErrorCode

string

Tencents Fehlercode, laut Dokumentation eine leere Zeichenkette, wenn kein Fehler vorliegt. Router liest ihn nicht mehr, sobald `Status` vorhanden ist.

Response.ErrorMessage

string

Tencents Fehlermeldung, laut Dokumentation eine leere Zeichenkette, wenn kein Fehler vorliegt. Router liest sie nicht mehr, sobald `Status` vorhanden ist.

Response.RequestId

string

Tencents eigene Anfragekennung für die Fehlersuche bei Tencent. Sie ist weder die Job-ID noch ein Asset.

Response.ResultFile3Ds

object[]

erforderlich

Die generierten 3D-Dateien der abgeschlossenen Aufgabe. Im Dokument, das Router zurückgibt, sind sie vorhanden und nicht leer; mindestens ein Eintrag enthält eine abrufbare `Url`. Die Links stammen von Tencent selbst und sind laut Dokumentation 24 Stunden lang gültig.

Response.ResultFile3Ds[].PreviewImageUrl

string (uri)

URL der BildvorschauFormat: `uri`

Response.ResultFile3Ds[].Type

string

Dateiformat. Eine abgeschlossene Aufgabe kann mehrere Einträge in beliebiger Reihenfolge zurückgeben, und nicht jeder Eintrag ist ein Mesh: Bei den UV- und Smart-Topology-Operationen wurde beobachtet, dass sie OBJ-, GLB- und FBX-Meshes neben einem IMAGE (einer PNG-Textur) zurückgeben. Wählen Sie einen Eintrag nach `Type` und nicht nach der Position aus. Bewusst kein Enum: Die oben genannten Werte sind nur die beobachteten, diese Komponente wird mit Operationen geteilt, deren Ausgabe nie beobachtet wurde (part, texture-edit), und das Ausgabeschema ist beschreibend, sodass ein nicht aufgelisteter Wert, den Tencent zurückgibt, ein gesundes Ergebnis nicht in einen Schemaverstoß verwandeln darf.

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
        "Type": "FBX",
        "Url": "https://vcg-test-1258344699.cos.ap-guangzhou.myqcloud.com/test/3d/test.fbx"
      },
      "Prompt": "a kitten"
    }
    

### Ausgaben
    
    
    {
      "Response": {
        "ErrorCode": "",
        "ErrorMessage": "",
        "RequestId": "9a1c0d4e-77b2-4e0c-8f2e-2f9a1c0d4e77",
        "ResultFile3Ds": [
          {
            "PreviewImageUrl": "https://example.invalid/tencent/hunyuan-3d-texture-edit/preview.png",
            "Type": "GLB",
            "Url": "https://example.invalid/tencent/hunyuan-3d-texture-edit/retextured.glb"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/tencent/hunyuan-3d-texture-edit/code)

[Hunyuan 3D Smart Topology](https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-3d-smart-topology/code)[Hunyuan 3D Uv](https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-3d-uv/code)
