---
url: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-image/code/
title: FLUX 3 Image mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:58.099535+00:00
---

# FLUX 3 Image mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-image/code/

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

# FLUX 3 Image mit Comfy Router verwenden

Seite kopierenSeite kopieren

bfl/flux-3-image über Comfy Router aufrufen: Endpoint, Aufbau der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `bfl/flux-3-image`, bereitgestellt von Comfy Router von Black Forest Labs. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `bfl/flux-3-image` **Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/flux-3-image`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "bfl/flux-3-image",
            {
                "aspect_ratio": "16:9",
                "prompt": "A mountain landscape at sunset",
                "resolution": "1k",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("bfl/flux-3-image", {
      aspect_ratio: "16:9",
      prompt: "A mountain landscape at sunset",
      resolution: "1k",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-3-image \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"prompt\": \"A mountain landscape at sunset\", \"resolution\": \"1k\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/flux-3-image/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "bfl/flux-3-image",
                {
                    "aspect_ratio": "16:9",
                    "prompt": "A mountain landscape at sunset",
                    "resolution": "1k",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen (Polling), bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("bfl/flux-3-image", {
      aspect_ratio: "16:9",
      prompt: "A mountain landscape at sunset",
      resolution: "1k",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen (Polling), bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bfl/flux-3-image/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"prompt\": \"A mountain landscape at sunset\", \"resolution\": \"1k\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-3-image/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/bfl/flux-3-image/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"auto\""

Seitenverhältnis der Ausgabe: auto, 21:9, 2:1, 16:9, 3:2, 7:5, 4:3, 5:4, 1:1, 4:5, 3:4, 5:7, 2:3, 9:16, 1:2 oder 9:21. auto folgt dem ersten Referenzbild, wenn eines vorhanden ist.

grounding

boolean

Standard:"true"

Lassen Sie das Modell den Prompt mit Websuche und Bildsuche recherchieren, bevor es generiert. Setzen Sie false, um beides zu deaktivieren.

images

string | string[]

Ein bis zehn Referenzbilder, die der Prompt bearbeitet oder aus denen er schöpft, jeweils eine http(s)-URL oder ein base64-String. Ein einzelner String wird als Liste mit einem Element behandelt. Jedes Bild muss mindestens 256x256 Pixel und höchstens 16 Megapixel groß sein, mit einer base64-Nutzlast von höchstens 20 MB; Eingänge werden auf den nächstgelegenen Auflösungs-Bin angepasst, bis zu 2k.

prompt

string

erforderlich

Textbeschreibung des zu generierenden Bildes oder der Bearbeitung, die auf die Referenzbilder angewendet werden soll.

resolution

string

Standard:"\"1k\""

Auflösungsklasse der Ausgabe: 768sq, 1k, 1.5k, 2k oder 4k.

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderation von Eingabe und Ausgabe, wobei 0 am strengsten ist.Bereich: `0` bis `4`

version

string

Standard:"\"latest\""

Version des Endpunkts. latest liefert das aktuelle Release; datierte, pinnbare Release-Tags werden ergänzt, sobald sie veröffentlicht werden.

Generiert aus dem Schema, das Router unter `GET /v2/models/bfl/flux-3-image/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cost

number

Vom Anbieter gemeldete Kosten in Credits, gefüllt, sobald die Aufgabe bereit ist.Format: `float`

id

string

erforderlich

BFL-Aufgabenkennung.

progress

number

Optionaler, von BFL gemeldeter Generierungsfortschritt.Bereich: `0` bis `1`Format: `float`

result

object

erforderlich

Die abgeschlossene Generierung. Hier nicht nullable: Der `required`-Eintrag dieser Komponente ist ein Versprechen, dass ein `200` das Ergebnis enthält, und ein nullable `result` würde dies auf eine Prüfung der Schlüsselpräsenz reduzieren.

result.cost

number

Vom Anbieter gemeldete Kosten der Generierung. Dies ist BFLs Zahl, nicht die Abbuchung von Comfy.Format: `double`

result.duration

number

Vom Anbieter gemeldete Dauer der Generierung in Sekunden.Format: `double`

result.end_time

number

Vom Anbieter gemeldeter Abschlusszeitpunkt der Generierung in Sekunden seit der Unix-Epoche. `double` aus demselben Grund wie `start_time`.Format: `double`

result.prompt

string

Der Prompt, den die Generierung tatsächlich ausgeführt hat, nach einem eventuellen Prompt-Upsampling.

result.sample

string (uri)

Signierte URL für das generierte Asset. Router hostet das Asset auf den Comfy-Speicher um und schreibt dieses Feld neu, daher ist es normalerweise eine von Comfy gehostete URL, die bis zu 24 Stunden gültig ist: beim Ausstellen für 24 Stunden signiert und aus einem 23-Stunden-Memo wiedergegeben, sodass eine spätere Abfrage eine URL mit nur noch einer Stunde Restlaufzeit zurückgeben kann. Ein Leaf, dessen Um-Hosting nicht durchgeführt werden konnte, behält stattdessen BFLs eigene kurzlebige Auslieferungs-URL: etwa zwei Stunden für Video, etwa zehn Minuten für Bilder. So oder so läuft der Link ab; laden Sie das Asset daher herunter, statt die URL zu speichern.Format: `uri`

result.seed

integer

Der Seed, den die Generierung verwendet hat, ob vorgegeben oder vom Anbieter gewählt. Als `int64` deklariert, weil BFL Seeds über 2^31 zurückgibt (z. B. 2784347701), die ein unformatiertes `integer` in vielen SDK-Generatoren als 32-Bit-Feld erzeugt.Format: `int64`

result.start_time

number

Vom Anbieter gemeldeter Startzeitpunkt der Generierung in Sekunden seit der Unix-Epoche. `double`, nicht `float`: Der float32-Abstand nahe einem heutigen Epochenwert beträgt rund 128 Sekunden, was die gesamte Spanne einer Generierung auf einen einzigen dekodierten Wert zusammenfallen lässt.Format: `double`

status

string

erforderlich

Aufgabenstatus: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error oder Task not found.

## Beispiele

### Eingaben
    
    
    {
      "aspect_ratio": "16:9",
      "prompt": "A mountain landscape at sunset",
      "resolution": "1k"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/black-forest-labs/flux-3-image/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/black-forest-labs/flux-3-image/code)

[FLUX 3.1 Image](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-1-image/code)[FLUX 3 Video](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-video/code)
