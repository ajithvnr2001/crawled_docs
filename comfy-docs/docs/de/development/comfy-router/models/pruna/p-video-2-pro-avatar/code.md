---
url: https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2-pro-avatar/code/
title: P Video 2 Pro Avatar mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:15.528966+00:00
---

# P Video 2 Pro Avatar mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2-pro-avatar/code/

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



Pruna

# P Video 2 Pro Avatar mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie pruna/p-video-2-pro-avatar über Comfy Router auf: Endpunkt, Form der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `pruna/p-video-2-pro-avatar`, bereitgestellt von Comfy Router von Pruna. **Eingabe:** Bild, Audio, Text · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `pruna/p-video-2-pro-avatar` **Endpunkt:** `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "pruna/p-video-2-pro-avatar",
            {
                "input": {
                    "audio": "https://example.com/speech.mp3",
                    "image": "https://example.com/portrait.png",
                    "resolution": "768p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const { data } = await comfy.models.run("pruna/p-video-2-pro-avatar", {
      input: {
        audio: "https://example.com/speech.mp3",
        image: "https://example.com/portrait.png",
        resolution: "768p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"audio\":\"https://example.com/speech.mp3\",\"image\":\"https://example.com/portrait.png\",\"resolution\":\"768p\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) führt durch Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "pruna/p-video-2-pro-avatar",
                {
                    "input": {
                        "audio": "https://example.com/speech.mp3",
                        "image": "https://example.com/portrait.png",
                        "resolution": "768p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
            # Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei das vom Server genannte Retry-After ab.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const handle = await comfy.models.submit("pruna/p-video-2-pro-avatar", {
      input: {
        audio: "https://example.com/speech.mp3",
        image: "https://example.com/portrait.png",
        resolution: "768p",
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
    // Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei das vom Server genannte Retry-After ab.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"audio\":\"https://example.com/speech.mp3\",\"image\":\"https://example.com/portrait.png\",\"resolution\":\"768p\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

Parameter für P-Video-2-Pro Avatar. Die Aufgabe wird pro Sekunde des zurückgegebenen Videos abgerechnet, gemessen an der zurückgegebenen Datei und auf eine ganze Sekunde abgerundet, zum Tarif für `resolution`. Der Sicherheitsfilter ist immer aktiv; ein Wert für `enable_safety_filter` in der Anfrage wird ignoriert.

input.audio

string

URI für Sprachaudio, 1 Sekunde bis 3 Minuten, höchstens 64 MiB. Sie legt die Länge der Ausgabe fest. Wenn angegeben, wird `voice_script` ignoriert.

input.image

string

erforderlich

Porträt-URI, wird als erstes Frame verwendet. jpg, png oder webp, höchstens 20 MiB. Sie legt das Seitenverhältnis fest.

input.prompt

string

Standard:"\"The person is talking.\""

Was das Video zeigt.

input.prompt_upsampling

boolean

Standard:"true"

Ergänzt `prompt` um die Bewegung der Szene aus dem Porträt.

input.resolution

string

Standard:"\"768p\""

Auflösung der Ausgabe: 480p, 768p, 1080p, 2k oder 4k. 1080p, 2k und 4k upscalen das 768p-Video.

input.seed

integer

Seed für eine reproduzierbare Generierung.

input.voice

string

Text-to-Speech-Stimme für `voice_script`, zum Beispiel `Zephyr (Female)`.

input.voice_language

string

Text-to-Speech-Sprache für `voice_script`, zum Beispiel `English (US)`.

input.voice_prompt

string

Anweisungen zur Sprechweise für `voice_script` (Tonfall, Tempo, Akzent). Sie werden nicht gesprochen.

input.voice_script

string

Wörter, die mit Text-to-Speech gesprochen werden, wenn `audio` nicht gesetzt ist.

Generiert aus dem Schema, das Router unter `GET /v2/models/pruna/p-video-2-pro-avatar/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

string

Fehlermeldung. Vorhanden, wenn der Status failed ist.

generation_url

string

URL des abgeschlossenen Videos. Vorhanden, wenn der Status succeeded ist.

message

string

Menschenlesbare Fortschrittsmeldung.

moderation

object

Urteil des Sicherheitsprüfers von Pruna. Bei einem Status failed vorhanden, wenn die Inhaltsmoderation die Vorhersage blockiert hat.

moderation.blocked

boolean

Gibt an, ob der Sicherheitsprüfer die Vorhersage blockiert hat.

moderation.can_disable

boolean

Gibt an, ob die Blockierung von einem Sicherheitsfilter stammt, den die Anfrage deaktivieren könnte.

moderation.categories

string[]

Kategorien der Inhaltsrichtlinie, die die Blockierung ausgelöst haben, zum Beispiel sexual.

moderation.message

string

Menschenlesbare Zusammenfassung der Blockierung.

moderation.phase

string

Was geprüft wurde: input (die übermittelte Anfrage) oder output (das generierte Video).

moderation.reason

string

Menschenlesbarer Grund für die Blockierung.

status

string

Vorhersagestatus: starting, processing, succeeded, failed oder canceled.

## Beispiele

### Eingaben
    
    
    {
      "input": {
        "audio": "https://example.com/speech.mp3",
        "image": "https://example.com/portrait.png",
        "resolution": "768p"
      }
    }
    

### Ausgaben
    
    
    {
      "generation_url": "https://example.invalid/pruna/p-video-2/output.mp4",
      "status": "succeeded"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/pruna/p-video-2-pro-avatar/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/pruna/p-video-2-pro-avatar/code)

[V6](https://docs.comfy.org/de/development/comfy-router/models/pixverse/v6/code)[P Video 2 Pro Reference](https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2-pro-reference/code)
