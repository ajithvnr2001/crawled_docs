---
url: https://docs.comfy.org/de/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code/
title: Seed Audio 1.5 261128 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:01.835557+00:00
---

# Seed Audio 1.5 261128 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code/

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



BytePlus

# Seed Audio 1.5 261128 mit Comfy Router verwenden

Seite kopierenSeite kopieren

byteplus/seed-audio-1-5-261128 über Comfy Router aufrufen: Endpunkt, Aufbau der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `byteplus/seed-audio-1-5-261128`, bereitgestellt von Comfy Router über BytePlus. **Eingabe:** Text, Bild, Audio, Video · **Ausgabe:** Audio + Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `byteplus/seed-audio-1-5-261128` **Endpunkt:** `POST https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128`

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
            "byteplus/seed-audio-1-5-261128",
            {
                "content": [
                    {
                        "text": "Read with a calm English voice: 'Hello from Comfy Router.'",
                        "type": "text",
                    },
                ],
                "output_format": "mp3",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("byteplus/seed-audio-1-5-261128", {
      content: [
        {
          text: "Read with a calm English voice: 'Hello from Comfy Router.'",
          type: "text",
        },
      ],
      output_format: "mp3",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"Read with a calm English voice: 'Hello from Comfy Router.'\",\"type\":\"text\"}], \"output_format\": \"mp3\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. Die [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) behandelt Status, Abbruch und Abholung im Detail.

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
                "byteplus/seed-audio-1-5-261128",
                {
                    "content": [
                        {
                            "text": "Read with a calm English voice: 'Hello from Comfy Router.'",
                            "type": "text",
                        },
                    ],
                    "output_format": "mp3",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Nutzlast des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("byteplus/seed-audio-1-5-261128", {
      content: [
        {
          text: "Read with a calm English voice: 'Hello from Comfy Router.'",
          type: "text",
        },
      ],
      output_format: "mp3",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"Read with a calm English voice: 'Hello from Comfy Router.'\",\"type\":\"text\"}], \"output_format\": \"mp3\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1-5-261128/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

audio_config

object

audio_config.loudness_rate

integer

Lautstärke. 100 ist 2x, -50 ist 0.5x. Standard 0.Bereich: `-50` bis `100`

audio_config.pitch_rate

integer

Tonhöhe. Standard 0.Bereich: `-12` bis `12`

audio_config.sample_rate

integer

8000, 16000, 24000, 32000, 44100 (Standard) oder 48000. ogg_opus unterstützt nur 48000.

audio_config.speech_rate

integer

Geschwindigkeit. 100 ist 2x, -50 ist 0.5x. Standard 0.Bereich: `-50` bis `100`

content

object[]

erforderlich

Die Eingaben. Die Rollen bestimmen den Modus. Text zu Audio: ein `text`-Element und 0 bis 6 `audio_url`-Elemente mit der Rolle `reference_audio`, um die Stimme festzulegen, oder ein `image_url`-Element mit der Rolle `reference_image` (ein Bild lässt sich nicht mit Audio oder Video kombinieren). Video-Dubbing: ein `text`-Element, ein `video_url` mit der Rolle `reference_video` und optionale `reference_audio`-Elemente. Video-Übersetzung: ein `video_url` mit der Rolle `dubbing_video` und kein Text. Stammtrennung: ein `text`-Element und ein `audio_url` mit der Rolle `separate_audio`. Rollen aus zwei Modi lassen sich nicht mischen.

content[].audio_url

object

content[].audio_url.url

string

erforderlich

Eine öffentliche http(s)-URL oder eine base64-Daten-URL nur für eine kleine Datei: Die gesamte Anfrage ist auf 64 MB begrenzt, senden Sie daher großes Audio und Video per URL. Referenzaudio ist wav oder mp3, 2 bis 30 Sekunden, höchstens 15 MB und über alle Clips hinweg höchstens 180 Sekunden. Audio zur Trennung ist 2 bis 360 Sekunden lang und höchstens 90 MB groß. Video ist mp4 oder mov, 4 bis 360 Sekunden, 480p bis 1080p, mit einer Audiospur. Ein Bild ist jpeg, png, webp, bmp, tiff, gif, heic oder heif, 300 bis 6000 px pro Seite, Seitenverhältnis 0.4 bis 2.5, unter 10 MB.

content[].image_url

object

content[].image_url.url

string

erforderlich

Eine öffentliche http(s)-URL oder eine base64-Daten-URL nur für eine kleine Datei: Die gesamte Anfrage ist auf 64 MB begrenzt, senden Sie daher großes Audio und Video per URL. Referenzaudio ist wav oder mp3, 2 bis 30 Sekunden, höchstens 15 MB und über alle Clips hinweg höchstens 180 Sekunden. Audio zur Trennung ist 2 bis 360 Sekunden lang und höchstens 90 MB groß. Video ist mp4 oder mov, 4 bis 360 Sekunden, 480p bis 1080p, mit einer Audiospur. Ein Bild ist jpeg, png, webp, bmp, tiff, gif, heic oder heif, 300 bis 6000 px pro Seite, Seitenverhältnis 0.4 bis 2.5, unter 10 MB.

content[].role

string

reference_audio, separate_audio, reference_video, dubbing_video oder reference_image.

content[].text

string

Der Prompt. Geben Sie die vollständigen zu sprechenden Zeilen, die Stimme, Emotion, das Tempo sowie etwaige Musik oder Soundeffekte an. Die Video-Übersetzung nimmt keinen Text auf.

content[].type

string

erforderlich

text, audio_url oder video_url.

content[].video_url

object

content[].video_url.url

string

erforderlich

Eine öffentliche http(s)-URL oder eine base64-Daten-URL nur für eine kleine Datei: Die gesamte Anfrage ist auf 64 MB begrenzt, senden Sie daher großes Audio und Video per URL. Referenzaudio ist wav oder mp3, 2 bis 30 Sekunden, höchstens 15 MB und über alle Clips hinweg höchstens 180 Sekunden. Audio zur Trennung ist 2 bis 360 Sekunden lang und höchstens 90 MB groß. Video ist mp4 oder mov, 4 bis 360 Sekunden, 480p bis 1080p, mit einer Audiospur. Ein Bild ist jpeg, png, webp, bmp, tiff, gif, heic oder heif, 300 bis 6000 px pro Seite, Seitenverhältnis 0.4 bis 2.5, unter 10 MB.

dubbing_config

object

Einstellungen für die Video-Übersetzung (Rolle dubbing_video).

dubbing_config.custom_subtitle

object

Eine SRT-Datei in der Zielsprache (UTF-8), aus der synchronisiert wird; die maschinelle Übersetzung entfällt. Jedes Segment ist höchstens 15 Sekunden lang. Nicht mit Glossaren kombinierbar.

dubbing_config.custom_subtitle.format

string

erforderlich

srt

dubbing_config.custom_subtitle.url

string

erforderlich

dubbing_config.dialogue_enhancement

string

off (Standard), low, medium oder high.

dubbing_config.glossaries

object[]

Feste Übersetzungen. Nicht mit custom_subtitle kombinierbar.

dubbing_config.glossaries[].source

string

erforderlich

dubbing_config.glossaries[].target

string

erforderlich

dubbing_config.source_language

string

zh oder en. Lassen Sie das Feld weg, um die Sprache zu erkennen.

dubbing_config.target_language

string

Für die Video-Übersetzung erforderlich. Eines von zh, en, ja, ko, de, fr, pt-BR, th, id, vi, ms, fil, it, ru, nl, pl, tr, sv, es-ES, es-MX, ar, pt-PT, fi, da, no, cs, hu, el, ro oder hi.

include

string[]

Zusätzliche Ausgaben der Video-Übersetzung: video_url, subtitles.srt, subtitles.jsonl, subtitles_source.srt und subtitles_source.jsonl.

model

string

Modellkennung. Unterstütztes Modell: seed-audio-1-5-261128. Ein direkter Aufruf von POST /proxy/byteplus/api/v3/contents/generations muss sie angeben. Comfy Router füllt sie aus dem Pfadsegment `{model}`.

output_format

string

Ausgabeformat für Audio: wav (Standard), mp3, pcm oder ogg_opus.

Generiert aus dem Schema, das Router unter `GET /v2/models/byteplus/seed-audio-1-5-261128/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

audio_config

object

audio_config.sample_rate

integer

content

object

content.audios

object[]

content.audios[].description

string

content.audios[].type

string

Bei der Stammtrennung die Art des Stems (speaker, sfx oder bgm).

content.audios[].url

string

Download-URL, 24 Stunden gültig.

content.subtitles

object[]

content.subtitles[].format

string

content.subtitles[].url

string

content.video_url

string

Das synchronisierte Video, wenn die Anfrage video_url enthielt.

created

integer

Format: `int64`

dubbing_config

object

id

string

model

string

output_format

string

subtitle

boolean

usage

object

usage.duration_ms

integer

BytePlus’ Nutzungsdauer in Millisekunden. Bei Text zu Audio kann sie länger sein als das zurückgegebene Audio. Comfy berechnet sie nicht.Format: `int64`

usage.final_duration_ms

integer

Länge des zurückgegebenen Audios in Millisekunden; bei der Stammtrennung die Länge der Eingabe multipliziert mit der Anzahl der Stems. Comfy berechnet diesen Wert.Format: `int64`

## Beispiele

### Eingaben
    
    
    {
      "content": [
        {
          "text": "Read with a calm English voice: 'Hello from Comfy Router.'",
          "type": "text"
        }
      ],
      "output_format": "mp3"
    }
    

### Ausgaben
    
    
    {
      "content": {
        "audios": [
          {
            "url": "https://example.invalid/byteplus/seed-audio-1-5/generated.mp3"
          }
        ]
      },
      "created": 1795664082,
      "id": "0217956640827568823a6d9d4020aa2a",
      "model": "seed-audio-1-5-261128",
      "output_format": "mp3",
      "usage": {
        "duration_ms": 2000,
        "final_duration_ms": 1910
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/byteplus/seed-audio-1-5-261128/code)

[Seed Audio 1.0](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seed-audio-1-0/code)[Seedance 1.0 Pro 250528](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seedance-1-0-pro-250528/code)
