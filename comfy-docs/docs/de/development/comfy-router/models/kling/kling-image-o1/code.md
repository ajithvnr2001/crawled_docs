---
url: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-image-o1/code/
title: Kling Image O1 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:08.551460+00:00
---

# Kling Image O1 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-image-o1/code/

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



Kling

# Kling Image O1 mit Comfy Router verwenden

Seite kopierenSeite kopieren

kling/kling-image-o1 über Comfy Router aufrufen: Endpoint, Anfrageform und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `kling/kling-image-o1`, bereitgestellt von Comfy Router von Kling. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `kling/kling-image-o1` **Endpunkt:** `POST https://api.comfy.org/v2/models/kling/kling-image-o1`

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
            "kling/kling-image-o1",
            {
                "aspect_ratio": "1:1",
                "n": 1,
                "prompt": "A watercolour koi pond at dawn, soft light.",
                "resolution": "1k",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("kling/kling-image-o1", {
      aspect_ratio: "1:1",
      n: 1,
      prompt: "A watercolour koi pond at dawn, soft light.",
      resolution: "1k",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-image-o1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"1:1\", \"n\": 1, \"prompt\": \"A watercolour koi pond at dawn, soft light.\", \"resolution\": \"1k\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/kling/kling-image-o1/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "kling/kling-image-o1",
                {
                    "aspect_ratio": "1:1",
                    "n": 1,
                    "prompt": "A watercolour koi pond at dawn, soft light.",
                    "resolution": "1k",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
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
    const handle = await comfy.models.submit("kling/kling-image-o1", {
      aspect_ratio: "1:1",
      n: 1,
      prompt: "A watercolour koi pond at dawn, soft light.",
      resolution: "1k",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-image-o1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"1:1\", \"n\": 1, \"prompt\": \"A watercolour koi pond at dawn, soft light.\", \"resolution\": \"1k\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden jeder Antwort abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-image-o1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/kling/kling-image-o1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"auto\""

Seitenverhältnis der generierten Bilder (Breite:Höhe). auto generiert Bilder intelligent anhand des eingehenden Inhalts.Mögliche Werte: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `3:2`, `2:3`, `21:9`, `auto`

callback_url

string (uri)

Die Callback-Benachrichtigungsadresse für das Ergebnis dieser Aufgabe. Wenn konfiguriert, benachrichtigt der Server aktiv, sobald sich der Aufgabenstatus ändert. Wird ignoriert: comfy-api verwirft dieses Feld vor dem Weiterleiten; Comfy Router übernimmt das Polling für Sie.Format: `uri`

element_list

object[]

Liste der Referenz-Elemente auf Basis der Element-ID-Konfiguration. Die Summe aus Referenz-Elementen und Referenzbildern darf 10 nicht überschreiten.

element_list[].element_id

integer

erforderlich

Element-IDFormat: `int64`

external_task_id

string

Benutzerdefinierte Aufgaben-ID. Muss innerhalb eines einzelnen Benutzerkontos eindeutig sein. Wird ignoriert: comfy-api verwirft dieses Feld vor dem Weiterleiten; Comfy Router übernimmt das Polling für Sie.

image_list

object[]

Liste der Referenzbilder. Unterstützt die Eingabe einer Base64-Kodierung des Bildes oder einer Bild-URL (Zugänglichkeit sicherstellen). Unterstützte Formate sind .jpg/.jpeg/.png. Die Dateigröße darf 10 MB nicht überschreiten. Breite und Höhe dürfen nicht unter 300 px liegen, das Seitenverhältnis muss zwischen 1:2.5 und 2.5:1 liegen. Die Summe aus Referenz-Elementen und Referenzbildern darf 10 nicht überschreiten.

image_list[].image

string

erforderlich

Base64-Kodierung des Bildes oder Bild-URL (Zugänglichkeit sicherstellen)

model_name

string

Modellname. Lassen Sie das Feld weg oder senden Sie null, wenn Sie Comfy Router verwenden; das Modell wird über den Anfragepfad ausgewählt. Ein angegebener Name muss zu diesem Pfad passen.

n

integer

Standard:"1"

Anzahl der generierten Bilder. Wertebereich [1,9].Bereich: `1` bis `9`

prompt

string

erforderlich

Text-Prompt, der positive und negative Beschreibungen enthalten kann. Darf 2.500 Zeichen nicht überschreiten. Das Omni-Modell erreicht verschiedene Fähigkeiten über Prompts mit Elementen und Bildern. Geben Sie ein Bild im Format <<<>>> an, zum Beispiel <<<image_1>>>.

resolution

string

Standard:"\"1k\""

Auflösung der Bildgenerierung. 1k ist 1K-Standard, 2k ist 2K-Hochauflösung, 4k ist 4K-Hochauflösung.Mögliche Werte: `1k`, `2k`, `4k`

result_type

string

Standard:"\"single\""

Legt fest, ob ein einzelnes Bild oder eine Bildserie generiert wird. series wird für kling-image-o1 nicht unterstützt (das gilt auch für den v1-Proxy, wenn model_name weggelassen wird); eine solche Anfrage wird mit HTTP 400 abgelehnt.Mögliche Werte: `single`, `series`

series_amount

integer

Standard:"4"

Anzahl der Bilder in einer Serie. Wertebereich [2,9].Bereich: `2` bis `9`

Generiert aus dem Schema, das Router unter `GET /v2/models/kling/kling-image-o1/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

integer

Fehlercode

data

object

data.created_at

integer

Erstellungszeit der Aufgabe, Unix-Zeitstempel in Millisekunden

data.task_id

string

Aufgaben-ID

data.task_info

object

data.task_info.external_task_id

string

Kunden­definierte Aufgaben-ID

data.task_result

object

data.task_result.images

object[]

data.task_result.images[].index

integer

Bildnummer (0-9)

data.task_result.images[].url

string (uri)

URL des generierten BildesFormat: `uri`

data.task_result.result_type

string

Ob das Ergebnis ein einzelnes Bild oder eine Bildserie istMögliche Werte: `single`, `series`

data.task_result.series_images

object[]

Ergebnisliste der Serienbilder

data.task_result.series_images[].index

integer

Laufende Nummer des Serienbildes

data.task_result.series_images[].url

string (uri)

URL des generierten BildesFormat: `uri`

data.task_status

string

AufgabenstatusMögliche Werte: `submitted`, `processing`, `succeed`, `failed`

data.task_status_msg

string

Informationen zum Aufgabenstatus; zeigt den Fehlergrund an, wenn die Aufgabe fehlschlägt (etwa beim Auslösen der Inhaltsrisikokontrolle der Plattform usw.)

data.updated_at

integer

Aktualisierungszeit der Aufgabe, Unix-Zeitstempel in Millisekunden

message

string

Fehlermeldung

request_id

string

Anfrage-ID

## Beispiele

### Eingaben
    
    
    {
      "aspect_ratio": "1:1",
      "n": 1,
      "prompt": "A watercolour koi pond at dawn, soft light.",
      "resolution": "1k"
    }
    

### Ausgaben
    
    
    {
      "code": 0,
      "data": {
        "created_at": 1798761600000,
        "task_id": "kling-image-task-3c4d5e6f7a8b",
        "task_result": {
          "images": [
            {
              "index": 0,
              "url": "https://example.invalid/kling/kling-image-o1/generated.png"
            }
          ],
          "result_type": "single"
        },
        "task_status": "succeed",
        "task_status_msg": "",
        "updated_at": 1798761660000
      },
      "message": "SUCCEED",
      "request_id": "6a4b2c80-1e93-4d57-b8f2-05c7e9a3d146"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/kling/kling-image-o1/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/kling/kling-image-o1/code)

[Kling Image 4.0](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-image-4-0/code)[Kling Long Image 4.0](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-long-image-4-0/code)
