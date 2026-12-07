---
url: https://docs.comfy.org/de/development/comfy-router/models/viggle/remake/code/
title: Remake mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:34.686866+00:00
---

# Remake mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/viggle/remake/code/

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



Viggle

# Remake mit Comfy Router verwenden

Seite kopierenSeite kopieren

viggle/remake über Comfy Router aufrufen: Endpoint, Aufbau der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `viggle/remake`, bereitgestellt von Comfy Router von Viggle. **Eingabe:** Bild, Video, Text · **Ausgabe:** Video

Dieses Modell ist nur über die Warteschlange verfügbar. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/viggle/remake/requests` und fragen Sie das Ergebnis ab, wie die folgenden Snippets es tun. Die synchrone Route (`POST /v2/models/viggle/remake`) antwortet mit `403` / `not_enabled`. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Stornierung und Abholung.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `viggle/remake` **Endpoint:** `POST https://api.comfy.org/v2/models/viggle/remake/requests` Der Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist; das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgeholt.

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
                "viggle/remake",
                {
                    "character_image_urls": ["https://example.invalid/viggle/character.png"],
                    "driving_video_url": "https://example.invalid/viggle/dance.mp4",
                    "enhance_mode": "planner",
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
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("viggle/remake", {
      character_image_urls: ["https://example.invalid/viggle/character.png"],
      driving_video_url: "https://example.invalid/viggle/dance.mp4",
      enhance_mode: "planner",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Der Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/viggle/remake/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"character_image_urls\": [\"https://example.invalid/viggle/character.png\"], \"driving_video_url\": \"https://example.invalid/viggle/dance.mp4\", \"enhance_mode\": \"planner\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und bei jeder Antwort die genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/viggle/remake/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/viggle/remake/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

character_image_url

string

Öffentliche https-URL eines Charakterbildes. Senden Sie entweder dies oder `character_image_urls`, nicht beides.

character_image_urls

string[]

Öffentliche https-URLs von bis zu 10 Charakterbildern in der Reihenfolge (Character1, Character2 und so weiter). Senden Sie entweder dies oder `character_image_url`, nicht beides.

driving_video_url

string

erforderlich

Öffentliche https-URL des Driving-Videos, bis zu 100 MiB: 5 bis 16 Sekunden für `normal` und `planner`, 5 bis 60 Sekunden für `agent`.

enhance_mode

string

Standard:"\"planner\""

Vorbereitungsstufe. Sie legt den Preis pro angefangener Sekunde des Driving-Videos fest: `normal` 1 Viggle-Credit, `planner` 5, `agent` 10.Mögliche Werte: `normal`, `planner`, `agent`

prompt

string

Geordnete Ziel-Tags `<Character1>`, `<Character2>` für `normal` und `planner` oder eine freie Bearbeitungsanweisung für `agent`.

watermark

boolean

Brennt ein Viggle-Wasserzeichen ein. Der Preis ändert sich dadurch nicht.

Generiert aus dem Schema, das Router unter `GET /v2/models/viggle/remake/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

alpha_url

string

Das Alpha-Matte-Video eines transparenten Renderings, sobald es bereit ist.

completed_at

string

created_at

string

credits_used

number

Viggle-Credits, die für die Aufgabe abgebucht werden; wird festgelegt, sobald sie bereit ist.Format: `double`

duration_seconds

number

Länge in Sekunden, auf der die Abbuchung basiert; wird festgelegt, sobald die Aufgabe bereit ist.Format: `double`

error

object

Viggle-Fehlerobjekt; wird gesetzt, wenn die Aufgabe fehlgeschlagen ist.

error.code

string

error.message

string

error.request_id

string

error.retryable

boolean

estimated_wait_seconds

integer

Ungefähre verbleibende Sekunden bei einem Remake in der Warteschlange oder in Ausführung. Null, sobald es endet.

id

string

Render-ID (`render_`-Präfix) oder Remake-ID (`anim_`-Präfix). Fragen Sie sie über die Videos-Route ab.

progress

integer

Fortschritt von 0 bis 100, sofern bekannt.

queue_position

integer

Anzahl der Aufträge vor einem Remake in der Warteschlange. Null, sobald es läuft.

stage

string

Grobe Fortschrittsphase, während das Rendering läuft.

status

string

Status: In Warteschlange, In Verarbeitung, Bereit, Fehlgeschlagen oder Abgebrochen.

video_url

string

Das abgeschlossene Video, sobald es bereit ist. Die URL ist eine Stunde lang gültig.

## Beispiele

### Eingaben
    
    
    {
      "character_image_urls": [
        "https://example.invalid/viggle/character.png"
      ],
      "driving_video_url": "https://example.invalid/viggle/dance.mp4",
      "enhance_mode": "planner"
    }
    

### Ausgaben
    
    
    {
      "alpha_url": null,
      "credits_used": 5.04,
      "duration_seconds": 5.04,
      "error": null,
      "id": "render_job_38d67fcfb717e8d4",
      "progress": 100,
      "status": "ready",
      "video_url": "https://example.invalid/viggle/output.mp4"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/viggle/remake/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/viggle/remake/code)

[Motion Capture](https://docs.comfy.org/de/development/comfy-router/models/viggle/motion-capture/code)[Text To Motion](https://docs.comfy.org/de/development/comfy-router/models/viggle/text-to-motion/code)
