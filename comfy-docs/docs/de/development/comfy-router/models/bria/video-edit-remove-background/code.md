---
url: https://docs.comfy.org/de/development/comfy-router/models/bria/video-edit-remove-background/code/
title: Video Edit Remove Background mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:00.621807+00:00
---

# Video Edit Remove Background mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/bria/video-edit-remove-background/code/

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



Bria

# Video Edit Remove Background mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie bria/video-edit-remove-background über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `bria/video-edit-remove-background`, bereitgestellt von Comfy Router von Bria. **Eingabe:** Video · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `bria/video-edit-remove-background` **Endpunkt:** `POST https://api.comfy.org/v2/models/bria/video-edit-remove-background`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "bria/video-edit-remove-background",
            {
                "background_color": "Transparent",
                "output_container_and_codec": "webm_vp9",
                "video": "https://example.com/input.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("bria/video-edit-remove-background", {
      background_color: "Transparent",
      output_container_and_codec: "webm_vp9",
      video: "https://example.com/input.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bria/video-edit-remove-background \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"background_color\": \"Transparent\", \"output_container_and_codec\": \"webm_vp9\", \"video\": \"https://example.com/input.mp4\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bria/video-edit-remove-background/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abruf im Detail.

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
                "bria/video-edit-remove-background",
                {
                    "background_color": "Transparent",
                    "output_container_and_codec": "webm_vp9",
                    "video": "https://example.com/input.mp4",
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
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
    const handle = await comfy.models.submit("bria/video-edit-remove-background", {
      background_color: "Transparent",
      output_container_and_codec: "webm_vp9",
      video: "https://example.com/input.mp4",
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201, request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bria/video-edit-remove-background/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"background_color\": \"Transparent\", \"output_container_and_codec\": \"webm_vp9\", \"video\": \"https://example.com/input.mp4\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bria/video-edit-remove-background/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/bria/video-edit-remove-background/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

background_color

string

Hintergrundfarbe für das Ausgabevideo. Bei `Transparent` muss der Ausgabecodec Alpha unterstützen.Mögliche Werte: `Transparent`, `Black`, `White`, `Gray`, `Red`, `Green`, `Blue`, `Yellow`, `Cyan`, `Magenta`, `Orange`

output_container_and_codec

string

Preset für Ausgabecontainer und Codec.Mögliche Werte: `mp4_h264`, `mp4_h265`, `webm_vp9`, `mov_h265`, `mov_proresks`, `mkv_h264`, `mkv_h265`, `mkv_vp9`, `gif`

preserve_audio

boolean

Ob das Audio aus dem Eingabevideo beibehalten wird.

video

string

erforderlich

Öffentlich zugängliche URL des Eingabevideos. Unterstützte Eingabeauflösung bis zu 16000x16000 (16K). Max. Dauer 60 Sekunden.

Generiert aus dem Schema, das der Router unter `GET /v2/models/bria/video-edit-remove-background/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

object

Fehlerobjekt (nur vorhanden, wenn der Status ERROR ist)

error.code

integer

Fehlercode.

error.details

string

Zusätzliche Fehlerdetails.

error.message

string

Fehlermeldung.

request_id

string

Eindeutige Kennung für die Anfrage.

result

object

Ergebnisobjekt (nur vorhanden, wenn der Status COMPLETED ist)

result.image_url

string

URL des generierten/bearbeiteten Bildes.

result.prompt

string

Ursprünglicher Prompt.

result.refined_prompt

string

Verfeinerte Version des Prompts oder null bei einer COMPLETED-Generierung, die Bria nicht verfeinert hat. Nullable, weil der Schlüssel VORHANDEN ist und null trägt, statt weggelassen zu werden; live beobachtet bei bria/image-edit-gen-fill.

result.seed

integer

Seed, der für die Generierung verwendet wurde.

result.structured_instruction

string

Die strukturierte Anweisung, ein als String serialisiertes JSON-Dokument, das `/v2/structured_instruction/generate` zurückgibt. Dieser Vorgang füllt keine der beiden URLs.

result.structured_prompt

string

Der detaillierte strukturierte JSON-Prompt.

result.video_url

string

URL des generierten Videos.

status

string

Aktueller Status der Anfrage.Mögliche Werte: `IN_PROGRESS`, `COMPLETED`, `ERROR`, `UNKNOWN`

## Beispiele

### Eingaben
    
    
    {
      "background_color": "Transparent",
      "output_container_and_codec": "webm_vp9",
      "video": "https://example.com/input.mp4"
    }
    

### Ausgaben
    
    
    {
      "request_id": "0b3f9d7e-2c41-4a8b-9f10-6d5c8e2a4b71",
      "result": {
        "video_url": "https://example.invalid/bria/video-edit-remove-background/generated.mp4"
      },
      "status": "COMPLETED"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/bria/video-edit-remove-background/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/bria/video-edit-remove-background/code)

[Video Edit Green Screen](https://docs.comfy.org/de/development/comfy-router/models/bria/video-edit-green-screen/code)[Video Edit Replace Background](https://docs.comfy.org/de/development/comfy-router/models/bria/video-edit-replace-background/code)
