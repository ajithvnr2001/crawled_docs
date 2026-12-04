---
url: https://docs.comfy.org/de/development/comfy-router/models/bria/image/code/
title: Image mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:00.702241+00:00
---

# Image mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/bria/image/code/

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

# Image mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie bria/image über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `bria/image`, die Comfy Router von Bria bereitstellt. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `bria/image` **Endpunkt:** `POST https://api.comfy.org/v2/models/bria/image`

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
            "bria/image",
            {
                "prompt": "A red vintage bicycle leaning against a brick wall in soft morning light",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("bria/image", {
      prompt: "A red vintage bicycle leaning against a brick wall in soft morning light",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bria/image \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A red vintage bicycle leaning against a brick wall in soft morning light\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bria/image/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Abholung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bria/image",
                {
                    "prompt": "A red vintage bicycle leaning against a brick wall in soft morning light",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server angegebene Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("bria/image", {
      prompt: "A red vintage bicycle leaning against a brick wall in soft morning light",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server angegebene Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage führt hier zu einem Reject.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bria/image/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A red vintage bicycle leaning against a brick wall in soft morning light\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bria/image/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/bria/image/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"1:1\""

Seitenverhältnis des Ausgabebilds, eines von „1:1“, „2:3“, „3:2“, „3:4“, „4:3“, „4:5“, „5:4“, „9:16“, „16:9“, „16:10“, „10:16“, „2:1“, „1:2“, „21:9“, „9:21“, „3:1“, „1:3“, „4:1“, „1:4“, „5:1“ oder „1:5“. Bria lehnt die Seitenverhältnisse ab „16:10“ aufwärts in Verbindung mit „4MP“ ab, außerdem eine Verfeinerung, die sowohl prompt als auch structured_prompt sendet, sowie Bilder, die keinen Prompt enthalten.

images

string[]

Ein Referenzbild, das das neue Bild inspiriert. Öffentlich verfügbare URL oder Base64-kodiert. Akzeptierte Formate: JPEG, JPG, PNG, WEBP. Muss genau ein Element enthalten.

ip_signal

boolean

Standard:"false"

Wenn wahr, wird eine Warnung für potenzielle IP-Inhalte im Prompt zurückgegeben.

model_version

string

Die Version des zu verwendenden Modells. Nur „FIBO“ wird akzeptiert; lassen Sie den Parameter weg, um dasselbe Modell auszuführen.

output_type

string

Standard:"\"png\""

Format des Ausgabebilds, „png“ oder „jpeg“.

prompt

string

Textbasierte Anweisung. Verwenden Sie sie allein, um ein neues Bild zu generieren, oder zusammen mit images oder structured_prompt, um das Ergebnis zu steuern oder zu verfeinern.

prompt_content_moderation

boolean

Standard:"true"

Wenn wahr, wird bei einem Fehler der Prompt-Moderation 422 zurückgegeben.

resolution

string

Standard:"\"1MP\""

Auflösung des Ausgabebilds, „1MP“ oder „4MP“. „4MP“ verbessert die Bilddetails, erhöht aber die Latenz um etwa 30 Sekunden.

seed

integer

Seed für eine deterministische Generierung. Wenn er weggelassen wird, wird ein zufälliger Seed verwendet.

structured_prompt

string

Ein String, der den strukturierten Prompt im JSON-Format enthält, aus dem Ergebnis einer früheren Generierung. Verwenden Sie ihn mit demselben Seed, um dieses Bild neu zu erzeugen, oder ändern Sie einen Teil davon, um das Bild zu verfeinern.

sync

boolean

Muss falsch sein oder weggelassen werden. Der synchrone Modus von Bria (wahr) wird abgelehnt statt weitergeleitet, sowohl auf Comfy Router als auch auf der eigenen `/proxy/`-Route dieser Operation: Comfy Router legt den Rückgabemodus vor dem Dispatch fest und pollt das Ergebnis innerhalb des Aufrufs, und die `/proxy/`-Route gibt die request_id und status_url zum Pollen zurück.

visual_input_content_moderation

boolean

Standard:"true"

Wenn wahr, wird bei einem Fehler der Bilder-Moderation 422 zurückgegeben.

visual_output_content_moderation

boolean

Standard:"true"

Wenn wahr, wird bei einem Fehler der Moderation der visuellen Ausgabe 422 zurückgegeben.

Generiert aus dem Schema, das Router unter `GET /v2/models/bria/image/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

object

Fehlerobjekt (nur vorhanden, wenn status ERROR ist)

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

Eindeutiger Bezeichner der Anfrage.

result

object

Ergebnisobjekt (nur vorhanden, wenn status COMPLETED ist)

result.image_url

string

URL des generierten/bearbeiteten Bilds.

result.prompt

string

Ursprünglicher Prompt.

result.refined_prompt

string

Verfeinerte Version des Prompts oder null bei einer COMPLETED-Generierung, die Bria nicht verfeinert hat. Nullable, weil der Schlüssel VORHANDEN ist und null trägt, statt weggelassen zu werden; live beobachtet bei bria/image-edit-gen-fill.

result.seed

integer

Für die Generierung verwendeter Seed.

result.structured_instruction

string

Die strukturierte Anweisung, ein als String serialisiertes JSON-Dokument, das `/v2/structured_instruction/generate` zurückgibt. Diese Operation füllt keine der beiden URLs.

result.structured_prompt

string

Der detaillierte strukturierte Prompt im JSON-Format.

result.video_url

string

URL des generierten Videos.

status

string

Aktueller Status der Anfrage.Mögliche Werte: `IN_PROGRESS`, `COMPLETED`, `ERROR`, `UNKNOWN`

## Beispiele

### Eingaben
    
    
    {
      "prompt": "A red vintage bicycle leaning against a brick wall in soft morning light"
    }
    

### Ausgaben
    
    
    {
      "request_id": "0b3f9d7e-2c41-4a8b-9f10-6d5c8e2a4b71",
      "result": {
        "image_url": "https://example.invalid/bria/image/generated.png",
        "seed": 42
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/bria/image/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/bria/image/code)

[Image Upscale Exact](https://docs.comfy.org/de/development/comfy-router/models/bria/image-upscale-exact/code)[Video Edit Erase](https://docs.comfy.org/de/development/comfy-router/models/bria/video-edit-erase/code)
