---
url: https://docs.comfy.org/de/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code/
title: Magi 2.5 Reference To Video mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-31T15:08:47.224180+00:00
---

# Magi 2.5 Reference To Video mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code/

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



Sandbase

# Magi 2.5 Reference To Video mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie sandbase/magi-2.5-reference-to-video über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `sandbase/magi-2.5-reference-to-video`, bereitgestellt über Comfy Router von Sandbase. **Eingabe:** Bild, Video, Audio, Text · **Ausgabe:** Video + Audio

Dieses Modell ist nur über die Warteschlange verfügbar. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests` ab und fragen Sie das Ergebnis ab, wie die Snippets unten zeigen. Die synchrone Route (`POST /v2/models/sandbase/magi-2.5-reference-to-video`) antwortet mit `403` / `not_enabled`. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `sandbase/magi-2.5-reference-to-video` **Endpunkt:** `POST https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests` Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "sandbase/magi-2.5-reference-to-video",
                {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "generate_audio": True,
                    "images": ["https://cdn.example.com/jazz-bar.jpg", "https://cdn.example.com/player.webp"],
                    "prompt": "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
                    "resolution": "1080p",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("sandbase/magi-2.5-reference-to-video", {
      aspect_ratio: "16:9",
      duration: 5,
      generate_audio: true,
      images: ["https://cdn.example.com/jazz-bar.jpg", "https://cdn.example.com/player.webp"],
      prompt: "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
      resolution: "1080p",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Der Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"generate_audio\": true, \"images\": [\"https://cdn.example.com/jazz-bar.jpg\",\"https://cdn.example.com/player.webp\"], \"prompt\": \"The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.\", \"resolution\": \"1080p\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/sandbase/magi-2.5-reference-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"16:9\""

Ausgabe-Seitenverhältnis.Mögliche Werte: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`

audios

string[]

Bis zu 10 öffentliche HTTPS-URLs von WAV- oder MP3-Referenzaudioclips, jeweils 2 bis 30 Sekunden lang und insgesamt 30 Sekunden.

duration

integer

Standard:"5"

Videolänge in Sekunden, von 4 bis 30. Die Abbuchung erfolgt pro Sekunde.Bereich: `4` bis `30`

generate_audio

boolean

Standard:"true"

Generieren Sie Audio mit dem Video. Der Preis ist mit oder ohne Audio derselbe.

images

string[]

Bis zu 50 öffentliche HTTPS-URLs von Referenzbildern, jeweils unter 30 MB.

prompt

string

erforderlich

Beschreiben Sie, wie die Referenzen verwendet werden sollen, sowie die Szene, die Bewegung und den Ton. Bis zu 20.000 Zeichen.

resolution

string

Standard:"\"1080p\""

Ausgabeauflösung. Es wird nur 1080p angeboten.Mögliche Werte: `1080p`

seed

integer

Optionaler Seed für Reproduzierbarkeit. Lassen Sie ihn weg, um einen zufälligen Seed zu erhalten.Bereich: `0` bis `4294967295`Format: `int64`

videos

string[]

Bis zu 10 öffentliche HTTPS-URLs von MP4- oder MOV-Referenzvideos, jeweils 2 bis 30 Sekunden lang und bis zu 200 MB groß, insgesamt 30 Sekunden. Eine fragmentierte Datei oder eine Datei, deren Header keine oder eine zu lange Dauer angibt, wird abgelehnt. Die Gesamtdauer der Referenzvideos wird pro Sekunde berechnet, zu einem niedrigeren Preis als die Ausgabe. Ton, der länger als das Bild läuft, zählt mit.

Generiert aus dem Schema, das Router unter `GET /v2/models/sandbase/magi-2.5-reference-to-video/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

object

Wird gesetzt, wenn ein Lauf fehlschlägt oder eine Zeitüberschreitung auftritt.

error.message

string

error.type

string

id

string

erforderlich

Opake Run-ID. Verwenden Sie sie genau so, wie sie zurückgegeben wurde.

model

string

Die Sandbase-Modell-ID, zum Beispiel `sandai/magi-2/text-to-video`.

outputs

object[]

Die generierten Ausgänge. Werden weggelassen, solange der Lauf nicht abgeschlossen ist, und ebenso bei einem abgeschlossenen Lauf, dessen Ausgabe-Sandbase noch nicht übertragen wurde.

outputs[].content_type

string

Der MIME-Typ der Ausgabe.

outputs[].url

string

Die Ausgabe-URL.

status

string

erforderlich

Status: Ausstehend, Laufend, Abgeschlossen, Fehlgeschlagen oder Timeout.

usage

object

Modellspezifische Nutzungsdetails, sofern Sandbase sie meldet.

## Beispiele

### Eingaben
    
    
    {
      "aspect_ratio": "16:9",
      "duration": 5,
      "generate_audio": true,
      "images": [
        "https://cdn.example.com/jazz-bar.jpg",
        "https://cdn.example.com/player.webp"
      ],
      "prompt": "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
      "resolution": "1080p"
    }
    

### Ausgaben
    
    
    {
      "id": "7b14644a-2110-4c80-951a-b216233e04fb",
      "model": "sandai/magi-2.5/text-to-video",
      "outputs": [
        {
          "content_type": "video/mp4",
          "url": "https://example.invalid/sandbase/magi-2.5/output.mp4"
        }
      ],
      "status": "completed"
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 31. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/sandbase/magi-2-5-reference-to-video/code)

[Magi 2.5 Image To Video](https://docs.comfy.org/de/development/comfy-router/models/sandbase/magi-2-5-image-to-video/code)[Magi 2.5 Text To Video](https://docs.comfy.org/de/development/comfy-router/models/sandbase/magi-2-5-text-to-video/code)
