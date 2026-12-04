---
url: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/video-edit-v1/code/
title: Video Edit V1 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:58.783403+00:00
---

# Video Edit V1 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/video-edit-v1/code/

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

# Video Edit V1 mit Comfy Router verwenden

Seite kopierenSeite kopieren

bfl/video-edit-v1 über Comfy Router aufrufen: Endpunkt, Anfrageform und Antwort des Routers.

Seite kopierenSeite kopieren

API-Referenz für `bfl/video-edit-v1`, bereitgestellt von Comfy Router von Black Forest Labs. **Eingabe:** Video, Text · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `bfl/video-edit-v1` **Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/video-edit-v1`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "bfl/video-edit-v1",
            {
                "prompt": "Remove the orange bucket.",
                "video": "https://example.com/clip.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("bfl/video-edit-v1", {
      prompt: "Remove the orange bucket.",
      video: "https://example.com/clip.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/video-edit-v1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Remove the orange bucket.\", \"video\": \"https://example.com/clip.mp4\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/video-edit-v1/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bfl/video-edit-v1",
                {
                    "prompt": "Remove the orange bucket.",
                    "video": "https://example.com/clip.mp4",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("bfl/video-edit-v1", {
      prompt: "Remove the orange bucket.",
      video: "https://example.com/clip.mp4",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bfl/video-edit-v1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Remove the orange bucket.\", \"video\": \"https://example.com/clip.mp4\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/video-edit-v1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/bfl/video-edit-v1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

prompt

string

erforderlich

Bearbeitungsanweisung. Benennt die Objekte, die Szenerie, den Stil, den Bildschirmtext oder den Dialog, die geändert werden sollen; alles, was nicht benannt wird, bleibt erhalten.

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderation von Eingabe und Ausgabe, wobei `0` am strengsten ist.Bereich: `0` bis `4`

video

string

erforderlich

Das zu bearbeitende Video, entweder eine HTTP(S)-URL oder ein base64-kodiertes MP4. Höchstens 15 Sekunden Quellmaterial und 50 MiB, wobei jede Seite mindestens 160 Pixel groß sein muss; Quellen über 720p werden auf 720p herunterskaliert.

Generiert aus dem Schema, das Router unter `GET /v2/models/bfl/video-edit-v1/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cost

number

Vom Anbieter gemeldete Kosten in Credits, befüllt, sobald die Aufgabe Ready ist.Format: `float`

id

string

erforderlich

BFL-Aufgabenkennung.

progress

number

Optionaler Fortschritt der Generierung, gemeldet von BFL.Bereich: `0` bis `1`Format: `float`

result

object

erforderlich

Die abgeschlossene Generierung. Hier nicht nullable: Der `required`-Eintrag dieser Komponente ist die Zusage, dass ein `200` das Ergebnis enthält, und ein nullable `result` würde dies auf eine Prüfung der Schlüsselpräsenz reduzieren.

result.cost

number

Vom Anbieter gemeldete Kosten der Generierung. Das ist BFLs Zahl, nicht die Abbuchung von Comfy.Format: `double`

result.duration

number

Vom Anbieter gemeldete Dauer der Generierung in Sekunden.Format: `double`

result.end_time

number

Vom Anbieter gemeldeter Abschlusszeitpunkt der Generierung in Sekunden seit der Unix-Epoche. `double` aus demselben Grund wie bei `start_time`.Format: `double`

result.prompt

string

Der Prompt, den die Generierung tatsächlich ausgeführt hat, nach einem eventuellen Prompt-Upsampling.

result.sample

string (uri)

Signierte URL für das generierte Asset. Router hostet das Asset erneut auf dem Comfy-Speicher und schreibt dieses Feld um, daher ist es normalerweise eine von Comfy gehostete URL, die bis zu 24 Stunden gültig ist: beim Ausstellen für 24 Stunden signiert und aus einem 23-Stunden-Memo wiedergegeben, sodass eine spätere Abfrage eine URL mit nur noch einer Stunde Restlaufzeit zurückgeben kann; ein Leaf, dessen erneutes Hosten nicht durchgeführt werden konnte, behält stattdessen BFLs eigene kurzlebige Auslieferungs-URL, etwa zwei Stunden für Video und etwa zehn Minuten für Bilder. In jedem Fall läuft der Link ab, daher sollten Sie das Asset herunterladen, anstatt die URL zu speichern.Format: `uri`

result.seed

integer

Der Seed, den die Generierung verwendet hat, ob vorgegeben oder vom Anbieter gewählt. Als `int64` deklariert, weil BFL Seeds über 2^31 zurückgibt (z. B. 2784347701), die ein unformatiertes `integer` in vielen SDK-Generatoren als 32-Bit-Feld erzeugt.Format: `int64`

result.start_time

number

Vom Anbieter gemeldeter Startzeitpunkt der Generierung in Sekunden seit der Unix-Epoche. `double`, nicht `float`: Der float32-Abstand nahe einem heutigen Epochenwert beträgt ~128 Sekunden, wodurch die gesamte Spanne einer Generierung auf einen einzigen dekodierten Wert zusammenfällt.Format: `double`

status

string

erforderlich

Aufgabenstatus: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error oder Task not found.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "Remove the orange bucket.",
      "video": "https://example.com/clip.mp4"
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

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/black-forest-labs/video-edit-v1/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/black-forest-labs/video-edit-v1/code)

[FLUX Video Upscale](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-video-upscale/code)[VTO V1](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/vto-v1/code)
