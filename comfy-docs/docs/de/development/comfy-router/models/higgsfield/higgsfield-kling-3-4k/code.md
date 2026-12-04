---
url: https://docs.comfy.org/de/development/comfy-router/models/higgsfield/higgsfield-kling-3-4k/code/
title: Higgsfield Kling 3.4k mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:07.162949+00:00
---

# Higgsfield Kling 3.4k mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/higgsfield/higgsfield-kling-3-4k/code/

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



Higgsfield

# Higgsfield Kling 3.4k mit Comfy Router verwenden

Seite kopierenSeite kopieren

higgsfield/higgsfield-kling-3-4k über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `higgsfield/higgsfield-kling-3-4k`, bereitgestellt von Comfy Router aus Higgsfield. **Eingabe:** Text · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `higgsfield/higgsfield-kling-3-4k` **Endpunkt:** `POST https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-4k`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "higgsfield/higgsfield-kling-3-4k",
            {
                "aspect_ratio": "16:9",
                "cfg_scale": 0.5,
                "duration": 5,
                "prompt": "A cinematic glass pavilion in a misty pine forest at sunrise",
                "sound": "on",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("higgsfield/higgsfield-kling-3-4k", {
      aspect_ratio: "16:9",
      cfg_scale: 0.5,
      duration: 5,
      prompt: "A cinematic glass pavilion in a misty pine forest at sunrise",
      sound: "on",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-4k \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"cfg_scale\": 0.5, \"duration\": 5, \"prompt\": \"A cinematic glass pavilion in a misty pine forest at sunrise\", \"sound\": \"on\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-4k/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgerufen, sobald es bereit ist, von diesem Prozess oder einem anderen aus. [Zustellung aus der Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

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
                "higgsfield/higgsfield-kling-3-4k",
                {
                    "aspect_ratio": "16:9",
                    "cfg_scale": 0.5,
                    "duration": 5,
                    "prompt": "A cinematic glass pavilion in a misty pine forest at sunrise",
                    "sound": "on",
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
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
    const handle = await comfy.models.submit("higgsfield/higgsfield-kling-3-4k", {
      aspect_ratio: "16:9",
      cfg_scale: 0.5,
      duration: 5,
      prompt: "A cinematic glass pavilion in a misty pine forest at sunrise",
      sound: "on",
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-4k/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"cfg_scale\": 0.5, \"duration\": 5, \"prompt\": \"A cinematic glass pavilion in a misty pine forest at sunrise\", \"sound\": \"on\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-4k/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/higgsfield/higgsfield-kling-3-4k/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"16:9\""

Seitenverhältnis der Ausgabe.Mögliche Werte: `16:9`, `9:16`, `1:1`

cfg_scale

number

Standard:"0.5"

Wie stark die Generierung dem Prompt folgt. Higgsfield dokumentiert 0-1 in Schritten von 0.01, hier wird jedoch nur die Grenze 0-1 deklariert: Ein `multipleOf: 0.01` würde in binärer Gleitkommaarithmetik ausgewertet und gewöhnliche Werte wie 0.3 zurückweisen, daher wird ein feiner aufgelöster Wert AKZEPTIERT und weitergeleitet statt zurückgewiesen, genauso wie `prompt` seine nicht deklarierte Längenobergrenze mit einem Hinweis versieht.Bereich: `0` bis `1`

duration

integer

Standard:"5"

Dauer der Ausgabe in Sekunden. Unterstützter Bereich: 3-15.Bereich: `3` bis `15`

elements

string[]

Wiederverwendbare Kling-Element-IDs für die Konsistenz des Motivs über mehrere Generierungen hinweg.

multi_prompt

object[]

Geordnete Shot-Definitionen, die verwendet werden, wenn `multi_shots` true ist. 1-6 Shots; die Dauer pro Shot wird durch die Gesamtdauer der jeweiligen Aufgabe begrenzt, was sich hier nicht ausdrücken lässt.

multi_prompt[].duration

integer

Dauer dieses Shots in Sekunden, 1-15. Die Summe über alle Shots darf die Gesamtdauer der Aufgabe nicht überschreiten, was JSON Schema nicht ausdrücken kann; Higgsfield erzwingt es.Bereich: `1` bis `15`

multi_prompt[].prompt

string

Prompt für diesen Shot. Higgsfield dokumentiert eine Obergrenze von 512 Zeichen.

multi_shots

boolean

Standard:"false"

Eine Multi-Shot-Sequenz aktivieren. Wenn true, enthält `multi_prompt` die Definitionen pro Shot.

prompt

string

Prompt zur Beschreibung der gewünschten Ausgabe. Higgsfield dokumentiert, dass Kling nur die ersten 2.500 Zeichen verwendet und danach abschneidet, daher wird kein maxLength deklariert: Ein längerer Inhalt wird akzeptiert, nicht zurückgewiesen.

sound

string

Standard:"\"on\""

Generierten Ton aktivieren oder deaktivieren.Mögliche Werte: `on`, `off`

Generiert aus dem Schema, das Router unter `GET /v2/models/higgsfield/higgsfield-kling-3-4k/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cancel_url

string

Absolute URL zum Abbrechen einer Anfrage, bevor die Verarbeitung beginnt.

error

string

Fehlerdetails, gesetzt, wenn `status` `failed` ist.

request_id

string

erforderlich

Stabile Kennung, die für Polling, Abbruch und Support verwendet wird.

status

string

erforderlich

Aktueller Status der Anfrage.Mögliche Werte: `queued`, `in_progress`, `nsfw`, `failed`, `completed`, `canceled`

status_url

string

Absolute URL zum Polling, bis die Anfrage einen Endzustand erreicht.

video

object

Eine Medienausgabe von Higgsfield.

video.url

string

erforderlich

URL zum Herunterladen der generierten Medien.

## Beispiele

### Eingaben
    
    
    {
      "aspect_ratio": "16:9",
      "cfg_scale": 0.5,
      "duration": 5,
      "prompt": "A cinematic glass pavilion in a misty pine forest at sunrise",
      "sound": "on"
    }
    

### Ausgaben
    
    
    {
      "cancel_url": "https://api.higgsfield.ai/requests/4b1f8ac2-0d35-4f2e-9c77-1e5a6b0c93d4/cancel",
      "request_id": "4b1f8ac2-0d35-4f2e-9c77-1e5a6b0c93d4",
      "status": "completed",
      "status_url": "https://api.higgsfield.ai/requests/4b1f8ac2-0d35-4f2e-9c77-1e5a6b0c93d4/status",
      "video": {
        "url": "https://example.invalid/higgsfield/higgsfield-kling-3-4k/generated.mp4"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/higgsfield/higgsfield-kling-3-4k/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/higgsfield/higgsfield-kling-3-4k/code)

[Higgsfield Genjutsu Motion Transfer V1.0](https://docs.comfy.org/de/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code)[Higgsfield Kling 3 Pro](https://docs.comfy.org/de/development/comfy-router/models/higgsfield/higgsfield-kling-3-pro/code)
