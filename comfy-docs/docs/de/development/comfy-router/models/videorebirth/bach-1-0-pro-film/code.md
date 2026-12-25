---
url: https://docs.comfy.org/de/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code/
title: Bach 1.0 Pro Film mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:51.418785+00:00
---

# Bach 1.0 Pro Film mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code/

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



Videorebirth

# Bach 1.0 Pro Film mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie videorebirth/bach-1.0-pro-film über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `videorebirth/bach-1.0-pro-film`, bereitgestellt über Comfy Router von Videorebirth. **Eingabe:** Text, Bild, Video, Audio · **Ausgabe:** Video + Audio

Dieses Modell ist nur über die Warteschlange verfügbar. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests` ab und fragen Sie das Ergebnis ab, wie die Snippets unten zeigen. Die synchrone Route (`POST /v2/models/videorebirth/bach-1.0-pro-film`) antwortet mit `403` / `not_enabled`. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `videorebirth/bach-1.0-pro-film` **Endpunkt:** `POST https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests` Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt.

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
                "videorebirth/bach-1.0-pro-film",
                {
                    "input": {
                        "aspect_ratio": "16:9",
                        "duration": 5,
                        "prompt": "A cinematic daytime street scene, slow dolly forward, light rain",
                        "resolution": "1080p",
                        "task": "t2v",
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
    const handle = await comfy.models.submit("videorebirth/bach-1.0-pro-film", {
      input: {
        aspect_ratio: "16:9",
        duration: 5,
        prompt: "A cinematic daytime street scene, slow dolly forward, light rain",
        resolution: "1080p",
        task: "t2v",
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
    curl https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"aspect_ratio\":\"16:9\",\"duration\":5,\"prompt\":\"A cinematic daytime street scene, slow dolly forward, light rain\",\"resolution\":\"1080p\",\"task\":\"t2v\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

Das zu generierende Video

input.aspect_ratio

string

Seitenverhältnis: 4:3, 3:4, 16:9, 9:16, 21:9, 1:1 oder auto. Standard ist 16:9. i2v verwendet immer auto

input.duration

number

Ausgabelänge in Sekunden: 5 bis 16 für t2v und i2v, 4 bis 30 für r2v. Standard ist 5. Abgerechnete Sekunden werden auf die nächste volle Sekunde aufgerundet. Wird im edit-Modus nicht verwendetFormat: `double`

input.end_image_url

string

Bild-URL des letzten Frames für i2v

input.generate_audio

boolean

Ob das Video eine Audiospur hat. Standard ist true

input.image_url

string

Bild-URL des ersten Frames für i2v. Sende dieses Feld, end_image_url oder beide

input.prompt

string

erforderlich

Textbeschreibung des Videos, bis zu 6.500 Zeichen. Benenne Referenzen als @Image1, @Video1 und @Audio1

input.reference_inputs

object[]

Referenzmedien für r2v. Mindestens ein Bild oder Video. Bis zu 3 Videos und 3 Audioclips

input.reference_inputs[].start_time

number

Startversatz innerhalb dieses Assets, in SekundenFormat: `double`

input.reference_inputs[].type

string

erforderlich

Medientyp: image, video oder audio. Jede Sekunde eines Referenzvideos wird abgerechnet. Bilder und Audio sind kostenlos

input.reference_inputs[].url

string

erforderlich

Öffentliche HTTP- oder HTTPS-URL des Assets

input.resolution

string

Ausgabeauflösung: 480p, 1080p oder 4k. Standard ist 1080p. Sie bestimmt den Preis pro Sekunde

input.seed

integer

Zufälliger Seed, 1 bis 100000

input.task

string

Generierungsmodus: t2v, i2v oder r2v. Standard ist t2v. t2v ignoriert image_url, end_image_url und reference_inputs

input.task_mode

string

Referenz-Untermodus: auto oder edit. Standard ist auto. edit erfordert task r2v und genau ein Video in reference_inputs; die Ausgabelänge richtet sich nach diesem Video

model_name

string

Modellname: Bach-1.0-Pro, Bach-1.0-Pro-Ads oder Bach-1.0-Pro-Film. Groß- und Kleinschreibung wird nicht beachtet. Auf der Comfy-Router-Route wird er aus dem Pfad übernommen und kann weggelassen werden

Generiert aus dem Schema, das Router unter `GET /v2/models/videorebirth/bach-1.0-pro-film/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

integer

Ergebniscode, 200 bei Erfolg

data

object

Die Aufgabe

data.completed_at

number

Abschlusszeit, Unix-Zeitstempel in Sekunden, bei einer beendeten Aufgabe vorhandenFormat: `double`

data.created_at

number

Erstellungszeit, Unix-Zeitstempel in SekundenFormat: `double`

data.estimated_seconds

number

Geschätzte Generierungszeit in Sekunden, vorhanden, während die Aufgabe verarbeitet wirdFormat: `double`

data.message

string

Fehlergrund, vorhanden, wenn status TASK_FAILED ist

data.started_at

number

Startzeit, Unix-Zeitstempel in SekundenFormat: `double`

data.status

string

TASK_PENDING, TASK_PROCESSING, TASK_SUCCEEDED oder TASK_FAILED

data.task_id

string

Die Aufgaben-ID

data.usage

object

Nutzung einer beendeten Aufgabe

data.usage.video_output

number

Abgerechnete Ausgabesekunden, aufgerundet. Im edit-Modus ist es die Länge des Referenzvideos. 0 bei einer fehlgeschlagenen AufgabeFormat: `double`

data.video_url

string

URL des fertigen Videos, vorhanden, wenn status TASK_SUCCEEDED ist

message

string

Beschreibung des Ergebnisses

timestamp

number

Zeitpunkt der Antwort, Unix-Zeitstempel in SekundenFormat: `double`

## Beispiele

### Eingaben
    
    
    {
      "input": {
        "aspect_ratio": "16:9",
        "duration": 5,
        "prompt": "A cinematic daytime street scene, slow dolly forward, light rain",
        "resolution": "1080p",
        "task": "t2v"
      }
    }
    

### Ausgaben
    
    
    {
      "code": 200,
      "data": {
        "completed_at": 1778313700,
        "created_at": 1778313600,
        "started_at": 1778313610,
        "status": "TASK_SUCCEEDED",
        "task_id": "550e8400-e29b-41d4-a716-446655440000",
        "usage": {
          "video_output": 5
        },
        "video_url": "https://example.com/result.mp4"
      },
      "message": "Success",
      "timestamp": 1778313700
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code)

[Bach 1.0 Pro Ads](https://docs.comfy.org/de/development/comfy-router/models/videorebirth/bach-1-0-pro-ads/code)[Bach 1.0 Pro](https://docs.comfy.org/de/development/comfy-router/models/videorebirth/bach-1-0-pro/code)
