---
url: https://docs.comfy.org/de/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code/
title: Dola Seed TTS 3.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:28.424265+00:00
---

# Dola Seed TTS 3.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code/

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

# Dola Seed TTS 3.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

byteplus/dola-seed-tts-3.0 über Comfy Router aufrufen: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `byteplus/dola-seed-tts-3.0`, bereitgestellt von Comfy Router von BytePlus. **Eingabe:** Text · **Ausgabe:** Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `byteplus/dola-seed-tts-3.0` **Endpunkt:** `POST https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0`

  * Auf das Ergebnis warten

  * In Warteschlange einreihen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "byteplus/dola-seed-tts-3.0",
            {
                "language_code": "en",
                "text": "Hello from Comfy Router.",
                "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("byteplus/dola-seed-tts-3.0", {
      language_code: "en",
      text: "Hello from Comfy Router.",
      voice_id: "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"language_code\": \"en\", \"text\": \"Hello from Comfy Router.\", \"voice_id\": \"multi_female_xinwenjieshuonv_v3_uranus_bigtts\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wird, und das Ergebnis wird, sobald es bereit ist, aus diesem oder einem anderen Prozess abgerufen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "byteplus/dola-seed-tts-3.0",
                {
                    "language_code": "en",
                    "text": "Hello from Comfy Router.",
                    "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server genannten Retry-After-Zeiten abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Nutzlast des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("byteplus/dola-seed-tts-3.0", {
      language_code: "en",
      text: "Hello from Comfy Router.",
      voice_id: "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server genannten Retry-After-Zeiten abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"language_code\": \"en\", \"text\": \"Hello from Comfy Router.\", \"voice_id\": \"multi_female_xinwenjieshuonv_v3_uranus_bigtts\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

enable_markdown_filter

boolean

Auf wahr setzen, um Markdown im Text zu parsen. Standardmäßig falsch.

enable_subtitle

boolean

Auf wahr setzen, um Wortzeitangaben in `alignment`-Events zu erhalten. Standardmäßig falsch.

language_code

string

Code der Ausgabesprache oder des Dialekts, zum Beispiel `en` oder `zh-CN-x-sichuan`. Standardmäßig `auto`. Siehe <https://docs.byteplus.com/en/docs/byteplusvoice/seed-tts-3-0-language-support>.

model_id

string

Modellkennung. Unterstütztes Modell: dola-seed-tts-3.0. Ein direkter Aufruf von POST /proxy/byteplus/api/v3/text-to-speech/{voice_id}/streaming muss sie senden. Comfy Router füllt sie aus dem Pfadsegment `{model}`.

output_format

object

Audioformat, Abtastrate und Bitrate. Über Comfy Router muss die gesamte Antwort, einschließlich Base64, in etwa 168 MB passen. mp3 mit 160000 bps passt für den längsten Text (10,000 chinesische Zeichen bei Geschwindigkeit 0.5 sind etwa 133 MB). Langer Text als pcm kann dieses Limit überschreiten; eine solche Antwort schlägt mit einem 502 fehl und wird nicht abgerechnet. Verwenden Sie mp3 oder ogg_opus für langen Text.

output_format.bit_rate

integer

64000 (Standard) oder 160000 bps für mp3 und ogg_opus. Für pcm weglassen.

output_format.format

string

mp3 (Standard), pcm oder ogg_opus.

output_format.sample_rate

integer

8000, 16000, 22050, 24000 (Standard), 32000, 44100 oder 48000 Hz für mp3 und pcm. ogg_opus ist immer 48000.

silence_duration

number

Stille in Millisekunden, die nach dem letzten Satz hinzugefügt wird, 0 bis 30000. Standardmäßig 0.Bereich: `0` bis `30000`

ssml

string

Ein vollständiges SSML-Dokument, das anstelle von `text` gesprochen wird. Das Markup wird ebenfalls nach Zeichen abgerechnet.

text

string

Der zu sprechende Text, höchstens 10,000 Zeichen. Audio-Tags wie `[laughs]` steuern die Sprechweise (<https://docs.byteplus.com/en/docs/byteplusvoice/audiotags>). Jedes Han-Zeichen wird mit 2 Zeichen abgerechnet und jedes andere Zeichen mit 1.

text_normalization

boolean

Auf falsch setzen, um zu verhindern, dass Zahlen, Datumsangaben und ähnlicher Text als Wörter vorgelesen werden. Standardmäßig wahr.

voice_settings

object

Einstellungen für die Stimmausgabe.

voice_settings.instructions

string[]

Anweisungen zur Sprechweise, zum Beispiel [“Warm and natural”].

voice_settings.pitch

integer

Tonhöhenänderung, -12 bis 12. Standardmäßig 0.Bereich: `-12` bis `12`

voice_settings.similarity_boost

boolean

Nur für geklonte Stimmen. Auf wahr setzen, um die Sprachausgabe näher an die geklonte Stimme zu bringen. Standardmäßig falsch.

voice_settings.speed

number

Multiplikator für die Sprechgeschwindigkeit, 0.5 bis 2.0. Standardmäßig 1.0.Bereich: `0.5` bis `2`

voice_settings.volume

number

Lautstärkemultiplikator, 0.5 bis 2.0. Standardmäßig 1.0.Bereich: `0.5` bis `2`

voice_id

string

erforderlich

Die Stimme: eine voreingestellte Stimm-ID von <https://docs.byteplus.com/en/docs/byteplusvoice/voicelist-3-0> (nur Buchstaben, Ziffern, `_` und `-`, mit mindestens einem Buchstaben oder einer Ziffer). Router platziert sie im BytePlus-Anfragepfad.

Generiert aus dem Schema, das Router unter `GET /v2/models/byteplus/dola-seed-tts-3.0/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

text/plain

string

Ausgabe von Comfy Router für BytePlus Seed TTS 3.0: BytePlus’ eigene Antwort, unverändert zurückgegeben. Es handelt sich um zeilengetrenntes JSON, ein JSON-Objekt pro Zeile: eine `ready`-Zeile, eine oder mehrere `audio`-Zeilen mit Base64-Chunks des Audios, optionale `alignment`-Zeilen und eine `final`-Zeile. Dekodieren Sie jeden `audio`-Chunk und hängen Sie die Bytes in der richtigen Reihenfolge an. Router hostet das Audio nicht erneut. Router hält höchstens etwa 168 MB einer Antwort. Eine längere Antwort schlägt mit einem 502 fehl, und Comfy rechnet sie nicht ab (siehe `output_format`).

## Beispiele

### Eingaben
    
    
    {
      "language_code": "en",
      "text": "Hello from Comfy Router.",
      "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts"
    }
    

### Ausgaben

Kein JSON-Body: `string`-Inhalt statt eines JSON-Dokuments, zurückgegeben als `text/plain`, daher gibt es kein JSON-Beispiel zu zeigen. Der `Content-Type` und die Kodierung der Antwort richten sich nach der Anfrage, wie das oben stehende Ausgaben-Schema beschreibt.

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code)

[Video Edit Replace Background](https://docs.comfy.org/de/development/comfy-router/models/bria/video-edit-replace-background/code)[Dreamina Seedance 2.0 260128](https://docs.comfy.org/de/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code)
