---
url: https://docs.comfy.org/de/development/comfy-router/models/kling/videos-avatar-image2video/code/
title: Videos Avatar Image 2video mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:09.086485+00:00
---

# Videos Avatar Image 2video mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/kling/videos-avatar-image2video/code/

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

# Videos Avatar Image 2video mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie kling/videos-avatar-image2video über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `kling/videos-avatar-image2video`, bereitgestellt von Comfy Router von Kling. **Eingabe:** Bild, Audio · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `kling/videos-avatar-image2video` **Endpunkt:** `POST https://api.comfy.org/v2/models/kling/videos-avatar-image2video`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "kling/videos-avatar-image2video",
            {
                "image": "https://example.invalid/kling/avatar.png",
                "mode": "std",
                "prompt": "The presenter smiles and gestures towards the camera.",
                "sound_file": "https://example.invalid/kling/voice.mp3",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("kling/videos-avatar-image2video", {
      image: "https://example.invalid/kling/avatar.png",
      mode: "std",
      prompt: "The presenter smiles and gestures towards the camera.",
      sound_file: "https://example.invalid/kling/voice.mp3",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/videos-avatar-image2video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://example.invalid/kling/avatar.png\", \"mode\": \"std\", \"prompt\": \"The presenter smiles and gestures towards the camera.\", \"sound_file\": \"https://example.invalid/kling/voice.mp3\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/kling/videos-avatar-image2video/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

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
                "kling/videos-avatar-image2video",
                {
                    "image": "https://example.invalid/kling/avatar.png",
                    "mode": "std",
                    "prompt": "The presenter smiles and gestures towards the camera.",
                    "sound_file": "https://example.invalid/kling/voice.mp3",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist; dabei wird der vom Server genannte Retry-After-Wert abgewartet.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("kling/videos-avatar-image2video", {
      image: "https://example.invalid/kling/avatar.png",
      mode: "std",
      prompt: "The presenter smiles and gestures towards the camera.",
      sound_file: "https://example.invalid/kling/voice.mp3",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist; dabei wird der vom Server genannte Retry-After-Wert abgewartet.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/kling/videos-avatar-image2video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://example.invalid/kling/avatar.png\", \"mode\": \"std\", \"prompt\": \"The presenter smiles and gestures towards the camera.\", \"sound_file\": \"https://example.invalid/kling/voice.mp3\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist; dabei werden die Retry-After-Sekunden abgewartet, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/videos-avatar-image2video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/kling/videos-avatar-image2video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

audio_id

string

Audio-ID, generiert über die TTS-API. Unterstützt nur 2-300 Sekunden Audio, das innerhalb der letzten 30 Tage generiert wurde. Entweder audio_id oder sound_file muss angegeben werden (schließen sich gegenseitig aus).

callback_url

string (uri)

Die Callback-Benachrichtigungsadresse für das Ergebnis dieser Aufgabe. Wird ignoriert: comfy-api verwirft dieses Feld vor der Weiterleitung; Comfy Router übernimmt das Polling für Sie.Format: `uri`

external_task_id

string

Benutzerdefinierte Task-ID. Muss innerhalb eines einzelnen Benutzerkontos eindeutig sein. Wird ignoriert: comfy-api verwirft dieses Feld vor der Weiterleitung; Comfy Router übernimmt das Polling für Sie.

image

string

erforderlich

Referenzbild für den Avatar. Unterstützt Base64-Kodierung oder Bild-URL. Unterstützte Formate: .jpg/.jpeg/.png. Max. 10MB, min. 300px Breite/Höhe, Seitenverhältnis zwischen 1:2.5 und 2.5:1.

mode

string

Standard:"\"std\""

Videogenerierungsmodus. std: Standardmodus (kostengünstig), pro: Professioneller Modus (längere Dauer, höhere Qualität).Mögliche Werte: `std`, `pro`

prompt

string

Positiver Text-Prompt. Kann Aktionen, Emotionen und Kamerabewegungen des Avatars definieren.

sound_file

string

Tondatei. Unterstützt Base64-kodiertes Audio oder eine erreichbare Audio-URL. Akzeptierte Formate: .mp3/.wav/.m4a/.aac (max. 5MB), 2-300 Sekunden. Entweder audio_id oder sound_file muss angegeben werden (schließen sich gegenseitig aus).

watermark_info

object

watermark_info.enabled

boolean

Ob zusätzlich Ergebnisse mit Wasserzeichen generiert werden.

Generiert aus dem Schema, das Router unter `GET /v2/models/kling/videos-avatar-image2video/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

integer

Fehlercode

data

object

data.created_at

integer

Erstellungszeit der Aufgabe, Unix-Zeitstempel in Millisekunden

data.task_id

string

Task-ID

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

URL für das generierte Video mit Wasserzeichen, Format mit Hotlink-SchutzFormat: `uri`

data.task_status

string

AufgabenstatusMögliche Werte: `submitted`, `processing`, `succeed`, `failed`

data.task_status_msg

string

Statusinformationen zur Aufgabe; bei einem Fehlschlag wird der Fehlergrund angezeigt

data.updated_at

integer

Aktualisierungszeit der Aufgabe, Unix-Zeitstempel in Millisekunden

data.watermark_info

object

data.watermark_info.enabled

boolean

message

string

Fehlermeldung

request_id

string

Anfrage-ID

## Beispiele

### Eingaben
    
    
    {
      "image": "https://example.invalid/kling/avatar.png",
      "mode": "std",
      "prompt": "The presenter smiles and gestures towards the camera.",
      "sound_file": "https://example.invalid/kling/voice.mp3"
    }
    

### Ausgaben
    
    
    {
      "code": 0,
      "data": {
        "created_at": 1798761600000,
        "task_id": "kling-avatar-task-8b7a6c5d4e3f",
        "task_result": {
          "videos": [
            {
              "duration": "10",
              "id": "kling-video-1c2d3e4f5a6b",
              "url": "https://example.invalid/kling/videos-avatar-image2video/generated.mp4"
            }
          ]
        },
        "task_status": "succeed",
        "task_status_msg": "",
        "updated_at": 1798761900000
      },
      "message": "SUCCEED",
      "request_id": "b41d7c58-9e26-4f03-a7d1-5c8e0b3f2a69"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/kling/videos-avatar-image2video/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/kling/videos-avatar-image2video/code)

[Kling Video O1](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-video-o1/code)[Videos Lip Sync](https://docs.comfy.org/de/development/comfy-router/models/kling/videos-lip-sync/code)
