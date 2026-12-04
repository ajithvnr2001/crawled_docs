---
url: https://docs.comfy.org/de/development/comfy-router/models/veed/clean-audio/code/
title: Clean Audio mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:22.896354+00:00
---

# Clean Audio mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/veed/clean-audio/code/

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



Veed

# Clean Audio mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie veed/clean-audio über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `veed/clean-audio`, bereitgestellt von Comfy Router von Veed. **Eingabe:** Audio · **Ausgabe:** Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `veed/clean-audio` **Endpunkt:** `POST https://api.comfy.org/v2/models/veed/clean-audio`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "veed/clean-audio",
            {
                "audio_url": "https://static-assets.veed.io/api-examples/clean-audio-input.m4a",
                "normalize_loudness": True,
                "output_format": "flac",
                "strength": 0.874,
                "target_lufs": -19,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("veed/clean-audio", {
      audio_url: "https://static-assets.veed.io/api-examples/clean-audio-input.m4a",
      normalize_loudness: true,
      output_format: "flac",
      strength: 0.874,
      target_lufs: -19,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/veed/clean-audio \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://static-assets.veed.io/api-examples/clean-audio-input.m4a\", \"normalize_loudness\": true, \"output_format\": \"flac\", \"strength\": 0.874, \"target_lufs\": -19}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/veed/clean-audio/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "veed/clean-audio",
                {
                    "audio_url": "https://static-assets.veed.io/api-examples/clean-audio-input.m4a",
                    "normalize_loudness": True,
                    "output_format": "flac",
                    "strength": 0.874,
                    "target_lufs": -19,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei die Retry-After-Zeit, die der Server nennt.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("veed/clean-audio", {
      audio_url: "https://static-assets.veed.io/api-examples/clean-audio-input.m4a",
      normalize_loudness: true,
      output_format: "flac",
      strength: 0.874,
      target_lufs: -19,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei die Retry-After-Zeit, die der Server nennt.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/veed/clean-audio/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://static-assets.veed.io/api-examples/clean-audio-input.m4a\", \"normalize_loudness\": true, \"output_format\": \"flac\", \"strength\": 0.874, \"target_lufs\": -19}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden warten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veed/clean-audio/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/veed/clean-audio/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

audio_url

string

erforderlich

Öffentliche http(s)-URL der zu bereinigenden Aufzeichnung, bis zu 30 Minuten.

normalize_loudness

boolean

Standard:"true"

Auf false setzen, um die Eingabelautstärke beizubehalten.

output_format

string

Standard:"\"flac\""

Ausgabecontainer: flac oder wav.

strength

number

Standard:"0.874"

Wie stark das Hintergrundrauschen unter der Sprache entfernt wird.Bereich: `0` bis `1`

target_lufs

number

Standard:"-19"

Ausgabelautstärke in LUFS. Wird ignoriert, wenn `normalize_loudness` false ist.Bereich: `-40` bis `-8`

Generiert aus dem Schema, das Router unter `GET /v2/models/veed/clean-audio/openapi.json` bereitstellt: dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

data

object

data.credits_charged

integer

Credits, die VEED für die Aufgabe berechnet hat. Vorhanden, sobald die Aufgabe den Status COMPLETED hat.

data.credits_estimated

integer

Credits, die VEED vor Ausführung der Aufgabe genannt hat. Nur in der Antwort auf das Absenden vorhanden.

data.error

object

Informationen zum Fehlschlag. Vorhanden, sobald die Aufgabe den Status FAILED hat.

data.error.code

string

Maschinenlesbarer Fehlercode.

data.error.details

object[]

data.error.message

string

Für Menschen lesbare Fehlermeldung.

data.job_id

string

Job-ID, mit der der Status abgefragt wird.

data.result

object

Die erzeugten Medien. Vorhanden, sobald die Aufgabe den Status COMPLETED hat. Video-Routen liefern `video`, Clean Audio liefert `audio` und Video Background Removal liefert `files`.

data.result.audio

object

data.result.audio.content_type

string

MIME-Typ der Datei.

data.result.audio.file_name

string

Name der Datei.

data.result.audio.file_size

integer

Größe der Datei in Bytes.Format: `int64`

data.result.audio.url

string

URL, von der die Datei heruntergeladen werden kann.

data.result.files

object[]

Ausgabe von Video Background Removal. Ein WebM mit Alpha für `vp9` oder das RGB-Video und eine Alpha-Matte für `h264`.

data.result.files[].content_type

string

MIME-Typ der Datei.

data.result.files[].file_name

string

Name der Datei.

data.result.files[].file_size

integer

Größe der Datei in Bytes.Format: `int64`

data.result.files[].url

string

URL, von der die Datei heruntergeladen werden kann.

data.result.video

object

data.result.video.content_type

string

MIME-Typ der Datei.

data.result.video.file_name

string

Name der Datei.

data.result.video.file_size

integer

Größe der Datei in Bytes.Format: `int64`

data.result.video.url

string

URL, von der die Datei heruntergeladen werden kann.

data.status

string

Status der Aufgabe: PROCESSING, COMPLETED, FAILED oder CANCELLED.

## Beispiele

### Eingaben
    
    
    {
      "audio_url": "https://static-assets.veed.io/api-examples/clean-audio-input.m4a",
      "normalize_loudness": true,
      "output_format": "flac",
      "strength": 0.874,
      "target_lufs": -19
    }
    

### Ausgaben
    
    
    {
      "data": {
        "credits_charged": 1,
        "job_id": "2e3f1c51-a71c-4dc2-9c8d-857c1920a64d",
        "result": {
          "audio": {
            "content_type": "audio/flac",
            "url": "https://example.invalid/veed/clean.flac"
          }
        },
        "status": "COMPLETED"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/veed/clean-audio/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/veed/clean-audio/code)

[Clean Audio Video](https://docs.comfy.org/de/development/comfy-router/models/veed/clean-audio-video/code)[Fabric 1.0](https://docs.comfy.org/de/development/comfy-router/models/veed/fabric-1-0/code)
