---
url: https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2/code/
title: P Video 2 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:53.511755+00:00
---

# P Video 2 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2/code/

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

# P Video 2 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie pruna/p-video-2 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `pruna/p-video-2`, bereitgestellt über Comfy Router von Pruna. **Eingabe:** Text, Bild, Audio · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `pruna/p-video-2` **Endpunkt:** `POST https://api.comfy.org/v2/models/pruna/p-video-2`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "pruna/p-video-2",
            {
                "input": {
                    "aspect_ratio": "16:9",
                    "draft": False,
                    "duration": 2,
                    "fps": 24,
                    "prompt": "A single red maple leaf resting on a plain white background.",
                    "resolution": "720p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("pruna/p-video-2", {
      input: {
        aspect_ratio: "16:9",
        draft: false,
        duration: 2,
        fps: 24,
        prompt: "A single red maple leaf resting on a plain white background.",
        resolution: "720p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/pruna/p-video-2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"aspect_ratio\":\"16:9\",\"draft\":false,\"duration\":2,\"fps\":24,\"prompt\":\"A single red maple leaf resting on a plain white background.\",\"resolution\":\"720p\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/pruna/p-video-2/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "pruna/p-video-2",
                {
                    "input": {
                        "aspect_ratio": "16:9",
                        "draft": False,
                        "duration": 2,
                        "fps": 24,
                        "prompt": "A single red maple leaf resting on a plain white background.",
                        "resolution": "720p",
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
    const handle = await comfy.models.submit("pruna/p-video-2", {
      input: {
        aspect_ratio: "16:9",
        draft: false,
        duration: 2,
        fps: 24,
        prompt: "A single red maple leaf resting on a plain white background.",
        resolution: "720p",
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
    curl https://api.comfy.org/v2/models/pruna/p-video-2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"aspect_ratio\":\"16:9\",\"draft\":false,\"duration\":2,\"fps\":24,\"prompt\":\"A single red maple leaf resting on a plain white background.\",\"resolution\":\"720p\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pruna/p-video-2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/pruna/p-video-2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

Generierungsparameter für P-Video-2. Die Generierung wird pro Sekunde des fertigen Videos abgerechnet, gemessen an der zurückgegebenen Datei, zu einem Satz, der durch `resolution` und `draft` festgelegt wird.

input.aspect_ratio

string

Standard:"\"16:9\""

Seitenverhältnis: 16:9, 9:16, 4:3, 3:4, 3:2, 2:3 oder 1:1. Wird ignoriert, wenn `image` gesetzt ist.

input.audio

string

Audio-URI als Eingabe zur Konditionierung der Generierung (flac, mp3 oder wav). Die Ausgabelänge richtet sich nach dem Audio.

input.disable_safety_filter

boolean

Standard:"false"

Schaltet den Sicherheitsfilter des Anbieters für diese Anfrage aus. Der Filter bleibt aktiv, sofern dieser Wert nicht true ist. Einige Kategorien werden vom Anbieter immer durchgesetzt.

input.draft

boolean

Standard:"false"

Schnellere Vorschau in geringerer Qualität, abgerechnet zum Entwurfstarif.

input.duration

integer

Die Dauer des generierten Videos in Sekunden (1-20). Wird sie nicht angegeben, wählt das Modell die Länge anhand des Prompts, bis zu 20 Sekunden. Sie wird ignoriert, wenn `audio` gesetzt ist.Bereich: `1` bis `20`

input.fps

integer

Standard:"24"

Bildrate: 24 oder 48.

input.image

string

URI des Eingabebilds für Bild zu Video (jpg, jpeg, png oder webp).

input.last_frame_image

string

Referenzbild-URI für das letzte Frame.

input.prompt

string

erforderlich

Text-Prompt für die Videogenerierung.

input.prompt_upsampling

boolean

Standard:"true"

Schreiben Sie den Prompt vor der Generierung neu. Deaktivieren Sie die Option, wenn ein `seed` ein Ergebnis reproduzieren muss.

input.resolution

string

Standard:"\"720p\""

Ausgabeauflösung: 720p oder 1080p.

input.save_audio

boolean

Standard:"true"

Speichern Sie das Video mit Audio.

input.seed

integer

Zufälliger Seed für reproduzierbare Generierung. Zufällig, wenn nicht angegeben.

Generiert aus dem Schema, das Router unter `GET /v2/models/pruna/p-video-2/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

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
        "aspect_ratio": "16:9",
        "draft": false,
        "duration": 2,
        "fps": 24,
        "prompt": "A single red maple leaf resting on a plain white background.",
        "resolution": "720p"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/pruna/p-video-2/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/pruna/p-video-2/code)

[P Video 2 Pro Replace](https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2-pro-replace/code)[P Video Upscale](https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-upscale/code)
