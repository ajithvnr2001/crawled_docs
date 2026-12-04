---
url: https://docs.comfy.org/de/development/comfy-router/models/kling/videos-lip-sync/code/
title: Videos Lip Sync mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:09.524668+00:00
---

# Videos Lip Sync mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/kling/videos-lip-sync/code/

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



Kling

# Videos Lip Sync mit Comfy Router verwenden

Seite kopierenSeite kopieren

kling/videos-lip-sync über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `kling/videos-lip-sync`, bereitgestellt von Comfy Router von Kling. **Eingabe:** Video, Audio · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `kling/videos-lip-sync` **Endpunkt:** `POST https://api.comfy.org/v2/models/kling/videos-lip-sync`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "kling/videos-lip-sync",
            {
                "input": {
                    "mode": "text2video",
                    "text": "Welcome to Comfy Cloud.",
                    "video_id": "kling-video-6f5e4d3c2b1a",
                    "voice_id": "genshin_vindi2",
                    "voice_language": "en",
                    "voice_speed": 1,
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("kling/videos-lip-sync", {
      input: {
        mode: "text2video",
        text: "Welcome to Comfy Cloud.",
        video_id: "kling-video-6f5e4d3c2b1a",
        voice_id: "genshin_vindi2",
        voice_language: "en",
        voice_speed: 1,
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/videos-lip-sync \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"mode\":\"text2video\",\"text\":\"Welcome to Comfy Cloud.\",\"video_id\":\"kling-video-6f5e4d3c2b1a\",\"voice_id\":\"genshin_vindi2\",\"voice_language\":\"en\",\"voice_speed\":1}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/kling/videos-lip-sync/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "kling/videos-lip-sync",
                {
                    "input": {
                        "mode": "text2video",
                        "text": "Welcome to Comfy Cloud.",
                        "video_id": "kling-video-6f5e4d3c2b1a",
                        "voice_id": "genshin_vindi2",
                        "voice_language": "en",
                        "voice_speed": 1,
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Nutzlast des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("kling/videos-lip-sync", {
      input: {
        mode: "text2video",
        text: "Welcome to Comfy Cloud.",
        video_id: "kling-video-6f5e4d3c2b1a",
        voice_id: "genshin_vindi2",
        voice_language: "en",
        voice_speed: 1,
      },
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
    curl https://api.comfy.org/v2/models/kling/videos-lip-sync/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"mode\":\"text2video\",\"text\":\"Welcome to Comfy Cloud.\",\"video_id\":\"kling-video-6f5e4d3c2b1a\",\"voice_id\":\"genshin_vindi2\",\"voice_language\":\"en\",\"voice_speed\":1}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/videos-lip-sync/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/kling/videos-lip-sync/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

callback_url

string (uri)

Die Adresse für die Callback-Benachrichtigung. Der Server benachrichtigt, wenn sich der Status der Aufgabe ändert. Wird ignoriert: comfy-api verwirft dieses Feld vor der Weiterleitung; Comfy Router fragt stattdessen für Sie ab.Format: `uri`

input

object

erforderlich

input.audio_file

string

Lokaler Pfad der Audiodatei. Unterstützte Formate: .mp3/.wav/.m4a/.aac, maximale Dateigröße 5MB. Base64-Code.

input.audio_type

string

Methode zur Übertragung von Audiodateien für Lip-Sync. Erforderlich, wenn mode audio2video ist.Mögliche Werte: `file`, `url`

input.audio_url

string

Download-URL der Audiodatei. Unterstützte Formate: .mp3/.wav/.m4a/.aac, maximale Dateigröße 5MB.

input.mode

string

erforderlich

Modus der Videogenerierung. text2video: Modus für die Text-zu-Video-Generierung; audio2video: Modus für die Audio-zu-Video-GenerierungMögliche Werte: `text2video`, `audio2video`

input.text

string

Textinhalt für die Generierung eines Lip-Sync-Videos. Erforderlich, wenn mode text2video ist. Maximale Länge beträgt 120 Zeichen.

input.video_id

string

Die ID des von Kling AI generierten Videos. Unterstützt nur 5-Sekunden- und 10-Sekunden-Videos, die innerhalb der letzten 30 Tage generiert wurden.

input.video_url

string

URL zum Abrufen des hochgeladenen Videos. Videodateien unterstützen .mp4/.mov, die Dateigröße überschreitet 100MB nicht, die Videolänge liegt zwischen 2-10s.

input.voice_id

string

Voice-ID. Erforderlich, wenn mode text2video ist. Das System bietet eine Vielzahl von Stimmoptionen zur Auswahl.

input.voice_language

string

Standard:"\"en\""

Die Sprache der Stimme entspricht der Voice-ID.Mögliche Werte: `zh`, `en`

input.voice_speed

number

Standard:"1"

Sprechgeschwindigkeit. Gültiger Bereich: 0.8~2.0, auf eine Dezimalstelle genau.Bereich: `0.8` bis `2`

Generiert aus dem Schema, das Router unter `GET /v2/models/kling/videos-lip-sync/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

integer

Fehlercode

data

object

data.created_at

integer

Zeitpunkt der Erstellung der Aufgabe

data.task_id

string

Aufgaben-ID

data.task_info

object

data.task_info.external_task_id

string

data.task_result

object

data.task_result.videos

object[]

data.task_result.videos[].duration

string

Gesamtdauer des Videos in Sekunden

data.task_result.videos[].id

string

ID des generierten Videos

data.task_result.videos[].url

string (uri)

URL für das generierte VideoFormat: `uri`

data.task_result.videos[].watermark_url

string (uri)

URL für das generierte Video mit Wasserzeichen, Hotlink-SchutzformatFormat: `uri`

data.task_status

string

Status der AufgabeMögliche Werte: `submitted`, `processing`, `succeed`, `failed`

data.updated_at

integer

Zeitpunkt der Aktualisierung der Aufgabe

message

string

Fehlermeldung

request_id

string

Anfrage-ID

## Beispiele

### Eingaben
    
    
    {
      "input": {
        "mode": "text2video",
        "text": "Welcome to Comfy Cloud.",
        "video_id": "kling-video-6f5e4d3c2b1a",
        "voice_id": "genshin_vindi2",
        "voice_language": "en",
        "voice_speed": 1
      }
    }
    

### Ausgaben
    
    
    {
      "code": 0,
      "data": {
        "created_at": 1798761600000,
        "task_id": "kling-lip-sync-task-4f3e2d1c0b9a",
        "task_result": {
          "videos": [
            {
              "duration": "8",
              "id": "kling-video-9a8b7c6d5e4f",
              "url": "https://example.invalid/kling/videos-lip-sync/generated.mp4"
            }
          ]
        },
        "task_status": "succeed",
        "updated_at": 1798761780000
      },
      "message": "SUCCEED",
      "request_id": "5e0a9b17-6d3c-42f8-91b4-7a2c8d6e0f35"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/kling/videos-lip-sync/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/kling/videos-lip-sync/code)

[Videos Avatar Image 2video](https://docs.comfy.org/de/development/comfy-router/models/kling/videos-avatar-image2video/code)[Krea 2 Large](https://docs.comfy.org/de/development/comfy-router/models/krea/krea-2-large/code)
