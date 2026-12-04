---
url: https://docs.comfy.org/de/development/comfy-router/models/beeble/switchx/code/
title: SwitchX mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:57.753310+00:00
---

# SwitchX mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/beeble/switchx/code/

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



Beeble

# SwitchX mit Comfy Router verwenden

Seite kopierenSeite kopieren

beeble/switchx über Comfy Router aufrufen: Endpoint, Aufbau der Anfrage und die zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `beeble/switchx`, bereitgestellt von Comfy Router von Beeble. **Eingabe:** Bild, Video, Text · **Ausgabe:** Bild + Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `beeble/switchx` **Endpunkt:** `POST https://api.comfy.org/v2/models/beeble/switchx`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "beeble/switchx",
            {
                "alpha_mode": "auto",
                "generation_type": "image",
                "max_resolution": 720,
                "prompt": "A cinematic product photo of a glass lamp on a marble table",
                "source_uri": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("beeble/switchx", {
      alpha_mode: "auto",
      generation_type: "image",
      max_resolution: 720,
      prompt: "A cinematic product photo of a glass lamp on a marble table",
      source_uri: "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/beeble/switchx \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"alpha_mode\": \"auto\", \"generation_type\": \"image\", \"max_resolution\": 720, \"prompt\": \"A cinematic product photo of a glass lamp on a marble table\", \"source_uri\": \"https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/beeble/switchx/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. Die Seite [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "beeble/switchx",
                {
                    "alpha_mode": "auto",
                    "generation_type": "image",
                    "max_resolution": 720,
                    "prompt": "A cinematic product photo of a glass lamp on a marble table",
                    "source_uri": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("beeble/switchx", {
      alpha_mode: "auto",
      generation_type: "image",
      max_resolution: 720,
      prompt: "A cinematic product photo of a glass lamp on a marble table",
      source_uri: "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/beeble/switchx/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"alpha_mode\": \"auto\", \"generation_type\": \"image\", \"max_resolution\": 720, \"prompt\": \"A cinematic product photo of a glass lamp on a marble table\", \"source_uri\": \"https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/beeble/switchx/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/beeble/switchx/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

alpha_mode

string

erforderlich

Alpha-Modus: auto, fill, custom oder selectMögliche Werte: `auto`, `fill`, `custom`, `select`

alpha_uri

string

URI einer benutzerdefinierten Alpha-Matte. Erforderlich, wenn alpha_mode auf custom oder select steht. Wird bei auto oder fill ignoriert.

callback_url

string

HTTPS-URL für die Webhook-Benachrichtigung bei Abschluss oder Fehlschlag.

generation_type

string

erforderlich

Ausgabetyp: image oder videoMögliche Werte: `image`, `video`

idempotency_key

string

Idempotency-Key für sichere Wiederholungen. Wenn für Ihr Konto bereits eine Aufgabe mit demselben Schlüssel existiert, gibt die API den Status der vorhandenen Aufgabe zurück, statt ein Duplikat zu erstellen.

max_resolution

integer

Standard:"1080"

Maximale Ausgabeauflösung: 720 oder 1080 (Standard: 1080).

prompt

string

Textbeschreibung der gewünschten Ausgabe (max. 2.000 Zeichen). Mindestens eines von prompt oder reference_image_uri ist erforderlich.

reference_image_uri

string

URI des Referenzbilds für den Style-Transfer. Akzeptiert dieselben URI-Typen wie source_uri.

source_uri

string

erforderlich

URI des Quellbilds oder -videos. Akzeptiert beeble://uploads/{id}/{filename}, https-URLs oder data:{mime};base64-URIs (max. 50 MB).

Generiert aus dem Schema, das Router unter `GET /v2/models/beeble/switchx/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

alpha_mode

string

auto, fill, custom oder select

completed_at

string

ISO-8601-Zeitstempel, wann die Aufgabe abgeschlossen wurde oder fehlgeschlagen ist.

created_at

string

ISO-8601-Zeitstempel, wann die Aufgabe erstellt wurde.

error

string

Fehlermeldung (vorhanden, wenn status auf failed steht).

generation_type

string

image oder video

id

string

erforderlich

Aufgaben-ID (swx_…)

modified_at

string

ISO-8601-Zeitstempel der letzten Statusänderung.

output

object

Signierte URLs für die Ausgaben der SwitchX-Aufgabe.

output.alpha

string

URL der Alpha-Matte.

output.render

string

URL der zusammengesetzten Ausgabe.

output.source

string

URL der vorverarbeiteten Quelle.

progress

integer

Fortschritt in Prozent (0-100).

status

string

erforderlich

Aktueller Status der Aufgabe.Mögliche Werte: `in_queue`, `processing`, `completed`, `failed`

webhook

object

Zustellstatus des Webhooks für eine SwitchX-Aufgabe.

webhook.attempts

integer

Anzahl der bisherigen Zustellversuche.

webhook.last_error

string

Fehlermeldung des letzten fehlgeschlagenen Zustellversuchs.

webhook.status

string

pending, delivered oder failed

## Beispiele

### Eingaben
    
    
    {
      "alpha_mode": "auto",
      "generation_type": "image",
      "max_resolution": 720,
      "prompt": "A cinematic product photo of a glass lamp on a marble table",
      "source_uri": "https://img.freepik.com/free-photo/portrait-woman_395237-33.jpg?w=740&q=80"
    }
    

### Ausgaben
    
    
    {
      "alpha_mode": "auto",
      "completed_at": "2027-01-01T00:01:04Z",
      "created_at": "2027-01-01T00:00:00Z",
      "generation_type": "image",
      "id": "swx_1a2b3c4d5e6f7a8b",
      "modified_at": "2027-01-01T00:01:04Z",
      "output": {
        "alpha": "https://example.invalid/beeble/switchx/alpha.png",
        "render": "https://example.invalid/beeble/switchx/render.png",
        "source": "https://example.invalid/beeble/switchx/source.png"
      },
      "progress": 100,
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/beeble/switchx/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/beeble/switchx/code)

[Claude Sonnet 5](https://docs.comfy.org/de/development/comfy-router/models/anthropic/claude-sonnet-5/code)[Erase V1](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/erase-v1/code)
