---
url: https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2-pro-avatar/code/
title: P Video 2 Pro Avatar mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:53.575484+00:00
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

Rufen Sie pruna/p-video-2-pro-avatar über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `pruna/p-video-2-pro-avatar`, bereitgestellt über Comfy Router von Pruna. **Eingabe:** Bild, Audio, Text · **Ausgabe:** Video + Audio

Dieses Modell ist nur über die Warteschlange verfügbar. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests` ab und fragen Sie das Ergebnis ab, wie die Snippets unten zeigen. Die synchrone Route (`POST /v2/models/pruna/p-video-2-pro-avatar`) antwortet mit `403` / `not_enabled`. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `pruna/p-video-2-pro-avatar` **Endpunkt:** `POST https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests` Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt.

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
                "pruna/p-video-2-pro-avatar",
                {
                    "input": {
                        "audio": "https://example.com/speech.mp3",
                        "image": "https://example.com/portrait.png",
                        "resolution": "768p",
                    },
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
    const handle = await comfy.models.submit("pruna/p-video-2-pro-avatar", {
      input: {
        audio: "https://example.com/speech.mp3",
        image: "https://example.com/portrait.png",
        resolution: "768p",
      },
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
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"audio\":\"https://example.com/speech.mp3\",\"image\":\"https://example.com/portrait.png\",\"resolution\":\"768p\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/pruna/p-video-2-pro-avatar/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

Parameter für P-Video-2-Pro Avatar. Die Aufgabe wird pro Sekunde des zurückgegebenen Videos abgerechnet, gemessen an der zurückgegebenen Datei und auf eine ganze Sekunde abgerundet, zum Satz für `resolution`.

input.audio

string

Audio-URI für Sprache, 1 Sekunde bis 3 Minuten, maximal 64 MiB. Sie legt die Länge der Ausgabe fest. Ist sie gesetzt, wird `voice_script` ignoriert.

input.enable_safety_filter

boolean

Standard:"true"

Führt den Sicherheitsfilter des Anbieters für diese Anfrage aus. Aktiv, sofern nicht auf false gesetzt. Einige Kategorien werden vom Anbieter immer durchgesetzt.

input.image

string

erforderlich

Portrait-URI, wird als erstes Frame verwendet. jpg, png oder webp, höchstens 20 MiB. Er legt das Seitenverhältnis fest.

input.prompt

string

Standard:"\"The person is talking.\""

Was das Video zeigt.

input.prompt_upsampling

boolean

Standard:"true"

Fügt die Bewegung der Szene aus dem Porträt zu `prompt` hinzu.

input.resolution

string

Standard:"\"768p\""

Ausgabeauflösung: 480p, 768p, 1080p, 2k oder 4k. Mit 1080p, 2k und 4k wird das 768p-Video hochskaliert.

input.seed

integer

Seed für reproduzierbare Generierung.

input.voice

string

Text-to-Speech-Stimme für `voice_script`, zum Beispiel `Zephyr (Female)`.

input.voice_language

string

Sprache für Text-to-Speech für `voice_script`, zum Beispiel `English (US)`.

input.voice_prompt

string

Anweisungen zur Sprechweise für `voice_script` (Tonfall, Tempo, Akzent). Wird nicht vorgelesen.

input.voice_script

string

Wörter, die per Text-to-Speech gesprochen werden, wenn `audio` nicht gesetzt ist.

Generiert aus dem Schema, das Router unter `GET /v2/models/pruna/p-video-2-pro-avatar/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

error

string

Fehlermeldung. Vorhanden, wenn der Status fehlgeschlagen ist.

generation_url

string

URL des abgeschlossenen Videos. Vorhanden, wenn der Status `succeeded` ist.

message

string

Menschlich lesbare Fortschrittsmeldung.

moderation

object

Das Urteil des Safety-Checkers von Pruna. Bei einem Status Fehlgeschlagen vorhanden, wenn die Inhaltsmoderation die Vorhersage blockiert hat.

moderation.blocked

boolean

Ob der Safety-Checker die Vorhersage blockiert hat.

moderation.can_disable

boolean

Ob die Blockierung von einem Sicherheitsfilter stammt, den die Anfrage deaktivieren könnte.

moderation.categories

string[]

Kategorien der Inhaltsrichtlinie, die die Blockierung ausgelöst haben, zum Beispiel sexual.

moderation.message

string

Lesbare Zusammenfassung des Blocks.

moderation.phase

string

Was geprüft wurde: Eingabe (die übermittelte Anfrage) oder Ausgabe (das generierte Video).

moderation.reason

string

Ein für Menschen lesbarer Grund für die Blockierung.

status

string

Vorhersagestatus: wird gestartet, wird verarbeitet, erfolgreich, fehlgeschlagen oder gekündigt.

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

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 25. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/pruna/p-video-2-pro-avatar/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/pruna/p-video-2-pro-avatar/code)

[V7](https://docs.comfy.org/de/development/comfy-router/models/pixverse/v7/code)[P Video 2 Pro Lipsync](https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2-pro-lipsync/code)
