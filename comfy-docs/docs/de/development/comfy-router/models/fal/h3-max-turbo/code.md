---
url: https://docs.comfy.org/de/development/comfy-router/models/fal/h3-max-turbo/code/
title: H3 Max Turbo mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:04.152738+00:00
---

# H3 Max Turbo mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/fal/h3-max-turbo/code/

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



fal

# H3 Max Turbo mit Comfy Router verwenden

Seite kopierenSeite kopieren

fal/h3-max-turbo über Comfy Router aufrufen: Endpoint, Form der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `fal/h3-max-turbo`, bereitgestellt von Comfy Router aus fal. **Eingabe:** Text, Bild, Video, Audio · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `fal/h3-max-turbo` **Endpunkt:** `POST https://api.comfy.org/v2/models/fal/h3-max-turbo`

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
            "fal/h3-max-turbo",
            {
                "duration": 5,
                "prompt": "a red fox running through a snowy forest",
                "prompt_expansion_mode": "balanced",
                "resolution": "480P",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("fal/h3-max-turbo", {
      duration: 5,
      prompt: "a red fox running through a snowy forest",
      prompt_expansion_mode: "balanced",
      resolution: "480P",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/fal/h3-max-turbo \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"prompt\": \"a red fox running through a snowy forest\", \"prompt_expansion_mode\": \"balanced\", \"resolution\": \"480P\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/fal/h3-max-turbo/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "fal/h3-max-turbo",
                {
                    "duration": 5,
                    "prompt": "a red fox running through a snowy forest",
                    "prompt_expansion_mode": "balanced",
                    "resolution": "480P",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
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
    const handle = await comfy.models.submit("fal/h3-max-turbo", {
      duration: 5,
      prompt: "a red fox running through a snowy forest",
      prompt_expansion_mode: "balanced",
      resolution: "480P",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/fal/h3-max-turbo/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 5, \"prompt\": \"a red fox running through a snowy forest\", \"prompt_expansion_mode\": \"balanced\", \"resolution\": \"480P\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/fal/h3-max-turbo/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/fal/h3-max-turbo/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"16:9\""

Seitenverhältnis: 21:9, 16:9, 4:3, 1:1, 3:4 oder 9:16.

duration

integer

Standard:"5"

Dauer des generierten Videos in Sekunden.

enable_safety_checker

boolean

Standard:"true"

Aktiviert die Sicherheitsprüfung.

prompt

string

erforderlich

Text-Prompt für die Videogenerierung.

prompt_expansion_mode

string

erforderlich

Wie viel Aufwand in das Umschreiben des Prompts vor der Generierung fließt: balanced oder quality.

resolution

string

Standard:"\"768P\""

Auflösung des generierten Videos: 480P oder 768P.

seed

integer

Zufälliger Seed. Wird er weggelassen, wird ein zufälliger Seed ausgewählt.

sync_mode

boolean

Gibt das generierte Video als Base64 statt als CDN-URL zurück.

Generiert aus dem Schema, das der Router unter `GET /v2/models/fal/h3-max-turbo/openapi.json` bereitstellt: dasselbe Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

expanded_prompt

string

Der Prompt nach der Erweiterung, so wie er an das Modell gesendet wurde.

timings

object

Aufschlüsselung der End-to-End-Zeitmessung (Sekunden).

video

object

erforderlich

Die generierte Videodatei.

video.content_type

string

MIME-Typ der Videodatei.

video.file_name

string

Name der Videodatei.

video.file_size

integer

Größe der Videodatei in Bytes.

video.url

string

URL des generierten Videos.

## Beispiele

### Eingaben
    
    
    {
      "duration": 5,
      "prompt": "a red fox running through a snowy forest",
      "prompt_expansion_mode": "balanced",
      "resolution": "480P"
    }
    

### Ausgaben
    
    
    {
      "expanded_prompt": "a single red maple leaf falling onto still water, cinematic, 4k",
      "timings": {
        "inference": 42.5
      },
      "video": {
        "content_type": "video/mp4",
        "file_name": "output.mp4",
        "file_size": 4194304,
        "url": "https://example.invalid/fal/minimax/h3-max/output.mp4"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/fal/h3-max-turbo/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/fal/h3-max-turbo/code)

[FLUX 3 Max](https://docs.comfy.org/de/development/comfy-router/models/fal/flux-3-max/code)[H3 Max](https://docs.comfy.org/de/development/comfy-router/models/fal/h3-max/code)
