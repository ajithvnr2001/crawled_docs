---
url: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-video-upscale/code/
title: FLUX Video Upscale mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:58.710600+00:00
---

# FLUX Video Upscale mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-video-upscale/code/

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



Black Forest Labs

# FLUX Video Upscale mit Comfy Router verwenden

Seite kopierenSeite kopieren

Python-, TypeScript- und cURL-Snippets zum Upscaling eines Videos mit FLUX Video Upscale über Comfy Router, plus Anfragefelder und Form des Ergebnisses

Seite kopierenSeite kopieren

API-Referenz für FLUX Video Upscale. FLUX Video Upscale ist der Video-Upscaler von Black Forest Labs: Sie senden ein Video und erhalten eine Version mit höherer Auflösung zurück. **Eingabe:** Video · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `bfl/video-upscale-v1` **Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/video-upscale-v1`

  * Auf das Ergebnis warten

  * In Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "bfl/video-upscale-v1",
                {
                    "input_video": "https://your-host.example/clip.mp4",
                    "upscale_factor": 2,
                    "creativity": 1,
                },
            )
    
        print("video:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    type Result = { result: { sample: string } };
    const result = await comfy.models.run<Result>("bfl/video-upscale-v1", {
      input_video: "https://your-host.example/clip.mp4",
      upscale_factor: 2,
      creativity: 1,
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.result.sample);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/video-upscale-v1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_video\": \"https://your-host.example/clip.mp4\", \"upscale_factor\": 2, \"creativity\": 1}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/video-upscale-v1/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "bfl/video-upscale-v1",
                {
                    "input_video": "https://your-host.example/clip.mp4",
                    "upscale_factor": 2,
                    "creativity": 1,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("video:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    type Result = { result: { sample: string } };
    const handle = await comfy.models.submit<Result>("bfl/video-upscale-v1", {
      input_video: "https://your-host.example/clip.mp4",
      upscale_factor: 2,
      creativity: 1,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage führt hier zu einer Ablehnung.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.result.sample);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bfl/video-upscale-v1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_video\": \"https://your-host.example/clip.mp4\", \"upscale_factor\": 2, \"creativity\": 1}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/video-upscale-v1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/bfl/video-upscale-v1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

creativity

integer

Standard:"1"

0 bewahrt die Quelle präzise und schärft sie; 1 erlaubt eine kreative Detailanreicherung, die Gesichter oder Produkte nicht streng erhält.Bereich: `0` bis `1`

input_video

string

erforderlich

Das zu skalierende Video, entweder eine HTTP(S)-URL oder ein base64-kodiertes MP4. Höchstens 20 Sekunden Ausgangsmaterial, 50MB und 2560x1440 (3.7 Megapixel) pro Frame; skalieren Sie eine größere Quelle herunter, bevor Sie sie übermitteln.

prompt

string

Optionale Beschreibung des Inhalts des Clips, die die verstärkten Details steuert. Leer lassen für ein neutrales Upscaling.

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderation von Prompt und Ausgabeframes, wobei 0 am strengsten ist.Bereich: `0` bis `4`

upscale_factor

number

Standard:"2"

Skalierung der Ausgabe relativ zur Auflösung der Quelle. Die Ausgabe behält das Seitenverhältnis der Quelle bei und ist auf etwa 14.4 Megapixel pro Frame begrenzt, daher werden sehr große Quellen um weniger als den angeforderten Faktor skaliert. Es gibt keine Auflösungsoption; um 2K (2560x1440) oder 4K (3840x2160) zu erreichen, dividieren Sie die Zielhöhe durch die Höhe der Quelle. Eine 720p-Quelle erreicht 2K bei 2 und 4K bei 3; eine 1080p-Quelle erreicht 4K bei 2, kann 2K aber nicht erreichen, dafür wäre 1.33 nötig.Bereich: `1.5` bis `3`Format: `float`

webhook_secret

string

Optionales Secret für die Verifizierung der Webhook-Signatur.

webhook_url

string (uri)

URL zum Empfang von Webhook-Benachrichtigungen.Format: `uri`

Generiert aus dem Schema, das Router unter `GET /v2/models/bfl/video-upscale-v1/openapi.json` bereitstellt: dasselbe Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cost

number

Vom Anbieter gemeldete Kosten in Credits, befüllt, sobald die Aufgabe `Ready` ist.Format: `float`

id

string

erforderlich

BFL-Aufgabenkennung.

progress

number

Optionaler Generierungsfortschritt, den BFL meldet.Bereich: `0` bis `1`Format: `float`

result

object

erforderlich

Die abgeschlossene Generierung. Hier nicht nullable: Der `required`-Eintrag dieser Komponente ist das Versprechen, dass ein `200` das Ergebnis enthält, und ein nullable `result` würde das auf eine Prüfung auf Schlüsselpräsenz reduzieren.

result.cost

number

Vom Anbieter gemeldete Kosten der Generierung. Dies ist BFLs Zahl, nicht die Abbuchung von Comfy.Format: `double`

result.duration

number

Vom Anbieter gemeldete Dauer der Generierung in Sekunden.Format: `double`

result.end_time

number

Vom Anbieter gemeldete Fertigstellungszeit der Generierung, in Sekunden seit der Unix-Epoche. `double` aus demselben Grund wie bei `start_time`.Format: `double`

result.prompt

string

Der Prompt, mit dem die Generierung tatsächlich gelaufen ist, nach einem eventuellen Prompt-Upsampling.

result.sample

string (uri)

Signierte URL für das generierte Asset. Router hostet das Asset auf Comfy-Speicher neu und schreibt dieses Feld um, daher ist es normalerweise eine von Comfy gehostete URL, die bis zu 24 Stunden gültig ist: beim Ausstellen für 24 Stunden signiert und aus einem 23-Stunden-Memo erneut ausgegeben, sodass eine spätere Abfrage eine URL zurückgeben kann, die nur noch eine Stunde gültig ist; ein Leaf, dessen Re-Hosting nicht durchgeführt werden konnte, behält stattdessen BFLs eigene kurzlebige Auslieferungs-URL: etwa zwei Stunden für Video, etwa zehn Minuten für Bilder. So oder so läuft der Link ab, laden Sie das Asset also herunter, statt die URL zu speichern.Format: `uri`

result.seed

integer

Der Seed, den die Generierung verwendet hat, ob bereitgestellt oder vom Anbieter gewählt. Als `int64` deklariert, weil BFL Seeds über 2^31 zurückgibt (z. B. 2784347701), die ein unformatiertes `integer` in vielen SDK-Generatoren als 32-Bit-Feld erzeugt.Format: `int64`

result.start_time

number

Vom Anbieter gemeldete Startzeit der Generierung, in Sekunden seit der Unix-Epoche. `double`, nicht `float`: Der float32-Abstand nahe einem heutigen Epochenwert liegt bei ~128 Sekunden, was die Spanne einer ganzen Generierung auf einen einzigen dekodierten Wert zusammenfallen lässt.Format: `double`

status

string

erforderlich

Aufgabenstatus: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error oder Task not found.

## Beispiele

### Eingaben
    
    
    {
      "input_video": "https://your-host.example/clip.mp4",
      "upscale_factor": 2,
      "creativity": 1
    }
    

### Ausgaben
    
    
    {
      "id": "0a1b2c3d-...",
      "status": "Ready",
      "result": {
        "sample": "https://.../upscaled.mp4"
      }
    }
    

`result.sample` ist normalerweise eine von Comfy gehostete signierte URL, die ab ihrer Erstellung bis zu 24 Stunden gültig ist. Eine erneute Wiedergabe kann eine ältere URL zurückgeben, und ein Asset, das nicht erneut gehostet werden konnte, behält seine Anbieter-URL mit kürzerer Lebensdauer. Laden Sie die MP4-Datei zeitnah herunter, statt den Link zu speichern.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/black-forest-labs/flux-video-upscale/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/black-forest-labs/flux-video-upscale/code)

[FLUX Pro 1.0 Fill](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-pro-1-0-fill/code)[Video Edit V1](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/video-edit-v1/code)
