---
url: https://docs.comfy.org/de/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code/
title: Omnihuman 2.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:02.795582+00:00
---

# Omnihuman 2.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code/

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



Byteplusomnihuman

# Omnihuman 2.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie byteplusomnihuman/omnihuman-2.0 über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die der Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `byteplusomnihuman/omnihuman-2.0`, bereitgestellt von Comfy Router durch Byteplusomnihuman. **Eingabe:** Bild, Audio, Text · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `byteplusomnihuman/omnihuman-2.0` **Endpunkt:** `POST https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "byteplusomnihuman/omnihuman-2.0",
            {
                "audio_url": "https://example.com/speech.mp3",
                "enable_watermark": False,
                "image_urls": ["https://example.com/portrait.jpg"],
                "prompt": "The person speaks calmly to the camera.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("byteplusomnihuman/omnihuman-2.0", {
      audio_url: "https://example.com/speech.mp3",
      enable_watermark: false,
      image_urls: ["https://example.com/portrait.jpg"],
      prompt: "The person speaks calmly to the camera.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://example.com/speech.mp3\", \"enable_watermark\": false, \"image_urls\": [\"https://example.com/portrait.jpg\"], \"prompt\": \"The person speaks calmly to the camera.\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "byteplusomnihuman/omnihuman-2.0",
                {
                    "audio_url": "https://example.com/speech.mp3",
                    "enable_watermark": False,
                    "image_urls": ["https://example.com/portrait.jpg"],
                    "prompt": "The person speaks calmly to the camera.",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Nutzlast des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("byteplusomnihuman/omnihuman-2.0", {
      audio_url: "https://example.com/speech.mp3",
      enable_watermark: false,
      image_urls: ["https://example.com/portrait.jpg"],
      prompt: "The person speaks calmly to the camera.",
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
    curl https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"audio_url\": \"https://example.com/speech.mp3\", \"enable_watermark\": false, \"image_urls\": [\"https://example.com/portrait.jpg\"], \"prompt\": \"The person speaks calmly to the camera.\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/byteplusomnihuman/omnihuman-2.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

audio_url

string

erforderlich

Öffentliche HTTP- oder HTTPS-URL des Sprach-Audios. WAV oder MP3, unter 15 MB, 4 bis 300 Sekunden. Das Ausgabevideo ist so lang wie dieses Audio.

enable_watermark

boolean

Ob BytePlus dem Video ein Wasserzeichen hinzufügt. Ohne diese Angabe verwendet BytePlus standardmäßig true.

image_urls

string[]

erforderlich

Genau eine öffentliche HTTP- oder HTTPS-URL eines Bildes einer Person. JPEG, PNG, WEBP, BMP, TIFF, GIF, HEIC oder HEIF; unter 30 MB; Seitenverhältnis (Breite/Höhe) 0.4 bis 2.5; 300 bis 6000 px pro Seite.

prompt

string

Optionaler Text, der Szene, Bewegung und Kamera steuert. Chinesisch, Englisch, Japanisch, Koreanisch, Spanisch (Mexiko) oder Indonesisch.

Generiert aus dem Schema, das der Router unter `GET /v2/models/byteplusomnihuman/omnihuman-2.0/openapi.json` bereitstellt: dasselbe Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

integer

10000 bei Erfolg. Jeder andere Wert ist ein Fehler.

data

object

data.resp_data

string

Zusätzliche Ergebnisdaten von BytePlus als JSON-String. Er kann leer sein; die Ausgabelänge wird hier nicht angegeben.

data.status

string

Der Status der Aufgabe. in_queue und generating stehen für In Bearbeitung; done steht für Abgeschlossen; not_found, expired, failed und canceled sind endgültige Fehlerzustände.

data.video_url

string

URL des Ausgabe-MP4, wenn status done ist, eine Stunde lang gültig.

message

string

request_id

string

time_elapsed

string

## Beispiele

### Eingaben
    
    
    {
      "audio_url": "https://example.com/speech.mp3",
      "enable_watermark": false,
      "image_urls": [
        "https://example.com/portrait.jpg"
      ],
      "prompt": "The person speaks calmly to the camera."
    }
    

### Ausgaben
    
    
    {
      "code": 10000,
      "data": {
        "resp_data": "",
        "status": "done",
        "video_url": "https://example.invalid/omnihuman/output.mp4"
      },
      "message": "Success"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code)

[Seedream 5.5 261028](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seedream-5-5-261028/code)[Swing Choreo](https://docs.comfy.org/de/development/comfy-router/models/cartwheel/swing-choreo/code)
