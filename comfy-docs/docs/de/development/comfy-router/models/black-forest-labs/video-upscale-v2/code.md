---
url: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/video-upscale-v2/code/
title: Video Upscale V2 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:05.183131+00:00
---

# Video Upscale V2 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/video-upscale-v2/code/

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

# Video Upscale V2 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie bfl/video-upscale-v2 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `bfl/video-upscale-v2`, bereitgestellt über Comfy Router von Black Forest Labs. **Eingabe:** Video · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `bfl/video-upscale-v2` **Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/video-upscale-v2`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "bfl/video-upscale-v2",
            {
                "creativity": 1,
                "input_video": "https://example.com/clip.mp4",
                "upscale_factor": 2,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("bfl/video-upscale-v2", {
      creativity: 1,
      input_video: "https://example.com/clip.mp4",
      upscale_factor: 2,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/video-upscale-v2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"creativity\": 1, \"input_video\": \"https://example.com/clip.mp4\", \"upscale_factor\": 2}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/video-upscale-v2/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "bfl/video-upscale-v2",
                {
                    "creativity": 1,
                    "input_video": "https://example.com/clip.mp4",
                    "upscale_factor": 2,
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
    const handle = await comfy.models.submit("bfl/video-upscale-v2", {
      creativity: 1,
      input_video: "https://example.com/clip.mp4",
      upscale_factor: 2,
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
    curl https://api.comfy.org/v2/models/bfl/video-upscale-v2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"creativity\": 1, \"input_video\": \"https://example.com/clip.mp4\", \"upscale_factor\": 2}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/video-upscale-v2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/bfl/video-upscale-v2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

creativity

integer

Standard:"1"

Wählt den Modus und dessen Preis pro Megapixelsekunde der Ausgabe. 0 ist präzise, bewahrt die Quelle und kostet weniger; 1 ist kreativ und fügt Details hinzu, wobei Gesichter oder Produkte nicht strikt bewahrt werden.Bereich: `0` bis `1`

input_video

string

erforderlich

Video, das hochskaliert werden soll: entweder eine HTTP(S)-URL oder ein base64-kodiertes MP4 mit höchstens 50MB. Höchstens 2560x1440 (3.7 Megapixel) pro Frame; skalieren Sie eine größere Quelle vor dem Übermitteln herunter. Clips bis 60 Sekunden werden vollständig hochskaliert, ein etwas längerer Clip wird bei 60 Sekunden abgeschnitten, und ein deutlich längerer Clip wird abgelehnt. Die Ausgabe behält die Bildrate der Quelle bis 30 fps bei; bei einem schnelleren Clip bleibt nur jeder zweite Frame erhalten, sodass 60 fps mit 30 fps zurückgegeben werden.

prompt

string

Optionale Beschreibung des Clip-Inhalts in vollständigen Sätzen, die die Detailverbesserung steuert. Der kreative Modus ignoriert Phrasen mit drei oder weniger Wörtern sowie alles, was sich auf Ton bezieht. Leer lassen für ein neutrales Upscale.

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderation von Eingaben und Ausgaben, wobei 0 am strengsten ist. BFL dokumentiert ein Maximum von 4, sofern es für die Organisation keine höhere Stufe genehmigt hat.Bereich: `0` bis `…`

upscale_factor

number

Standard:"2"

Die Ausgabeskalierung relativ zur Auflösung der Quelle, 1 bis 5 im kreativen Modus und 1 bis 3 im präzisen Modus. 1 verfeinert den Clip in seiner eigenen Größe. Die Ausgabe behält das Seitenverhältnis der Quelle bei und ist auf 13.75 Megapixel pro Frame begrenzt (1 Megapixel entspricht 1,048,576 Pixeln), sodass eine für den angeforderten Faktor zu große Quelle um weniger skaliert wird. Es gibt keine Option für die Auflösung; um 2K (2560x1440) oder 4K (3840x2160) anzustreben, dividieren Sie die Zielhöhe durch die Quellhöhe. Eine 720p-Quelle erreicht 2K bei 2 und 4K bei 3; eine 480p-Quelle erreicht 4K bei 4.5, nur im kreativen Modus.Bereich: `1` bis `5`Format: `float`

Generiert aus dem Schema, das Router unter `GET /v2/models/bfl/video-upscale-v2/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cost

number

Die vom Anbieter gemeldeten Kosten in Credits, eingetragen, sobald die Aufgabe den Status „Bereit“ erreicht.Format: `float`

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

Die abgeschlossene Generierung. Hier nicht nullable: Der `required`-Eintrag dieser Komponente ist ein Versprechen, dass ein `200` das Ergebnis enthält, und ein nullable `result` würde dies auf eine Prüfung der Schlüsselpräsenz reduzieren.

result.cost

number

Die vom Anbieter gemeldeten Kosten der Generierung. Dies ist der Wert von BFL, nicht die Abbuchung von Comfy.Format: `double`

result.duration

number

Vom Anbieter gemeldete Generierungsdauer in Sekunden.Format: `double`

result.end_time

number

Vom Anbieter gemeldete Abschlusszeit der Generierung, in Sekunden seit der Unix-Epoche. `double` aus demselben Grund wie bei `start_time`.Format: `double`

result.prompt

string

Der Prompt, mit dem die Generierung tatsächlich ausgeführt wurde, nach einem eventuellen Prompt-Upsampling.

result.sample

string (uri)

Signierte URL für das generierte Asset. Der Router hostet das Asset erneut auf dem Comfy-Speicher und schreibt dieses Feld um. Daher ist es normalerweise eine von Comfy gehostete URL, die bis zu 24 Stunden gültig ist: Bei der Ausstellung wird sie für 24 Stunden signiert und aus einem 23-Stunden-Memo erneut ausgegeben, sodass eine spätere Abfrage eine URL zurückgeben kann, bei der nur noch eine Stunde verbleibt. Ein Leaf, dessen Re-Hosting nicht durchgeführt werden konnte, behält stattdessen BFLs eigene kurzlebige Auslieferungs-URL: etwa zwei Stunden für Video, etwa zehn Minuten für Bilder. In jedem Fall läuft der Link ab. Laden Sie das Asset daher herunter, statt die URL zu speichern.Format: `uri`

result.seed

integer

Der Seed, den die Generierung verwendet hat, egal ob übergeben oder vom Anbieter gewählt. Als `int64` deklariert, weil BFL Seeds oberhalb von 2^31 zurückgibt (z. B. 2784347701), die ein unformatiertes `integer` in vielen SDK-Generatoren als 32-Bit-Feld erzeugt.Format: `int64`

result.start_time

number

Vom Anbieter gemeldete Startzeit der Generierung, in Sekunden seit der Unix-Epoche. `double`, nicht `float`: Der float32-Abstand nahe einem heutigen Epochenwert beträgt ~128 Sekunden, wodurch die gesamte Zeitspanne einer Generierung auf einen einzigen dekodierten Wert zusammenfällt.Format: `double`

status

string

erforderlich

Task-Status: Ausstehend, Reasoning, Generierend, Bereit, Anfrage moderiert, Inhalt moderiert, Fehler oder Aufgabe nicht gefunden.

## Beispiele

### Eingaben
    
    
    {
      "creativity": 1,
      "input_video": "https://example.com/clip.mp4",
      "upscale_factor": 2
    }
    

### Ausgaben
    
    
    {
      "cost": null,
      "id": "b2e0c1a4-0f2f-4a55-9f2e-2f9a1c0d4e77",
      "progress": null,
      "result": {
        "cost": null,
        "duration": 3.4,
        "end_time": 1767225603.4,
        "prompt": "A watercolor painting of a lighthouse at dawn, soft light on the water",
        "sample": "https://example.invalid/bfl/flux-pro-1.1/sample.png",
        "seed": 2784347701,
        "start_time": 1767225600
      },
      "status": "Ready"
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 29. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/black-forest-labs/video-upscale-v2/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/black-forest-labs/video-upscale-v2/code)

[Video Edit V1](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/video-edit-v1/code)[VTO V1](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/vto-v1/code)
