---
url: https://docs.comfy.org/de/development/comfy-router/models/byteplus/seed-audio-1-0-multilingual/code/
title: Seed Audio 1.0 Multilingual mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:02.299144+00:00
---

# Seed Audio 1.0 Multilingual mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/byteplus/seed-audio-1-0-multilingual/code/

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

# Seed Audio 1.0 Multilingual mit Comfy Router verwenden

Seite kopierenSeite kopieren

byteplus/seed-audio-1.0-multilingual über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `byteplus/seed-audio-1.0-multilingual`, bereitgestellt von Comfy Router von BytePlus. **Eingabe:** Text · **Ausgabe:** Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet zeigt denselben Aufruf über eine reine HTTP-Anfrage. **Modell-ID:** `byteplus/seed-audio-1.0-multilingual` **Endpunkt:** `POST https://api.comfy.org/v2/models/byteplus/seed-audio-1.0-multilingual`

  * Auf das Ergebnis warten

  * In Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "byteplus/seed-audio-1.0-multilingual",
            {
                "audio_config": {
                    "format": "wav",
                    "sample_rate": 24000,
                },
                "text_prompt": "Hello from Comfy Router.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("byteplus/seed-audio-1.0-multilingual", {
      audio_config: {
        format: "wav",
        sample_rate: 24000,
      },
      text_prompt: "Hello from Comfy Router.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1.0-multilingual \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_config\": {\"format\":\"wav\",\"sample_rate\":24000}, \"text_prompt\": \"Hello from Comfy Router.\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/byteplus/seed-audio-1.0-multilingual/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem Prozess oder einem anderen abgeholt. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "byteplus/seed-audio-1.0-multilingual",
                {
                    "audio_config": {
                        "format": "wav",
                        "sample_rate": 24000,
                    },
                    "text_prompt": "Hello from Comfy Router.",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannten Retry-After-Werte abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Nutzlast des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("byteplus/seed-audio-1.0-multilingual", {
      audio_config: {
        format: "wav",
        sample_rate: 24000,
      },
      text_prompt: "Hello from Comfy Router.",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannten Retry-After-Werte abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1.0-multilingual/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_config\": {\"format\":\"wav\",\"sample_rate\":24000}, \"text_prompt\": \"Hello from Comfy Router.\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die von jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seed-audio-1.0-multilingual/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/byteplus/seed-audio-1.0-multilingual/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

audio_config

object

Konfiguration des Ausgabeaudios.

audio_config.enable_subtitle

boolean

Legt fest, ob der Untertiteldienst aktiviert wird. Wenn aktiviert, enthält die Antwort Zeitstempel auf Äußerungs- und Wortebene (Standard: false).

audio_config.format

string

Format des Ausgabeaudios: wav (Standard), mp3, pcm oder ogg_opus.Mögliche Werte: `wav`, `mp3`, `pcm`, `ogg_opus`

audio_config.loudness_rate

integer

-50 bis 100; 100 bedeutet 2.0x Lautstärke, -50 bedeutet 0.5x Lautstärke (Standard: 0).Bereich: `-50` bis `100`

audio_config.pitch_rate

integer

-12 bis 12 (Standard: 0).Bereich: `-12` bis `12`

audio_config.sample_rate

integer

Abtastrate des Ausgabeaudios: 8000, 16000, 24000 (Standard), 32000, 44100 oder 48000.Mögliche Werte: `8000`, `16000`, `24000`, `32000`, `44100`, `48000`

audio_config.speech_rate

integer

-50 bis 100; 100 bedeutet 2.0x Geschwindigkeit, -50 bedeutet 0.5x Geschwindigkeit (Standard: 0).Bereich: `-50` bis `100`

model

string

Modellbezeichner. Unterstützte Modelle: seed-audio-1.0 und seed-audio-1.0-multilingual. Ein direkter v1-Aufruf an POST /proxy/byteplus/api/v3/tts/create MUSS ihn angeben: Der Proxy lehnt jeden anderen Wert sowie einen ausgelassenen Wert mit einem 400 ab. Er steht NICHT in der `required`-Liste dieses Schemas, weil Comfy Router ihn aus dem Pfadsegment `{model}` von /v2/models/byteplus/{model} füllt; deshalb lässt ein Router-Aufrufer ihn weg.

references

object[]

Referenzressourcen. Lassen Sie sie bei reiner Textgenerierung weg. Bis zu 3 Audio-Referenzen (je bis zu 30 Sekunden und 10 MB dekodiert; wav, mp3, pcm oder ogg_opus) oder genau 1 Bildreferenz (bis zu 10 MB dekodiert; jpeg, png oder webp). Bildreferenzen können nicht mit Audio-Referenzen gemischt werden. Diese Obergrenzen stammen von BytePlus und sind in dekodierten Bytes angegeben: Base64 bläht ein Asset um etwa 4/3 auf, und ein Comfy Router-Aufruf ist für das gesamte JSON-Dokument auf 100 MiB begrenzt. Daher kann eine inline eingebettete `audio_data`/`image_data`-Referenz, die an /v2/models/byteplus/{model} gesendet wird, etwa 75 MB dekodiert umfassen, bevor die Transportgrenze sie ablehnt. Die eigene Obergrenze von BytePlus mit 10 MB pro Referenz greift daher für jede einzelne inline eingebettete Referenz zuerst, und drei Audio-Referenzen an dieser Obergrenze passen jetzt in einen Body. Verwenden Sie `audio_url`/`image_url`, um große Assets vollständig aus der Anfrage herauszuhalten.

references[].audio_data

string

Base64-kodiertes Referenzaudio.

references[].audio_url

string

URL einer externen Referenzaudiodatei.

references[].image_data

string

Base64-kodiertes Referenzbild.

references[].image_url

string

URL einer externen Referenzbilddatei.

references[].speaker

string

Stimm-ID. Kann eine unterstützte Doubao-TTS-Stimme oder eine Stimm-ID aus einem Voice-Clone sein.

text_prompt

string

erforderlich

Prompt oder zu synthetisierender Text (1 bis 3.000 Zeichen; eine leere Zeichenfolge wird abgelehnt). Wenn Audio-Referenzen bereitgestellt werden, verweisen Sie in der Reihenfolge mit @Audio1, @Audio2 und @Audio3 darauf.

watermark

object

Konfigurationsobjekt für Wasserzeichen. Ein leeres Objekt wird akzeptiert.

watermark.aigc_metadata

object

Implizites Wasserzeichen. Fügt Metadaten zum Header des synthetisierten Audios hinzu.

watermark.aigc_metadata.content_producer

string

Name oder Code des Anbieters des Synthesedienstes.

watermark.aigc_metadata.content_propagator

string

Name oder Code des Anbieters des Inhaltsverteilungsdienstes.

watermark.aigc_metadata.enable

boolean

Legt fest, ob das implizite Wasserzeichen aktiviert wird (Standard: false).

watermark.aigc_metadata.produce_id

string

ID der Inhaltserstellung.

watermark.aigc_metadata.propagate_id

string

ID der Inhaltsverteilung.

watermark.aigc_watermark

boolean

Schalter für explizites Wasserzeichen. Fügt am Ende des synthetisierten Audios eine Markierung für den Audiorhythmus hinzu (Standard: false).

Generiert aus dem Schema, das Router unter `GET /v2/models/byteplus/seed-audio-1.0-multilingual/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

audio

string

Generierte Audiodaten, Base64-kodiert.

code

integer

Statuscode. Details finden Sie in der offiziellen Dokumentation zu den Fehlercodes.

duration

number

Dauer nach Geschwindigkeitsanpassung oder Nachbearbeitung, in Sekunden.Format: `double`

message

string

Statusdetails.

original_duration

number

Ursprüngliche Ausgabedauer des Modells in Sekunden. Wird für die Abrechnung verwendet und ist auf 120 Sekunden begrenzt.Format: `double`

subtitle

object

Untertitelinformationen zum Audio. Nur vorhanden, wenn audio_config.enable_subtitle in der Anfrage auf wahr gesetzt ist.

subtitle.sentences

object[]

Untertitelinformationen auf Äußerungsebene.

subtitle.sentences[].end_time

integer

Endzeit des Segments in Millisekunden ab Beginn des Audios.

subtitle.sentences[].start_time

integer

Startzeit des Segments in Millisekunden ab Beginn des Audios.

subtitle.sentences[].text

string

Der vollständige Text des Segments.

subtitle.text

string

Zum Audio passender Untertiteltext.

subtitle.words

object[]

Untertitelinformationen auf Wortebene.

subtitle.words[].end_time

integer

Endzeit des Segments in Millisekunden ab Beginn des Audios.

subtitle.words[].start_time

integer

Startzeit des Segments in Millisekunden ab Beginn des Audios.

subtitle.words[].text

string

Der vollständige Text des Segments.

url

string

Temporäre Audio-URL, 2 Stunden gültig.

## Beispiele

### Eingaben
    
    
    {
      "audio_config": {
        "format": "wav",
        "sample_rate": 24000
      },
      "text_prompt": "Hello from Comfy Router."
    }
    

### Ausgaben
    
    
    {
      "audio": "PGJhc2U2ND4=",
      "duration": 1.2,
      "original_duration": 1.2,
      "url": "https://example.invalid/byteplus/seed-audio/generated.wav"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/byteplus/seed-audio-1-0-multilingual/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/byteplus/seed-audio-1-0-multilingual/code)

[Seed 2.0 Pro 260328](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seed-2-0-pro-260328/code)[Seed Audio 1.0](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seed-audio-1-0/code)
