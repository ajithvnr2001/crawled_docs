---
url: https://docs.comfy.org/de/development/comfy-router/models/pika/pika-music/code/
title: Pika Music mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:15.258758+00:00
---

# Pika Music mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/pika/pika-music/code/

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



Pika

# Pika Music mit Comfy Router verwenden

Seite kopierenSeite kopieren

pika/pika-music über Comfy Router aufrufen: Endpunkt, Anfrageformat und die zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `pika/pika-music`, bereitgestellt durch Comfy Router von Pika. **Eingabe:** Text, Audio · **Ausgabe:** Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `pika/pika-music` **Endpunkt:** `POST https://api.comfy.org/v2/models/pika/pika-music`

  * Auf das Ergebnis warten

  * In die Warteschlange geben und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "pika/pika-music",
            {
                "duration": 30,
                "mode": "text_to_music",
                "prompt": "warm lo-fi hip hop with soft piano and vinyl crackle",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("pika/pika-music", {
      duration: 30,
      mode: "text_to_music",
      prompt: "warm lo-fi hip hop with soft piano and vinyl crackle",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pika/pika-music \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 30, \"mode\": \"text_to_music\", \"prompt\": \"warm lo-fi hip hop with soft piano and vinyl crackle\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/pika/pika-music/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "pika/pika-music",
                {
                    "duration": 30,
                    "mode": "text_to_music",
                    "prompt": "warm lo-fi hip hop with soft piano and vinyl crackle",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("pika/pika-music", {
      duration: 30,
      mode: "text_to_music",
      prompt: "warm lo-fi hip hop with soft piano and vinyl crackle",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/pika/pika-music/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 30, \"mode\": \"text_to_music\", \"prompt\": \"warm lo-fi hip hop with soft piano and vinyl crackle\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei in jeder Antwort die genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pika/pika-music/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/pika/pika-music/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

clean_reference_audio

boolean

Standard:"false"

Bereinigen Sie das Referenzaudio vor der Verwendung.

duration

number

Standard:"30"

Länge der Musik in Sekunden, 10 bis 360.Bereich: `10` bis `360`

lyrics

string

Liedtext zum Singen.

mode

string

Standard:"\"text_to_music\""

Generierungsmodus: text_to_music, voice_conditioned_text_to_music oder music_cover.Mögliche Werte: `text_to_music`, `voice_conditioned_text_to_music`, `music_cover`

prompt

string

erforderlich

Beschreibung der Musik.

reference_audio

string

URL einer Stimmreferenz. `voice_consent_attested` muss auf true gesetzt sein.

rewrite_prompt

boolean

Standard:"false"

Erweitern Sie einen kurzen Prompt vor der Generierung mit einem Modell.

seed

integer

Standard:"-1"

Seed für reproduzierbare Ergebnisse, -1 bis 2147483647. -1 wählt einen zufälligen Seed.Bereich: `-1` bis `2147483647`

source_audio

string

URL des Quelllieds für `music_cover`.

voice_consent_attested

boolean

Standard:"false"

Bestätigt, dass der Aufrufer die Rechte besitzt, die Stimme in `reference_audio` zu klonen.

Generiert aus dem Schema, das Router unter `GET /v2/models/pika/pika-music/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

object

Wird bei einer `failed`-Aufgabe gesetzt.

error.code

string

Maschinenlesbarer Fehlercode, z. B. invalid_input, content_moderation oder provider_error.

error.message

string

Diagnosetext.

id

string

Job-ID, mit der der Status abgefragt wird.

model_id

string

Der Pika-Katalogeintrag, mit dem die Aufgabe ausgeführt wurde.

output

object

Die Medien der abgeschlossenen Aufgabe; wird gesetzt, wenn `status` `completed` ist.

output.audio

object

Eine generierte Mediendatei.

output.audio.content_type

string

MIME-Typ der Datei.

output.audio.url

string

URL zum Herunterladen der generierten Datei.

output.media_type

string

Gibt an, welches Feld die Datei enthält: video oder audio.

output.video

object

Eine generierte Mediendatei.

output.video.content_type

string

MIME-Typ der Datei.

output.video.url

string

URL zum Herunterladen der generierten Datei.

status

string

Job-Status: queued, running, completed oder failed.

usage

object

Von Pika für die Aufgabe gemeldete Einheiten.

## Beispiele

### Eingaben
    
    
    {
      "duration": 30,
      "mode": "text_to_music",
      "prompt": "warm lo-fi hip hop with soft piano and vinyl crackle"
    }
    

### Ausgaben
    
    
    {
      "id": "media_2d8e4b71-9c05-4f3a-b6d2-81e7a5c09f44",
      "output": {
        "audio": {
          "content_type": "audio/mpeg",
          "url": "https://example.invalid/pika/audio.mp3"
        },
        "media_type": "audio"
      },
      "status": "completed"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/pika/pika-music/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/pika/pika-music/code)

[Pika H3 Flex Text To Video](https://docs.comfy.org/de/development/comfy-router/models/pika/pika-h3-flex-text-to-video/code)[Pika Soundtrack](https://docs.comfy.org/de/development/comfy-router/models/pika/pika-soundtrack/code)
