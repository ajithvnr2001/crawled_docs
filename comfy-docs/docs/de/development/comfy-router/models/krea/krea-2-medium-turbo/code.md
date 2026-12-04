---
url: https://docs.comfy.org/de/development/comfy-router/models/krea/krea-2-medium-turbo/code/
title: Krea 2 Medium Turbo mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:09.256239+00:00
---

# Krea 2 Medium Turbo mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/krea/krea-2-medium-turbo/code/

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



Krea

# Krea 2 Medium Turbo mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie krea/krea-2-medium-turbo über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `krea/krea-2-medium-turbo`, bereitgestellt von Comfy Router von Krea. **Eingabe:** Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `krea/krea-2-medium-turbo` **Endpunkt:** `POST https://api.comfy.org/v2/models/krea/krea-2-medium-turbo`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "krea/krea-2-medium-turbo",
            {
                "aspect_ratio": "1:1",
                "prompt": "a red circle",
                "resolution": "1K",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const { data } = await comfy.models.run("krea/krea-2-medium-turbo", {
      aspect_ratio: "1:1",
      prompt: "a red circle",
      resolution: "1K",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/krea/krea-2-medium-turbo \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"1:1\", \"prompt\": \"a red circle\", \"resolution\": \"1K\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/krea/krea-2-medium-turbo/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) führt durch Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "krea/krea-2-medium-turbo",
                {
                    "aspect_ratio": "1:1",
                    "prompt": "a red circle",
                    "resolution": "1K",
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const handle = await comfy.models.submit("krea/krea-2-medium-turbo", {
      aspect_ratio: "1:1",
      prompt: "a red circle",
      resolution: "1K",
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/krea/krea-2-medium-turbo/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"1:1\", \"prompt\": \"a red circle\", \"resolution\": \"1K\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/krea/krea-2-medium-turbo/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange er noch läuft.
    curl https://api.comfy.org/v2/models/krea/krea-2-medium-turbo/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

erforderlich

Seitenverhältnis. Eines von: 1:1, 4:3, 3:2, 16:9, 2.35:1, 4:5, 2:3, 9:16.Mögliche Werte: `1:1`, `4:3`, `3:2`, `16:9`, `2.35:1`, `4:5`, `2:3`, `9:16`

creativity

string

Standard:"\"medium\""

Stärke der Prompt-Interpretation: raw=0, low=10, medium=50, high=100.Mögliche Werte: `raw`, `low`, `medium`, `high`

image_style_references

object[]

Stilreferenzen, die für die Generierung verwendet werden

image_style_references[].strength

number

erforderlich

Bereich: `-2` bis `2`Format: `double`

image_style_references[].url

string (uri)

Format: `uri`

moodboards

object[]

Moodboards, die für die Generierung verwendet werden. Derzeit auf ein Moodboard beschränkt.

moodboards[].id

string (uuid)

erforderlich

Format: `uuid`

moodboards[].strength

number

Standard:"0.35"

Bereich: `-0.5` bis `1.5`Format: `double`

prompt

string

erforderlich

resolution

string

erforderlich

Auflösungsskala. Eine von: 1K.Mögliche Werte: `1K`

seed

number

styles

object[]

Stile (typischerweise LoRAs), die für die Generierung verwendet werden

styles[].id

string

erforderlich

styles[].strength

number

erforderlich

Bereich: `-2` bis `2`Format: `double`

Generiert aus dem Schema, das Router unter `GET /v2/models/krea/krea-2-medium-turbo/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

completed_at

string (date-time)

erforderlich

Format: `date-time`

created_at

string (date-time)

erforderlich

Format: `date-time`

error

object

Nur gesetzt, wenn status failed ist. Ein abgebrochener Auftrag enthält keinen.

error.code

string

erforderlich

Warum der Auftrag fehlgeschlagen ist: content_policy, invalid_request, validation_failed, model_unavailable, insufficient_balance, timeout, auto_cancelled, provider_error, internal oder node_app_node_failed. Behandeln Sie einen unbekannten Code wie internal.

error.message

string

Optional. Freitext des Anbieters für provider_error und internal.

error.param

string

Der zu ändernde Anfrageparameter, vorhanden bei invalid_request und validation_failed.

job_id

string (uuid)

erforderlich

Format: `uuid`

result

object

erforderlich

Die abgeschlossene Generierung. Hier nicht nullbar, anders als bei `KreaJob`: Ein terminaler Auftrag, dessen `result` keine `urls` enthält, wird als Comfy Router-Fehler beantwortet, daher enthält eine `200`-Antwort ihn immer.

result.style_id

string

Wird von loraTraining-Aufträgen gesetzt, nicht von einer Generierung; eine `200`-Antwort für diese Modelle enthält `urls`.

result.urls

string (uri)[]

erforderlich

Die generierten Bilder als herunterladbare Links. Mindestens eines, denn ein `completed`-Auftrag mit leeren `urls` ist `success_without_output` und erreicht dieses Dokument nie.

status

string

erforderlich

In diesem Dokument immer `completed`: Es ist der einzige Status, den Router als Erfolg meldet, und Kreas Vokabular wird ohne Anpassung der Groß-/Kleinschreibung abgeglichen.Mögliche Werte: `completed`

## Beispiele

### Eingaben
    
    
    {
      "aspect_ratio": "1:1",
      "prompt": "a red circle",
      "resolution": "1K"
    }
    

### Ausgaben
    
    
    {
      "completed_at": "2027-01-01T00:00:37Z",
      "created_at": "2027-01-01T00:00:00Z",
      "job_id": "7f1c2e84-5b90-4a37-8d61-2c0f9ab4e153",
      "result": {
        "urls": [
          "https://example.invalid/krea/krea-2/generated.png"
        ]
      },
      "status": "completed"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/krea/krea-2-medium-turbo/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/krea/krea-2-medium-turbo/code)

[Krea 2 Large](https://docs.comfy.org/de/development/comfy-router/models/krea/krea-2-large/code)[Krea 2 Medium](https://docs.comfy.org/de/development/comfy-router/models/krea/krea-2-medium/code)
