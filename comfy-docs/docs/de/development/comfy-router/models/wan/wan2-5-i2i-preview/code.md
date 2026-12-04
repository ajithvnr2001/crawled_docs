---
url: https://docs.comfy.org/de/development/comfy-router/models/wan/wan2-5-i2i-preview/code/
title: Wan 2.5 I2I Preview mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:24.703839+00:00
---

# Wan 2.5 I2I Preview mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/wan/wan2-5-i2i-preview/code/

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



Wan

# Wan 2.5 I2I Preview mit Comfy Router verwenden

Seite kopierenSeite kopieren

wan/wan2.5-i2i-preview über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `wan/wan2.5-i2i-preview`, bereitgestellt von Comfy Router von Wan. **Eingabe:** Bild, Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `wan/wan2.5-i2i-preview` **Endpunkt:** `POST https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview`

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
            "wan/wan2.5-i2i-preview",
            {
                "input": {
                    "images": ["https://example.invalid/red-maple-leaf.png"],
                    "prompt": "Make the leaf golden.",
                },
                "parameters": {
                    "n": 1,
                    "size": "768*768",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("wan/wan2.5-i2i-preview", {
      input: {
        images: ["https://example.invalid/red-maple-leaf.png"],
        prompt: "Make the leaf golden.",
      },
      parameters: {
        n: 1,
        size: "768*768",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"images\":[\"https://example.invalid/red-maple-leaf.png\"],\"prompt\":\"Make the leaf golden.\"}, \"parameters\": {\"n\":1,\"size\":\"768*768\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "wan/wan2.5-i2i-preview",
                {
                    "input": {
                        "images": ["https://example.invalid/red-maple-leaf.png"],
                        "prompt": "Make the leaf golden.",
                    },
                    "parameters": {
                        "n": 1,
                        "size": "768*768",
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Pollen, bis die Anfrage abgeschlossen ist, und dabei den Retry-After abwarten, den der Server nennt.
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
    const handle = await comfy.models.submit("wan/wan2.5-i2i-preview", {
      input: {
        images: ["https://example.invalid/red-maple-leaf.png"],
        prompt: "Make the leaf golden.",
      },
      parameters: {
        n: 1,
        size: "768*768",
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Pollen, bis die Anfrage abgeschlossen ist, und dabei den Retry-After abwarten, den der Server nennt.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"images\":[\"https://example.invalid/red-maple-leaf.png\"],\"prompt\":\"Make the leaf golden.\"}, \"parameters\": {\"n\":1,\"size\":\"768*768\"}}"
    
    # 2. Pollen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden abwarten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/wan/wan2.5-i2i-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

Geben Sie grundlegende Informationen ein, etwa Prompt-Wörter, Bilder usw.

input.images

string[]

erforderlich

Array aus 1 bis 3 Bild-URLs für die Bild-zu-Bild-Generierung

input.negative_prompt

string

Negativer Prompt zur Beschreibung von Inhalten, die Sie nicht im Bild sehen möchten. Er zählt auf dasselbe Eingabe-Budget wie der Prompt.

input.prompt

string

erforderlich

Positiver Prompt zur Beschreibung der erwarteten Bildelemente und visuellen Merkmale. Unterstützt Chinesisch und Englisch. Ein Prompt, der länger ist als das Modell liest, wird gekürzt und nicht abgelehnt. Der Anbieter lehnt eine Anfrage ab, bei der prompt und negative_prompt zusammen länger als etwa 60,850 Bytes UTF-8-Text sind (etwa 20,000 chinesische Zeichen), und antwortet mit InvalidParameter `Range of input length should be [1, 61440]`.

model

string

Die ID des Modells, das für die Bild-zu-Bild-Generierung aufgerufen wird. Auf dieser Komponente NICHT eingeschränkt: Comfy Router füllt sie aus dem Pfadsegment `{model}` von `POST /v2/models/wan/{model}`. Ein direkter v1-Aufruf von `POST /proxy/wan/api/v1/services/aigc/image2image/image-synthesis` MUSS sie angeben, und das Enum der akzeptierten Schreibweisen liegt auf der eigenen Komponente dieser Operation, `WanImage2ImageGenerationRequest`.

parameters

object

Parameter für die Bildverarbeitung

parameters.n

integer

Standard:"1"

Anzahl der generierten Bilder. Bereich 1-4. Wenn der Body es auslässt, sendet Comfy 1 an den Anbieter und berechnet 1 BildBereich: `1` bis `4`

parameters.seed

integer

Zufallszahlen-Seed zur Steuerung der Zufälligkeit. Bereich [0, 2147483647]Bereich: `0` bis `2147483647`

parameters.size

string

Standard:"\"1280*1280\""

Die Auflösung des Ausgabebilds im Format Breite _Höhe. Standard ist 1280_ 1280\. Die API akzeptiert eine Pixelfläche zwischen 589824 (768 _768) und 1638400 (1280_ 1280) mit einem Seitenverhältnis zwischen 1:4 und 4:1

parameters.watermark

boolean

Standard:"false"

Ob ein Wasserzeichen-Logo in der unteren rechten Ecke hinzugefügt wird

Generiert aus dem Schema, das der Router unter `GET /v2/models/wan/wan2.5-i2i-preview/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

output

object

erforderlich

output.actual_prompt

string

Tatsächlicher Prompt nach intelligenter Umschreibung (für Video-Aufgaben)

output.check_audio

string

Audio-URL für I2V-Aufgaben mit Audiogenerierung

output.code

string

Der Fehlercode für die fehlgeschlagene Anfrage (wird bei erfolgreicher Anfrage nicht zurückgegeben)

output.end_time

string

Zeitpunkt des Abschlusses der Aufgabe

output.message

string

Detaillierte Informationen zur fehlgeschlagenen Anfrage (wird bei erfolgreicher Anfrage nicht zurückgegeben)

output.orig_prompt

string

Ursprünglicher Eingabe-Prompt (für Video-Aufgaben)

output.results

object[]

Liste der Aufgabenergebnisse für Bildgenerierungsaufgaben

output.results[].actual_prompt

string

Tatsächlicher Prompt nach intelligenter Umschreibung (falls aktiviert)

output.results[].code

string

Fehlercode des Bildes (wird zurückgegeben, wenn einige Aufgaben fehlschlagen)

output.results[].message

string

Fehlerinformation des Bildes (wird zurückgegeben, wenn einige Aufgaben fehlschlagen)

output.results[].orig_prompt

string

Ursprünglicher Eingabe-Prompt

output.results[].url

string

Bild-URL des generierten Bildes

output.scheduled_time

string

Ausführungszeit der Aufgabe

output.submit_time

string

Übermittlungszeit der Aufgabe

output.task_id

string

erforderlich

Aufgaben-ID

output.task_metrics

object

Statistik der Aufgabenergebnisse für Bildgenerierungsaufgaben

output.task_metrics.FAILED

integer

Anzahl fehlgeschlagener Aufgaben

output.task_metrics.SUCCEEDED

integer

Anzahl erfolgreicher Aufgaben

output.task_metrics.TOTAL

integer

Gesamtzahl der Aufgaben

output.task_status

string

erforderlich

Status der AufgabeMögliche Werte: `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELED`, `UNKNOWN`

output.video_url

string

Video-URL für abgeschlossene Video-Generierungsaufgaben. Gültigkeitsdauer des Links: 24 Stunden

request_id

string

erforderlich

Eindeutige Kennung der Anfrage

usage

object

Statistik der Ausgabeinformationen. Nur erfolgreiche Ergebnisse werden gezählt

usage.SR

integer

Auflösungsstufe des Videos (I2V- und wan3.0-video-Aufgaben)

usage.duration

number

Dauer des generierten Videos in Sekunden (I2V- und wan3.0-video-Aufgaben)

usage.fps

integer

Bildrate des generierten Videos (wan3.0-video-Aufgaben)

usage.image_count

integer

Anzahl der generierten Bilder (T2I- und I2I-Aufgaben)

usage.input_video_duration

number

Dauer des Eingabevideos in Sekunden, 0.0 ohne Videoeingabe (wan3.0-video-Aufgaben)

usage.output_video_duration

number

Dauer des Ausgabevideos in Sekunden (wan3.0-video-Aufgaben)

usage.ratio

string

Seitenverhältnis des generierten Videos, z. B. 16:9 (wan3.0-video-Aufgaben)

usage.size

string

Bildauflösung (T2I- und I2I-Aufgaben)

usage.video_count

integer

Anzahl der generierten Videos (T2V-Aufgaben)

usage.video_duration

number

Dauer des generierten Videos in Sekunden (T2V-Aufgaben)

usage.video_ratio

string

Auflösungsverhältnis des Videos (T2V-Aufgaben)

code

string

Fehlercode für eine fehlgeschlagene Anfrage, gemeldet auf der ROOT-Ebene der Hülle und nicht unter `output` (wird bei erfolgreicher Anfrage nicht zurückgegeben).

message

string

Detaillierte Informationen zu einer fehlgeschlagenen Anfrage, gemeldet auf der ROOT-Ebene der Hülle und nicht unter `output` (wird bei erfolgreicher Anfrage nicht zurückgegeben). Lesen Sie diese Angabe, bevor Sie auf `output.message` zurückgreifen.

## Beispiele

### Eingaben
    
    
    {
      "input": {
        "images": [
          "https://example.invalid/red-maple-leaf.png"
        ],
        "prompt": "Make the leaf golden."
      },
      "parameters": {
        "n": 1,
        "size": "768*768"
      }
    }
    

### Ausgaben
    
    
    {
      "output": {
        "end_time": "2027-01-01T00:00:12.000Z",
        "results": [
          {
            "actual_prompt": "a single red maple leaf resting on still water, shallow depth of field, soft morning light",
            "orig_prompt": "a single red maple leaf resting on still water",
            "url": "https://example.invalid/wan/generated-1.png"
          },
          {
            "code": "DataInspectionFailed",
            "message": "This candidate was rejected; the task as a whole succeeded.",
            "orig_prompt": "a single red maple leaf resting on still water"
          }
        ],
        "scheduled_time": "2027-01-01T00:00:01.000Z",
        "submit_time": "2027-01-01T00:00:00.000Z",
        "task_id": "0385dc79-5ff8-4d82-bcb6-7c1a9f2e4d60",
        "task_metrics": {
          "FAILED": 1,
          "SUCCEEDED": 1,
          "TOTAL": 2
        },
        "task_status": "SUCCEEDED"
      },
      "request_id": "7574ee8f-38a3-4b1e-9280-11c33ab46e51",
      "usage": {
        "image_count": 1,
        "size": "1280*1280"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/wan/wan2-5-i2i-preview/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/wan/wan2-5-i2i-preview/code)

[HappyHorse 1.1 T2V](https://docs.comfy.org/de/development/comfy-router/models/wan/happyhorse-1-1-t2v/code)[Wan 2.5 I2V Preview](https://docs.comfy.org/de/development/comfy-router/models/wan/wan2-5-i2v-preview/code)
