---
url: https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2-pro-reference/code/
title: P Video 2 Pro Reference mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:15.442758+00:00
---

# P Video 2 Pro Reference mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2-pro-reference/code/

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



Pruna

# P Video 2 Pro Reference mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie pruna/p-video-2-pro-reference über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `pruna/p-video-2-pro-reference`, bereitgestellt von Comfy Router von Pruna. **Eingabe:** Text, Bild, Video, Audio · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `pruna/p-video-2-pro-reference` **Endpunkt:** `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "pruna/p-video-2-pro-reference",
            {
                "input": {
                    "duration": 5,
                    "image": ["https://example.com/woman.png"],
                    "mode": "speed",
                    "prompt": "The woman from the image walks through the market.",
                    "resolution": "768p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("pruna/p-video-2-pro-reference", {
      input: {
        duration: 5,
        image: ["https://example.com/woman.png"],
        mode: "speed",
        prompt: "The woman from the image walks through the market.",
        resolution: "768p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"duration\":5,\"image\":[\"https://example.com/woman.png\"],\"mode\":\"speed\",\"prompt\":\"The woman from the image walks through the market.\",\"resolution\":\"768p\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder einem anderen. Die [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "pruna/p-video-2-pro-reference",
                {
                    "input": {
                        "duration": 5,
                        "image": ["https://example.com/woman.png"],
                        "mode": "speed",
                        "prompt": "The woman from the image walks through the market.",
                        "resolution": "768p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Nutzlast des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("pruna/p-video-2-pro-reference", {
      input: {
        duration: 5,
        image: ["https://example.com/woman.png"],
        mode: "speed",
        prompt: "The woman from the image walks through the market.",
        resolution: "768p",
      },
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
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"duration\":5,\"image\":[\"https://example.com/woman.png\"],\"mode\":\"speed\",\"prompt\":\"The woman from the image walks through the market.\",\"resolution\":\"768p\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-reference/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

Parameter für P-Video-2-Pro Reference. Die Aufgabe wird pro Sekunde des zurückgegebenen Videos abgerechnet, gemessen an der zurückgegebenen Datei und auf eine ganze Sekunde abgerundet, zum Satz für `resolution` und `mode`. Jede Referenz wird ebenfalls abgerechnet: jedes Bild (`first_frame_image` und `last_frame_image` eingeschlossen) einmal, und jeder Video- und Audioclip pro Sekunde seiner tatsächlichen Länge, höchstens `duration` \+ 0.5 Sekunden pro Clip. Video- und Audio-Referenzen müssen öffentlich lesbare http(s)-URLs sein, da ihre Längen gelesen werden, bevor die Aufgabe gesendet wird. Der Sicherheitsfilter ist immer aktiv; ein Wert für `enable_safety_filter` in der Anfrage wird ignoriert.

input.aspect_ratio

string

Standard:"\"16:9\""

adaptive, 16:9, 9:16, 4:3, 3:4, 3:2, 2:3 oder 1:1.

input.audio

string[]

Referenz-Audio-URIs. Höchstens 3, insgesamt 15 Sekunden.

input.duration

integer

Standard:"5"

Ausgabelänge in Sekunden.Bereich: `5` bis `15`

input.first_frame_image

string

URI des Startbilds. Wird als Referenzbild abgerechnet.

input.image

string[]

Referenzbild-URIs. Höchstens 9, erstes und letztes Bild eingeschlossen.

input.keep_audio

boolean

Standard:"false"

Verwendet die eine `audio`-Referenz als Tonspur des Videos. Erfordert genau eine Audio-Referenz, die weiterhin abgerechnet wird.

input.last_frame_image

string

URI des Endbilds. Wird als Referenzbild abgerechnet.

input.mode

string

Standard:"\"speed\""

`speed` oder `cost`. Der Modus legt die Sätze fest.

input.prompt

string

erforderlich

Text-Prompt. Zusätzlich ist mindestens eine Bild- oder Video-Referenz erforderlich.

input.prompt_upsampler

string

Standard:"\"turbo\""

turbo, max oder off.

input.resolution

string

Standard:"\"768p\""

Ausgabeauflösung: 480p, 768p, 1080p, 2k oder 4k. 1080p, 2k und 4k skalieren das 768p-Video hoch.

input.seed

integer

Seed für eine reproduzierbare Generierung.

input.video

string[]

Referenzvideo-URIs. Höchstens 3, je 2 bis 15 Sekunden, insgesamt 15 Sekunden.

Generiert aus dem Schema, das Router unter `GET /v2/models/pruna/p-video-2-pro-reference/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

string

Fehlermeldung. Vorhanden, wenn der Status failed ist.

generation_url

string

URL des fertigen Videos. Vorhanden, wenn der Status succeeded ist.

message

string

Für Menschen lesbare Fortschrittsmeldung.

moderation

object

Urteil der Sicherheitsprüfung von Pruna. Vorhanden bei einem failed-Status, wenn die Inhaltsmoderation die Vorhersage blockiert hat.

moderation.blocked

boolean

Ob die Sicherheitsprüfung die Vorhersage blockiert hat.

moderation.can_disable

boolean

Ob der Block von einem Sicherheitsfilter stammt, den die Anfrage deaktivieren könnte.

moderation.categories

string[]

Inhaltsrichtlinien-Kategorien, die den Block ausgelöst haben, zum Beispiel sexual.

moderation.message

string

Für Menschen lesbare Zusammenfassung des Blocks.

moderation.phase

string

Was geprüft wurde: input (die übermittelte Anfrage) oder output (das generierte Video).

moderation.reason

string

Für Menschen lesbarer Grund für den Block.

status

string

Status der Vorhersage: starting, processing, succeeded, failed oder canceled.

## Beispiele

### Eingaben
    
    
    {
      "input": {
        "duration": 5,
        "image": [
          "https://example.com/woman.png"
        ],
        "mode": "speed",
        "prompt": "The woman from the image walks through the market.",
        "resolution": "768p"
      }
    }
    

### Ausgaben
    
    
    {
      "generation_url": "https://example.invalid/pruna/p-video-2/output.mp4",
      "status": "succeeded"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/pruna/p-video-2-pro-reference/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/pruna/p-video-2-pro-reference/code)

[P Video 2 Pro Avatar](https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2-pro-avatar/code)[P Video 2](https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2/code)
