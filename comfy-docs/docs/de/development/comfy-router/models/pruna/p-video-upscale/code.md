---
url: https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-upscale/code/
title: P Video Upscale mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:53.285751+00:00
---

# P Video Upscale mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-upscale/code/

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

# P Video Upscale mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie pruna/p-video-upscale über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `pruna/p-video-upscale`, bereitgestellt über Comfy Router von Pruna. **Eingabe:** Video · **Ausgabe:** Video + Audio

Dieses Modell ist nur über die Warteschlange verfügbar. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/pruna/p-video-upscale/requests` ab und fragen Sie das Ergebnis ab, wie die Snippets unten zeigen. Die synchrone Route (`POST /v2/models/pruna/p-video-upscale`) antwortet mit `403` / `not_enabled`. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `pruna/p-video-upscale` **Endpunkt:** `POST https://api.comfy.org/v2/models/pruna/p-video-upscale/requests` Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt.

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
                "pruna/p-video-upscale",
                {
                    "input": {
                        "target": "1080p",
                        "video": "https://example.com/source.mp4",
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
    const handle = await comfy.models.submit("pruna/p-video-upscale", {
      input: {
        target: "1080p",
        video: "https://example.com/source.mp4",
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
    curl https://api.comfy.org/v2/models/pruna/p-video-upscale/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"target\":\"1080p\",\"video\":\"https://example.com/source.mp4\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/pruna/p-video-upscale/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/pruna/p-video-upscale/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

P-Video-Upscale-Parameter. Die Aufgabe wird pro Sekunde des zurückgegebenen Videos abgerechnet, gemessen an der zurückgegebenen Datei und auf eine ganze Sekunde aufgerundet. Der Tarif richtet sich nach der Größe des zurückgegebenen Videos, also nach `target` oder, wenn die Quelle bereits größer als `target` ist, nach der größeren Stufe, in der es zurückkommt (über 4k wird als 4k abgerechnet), sowie danach, ob die Bildrate der Ausgabe über 30 fps liegt. Wenn `fps` weggelassen wird, behält die Ausgabe die Bildrate von `video`, sodass diese Bildrate die Stufe bestimmt. Eine `turbo`-Aufgabe wird bei jeder Bildrate zum Turbo-Tarif für diese Größe abgerechnet.

input.enable_safety_filter

boolean

Standard:"true"

Führt den Sicherheitsfilter des Anbieters für diese Anfrage aus. Aktiv, sofern nicht auf false gesetzt. Einige Kategorien werden vom Anbieter immer durchgesetzt.

input.fps

integer

Bildrate der Ausgabe (16-60). Eine Bildrate oberhalb der Bildrate der Quelle wird interpoliert. Ohne Angabe behält die Ausgabe die Bildrate der Quelle.Bereich: `16` bis `60`

input.target

string

Standard:"\"1080p\""

Voreinstellung für die Ausgabeauflösung: 720p, 1080p, 2k oder 4k. Die Voreinstellung legt die Pixelfläche fest; ein Video, das nicht 16:9 ist, behält sein Seitenverhältnis. Ein Video, das bereits größer als das Ziel ist, wird nicht herunterskaliert und in der größeren Stufe abgerechnet, in der es zurückkommt (über 4k wird als 4k abgerechnet).Mögliche Werte: `720p`, `1080p`, `2k`, `4k`

input.turbo

boolean

Standard:"false"

Schnellere Aufgabe mit etwas geringerer Qualität, abgerechnet zum Turbo-Tarif (etwa ein Drittel des Standardtarifs) bei jeder Bildrate.

input.video

string

erforderlich

URI des Eingabevideos, höchstens 512 MiB. Sie muss eine öffentlich lesbare http(s)-URL sein, wenn `fps` weggelassen wird, da ihre Bildrate gelesen wird, bevor die Aufgabe gesendet wird.

Generiert aus dem Schema, das Router unter `GET /v2/models/pruna/p-video-upscale/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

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
        "target": "1080p",
        "video": "https://example.com/source.mp4"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/pruna/p-video-upscale/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/pruna/p-video-upscale/code)

[P Video 2](https://docs.comfy.org/de/development/comfy-router/models/pruna/p-video-2/code)[Arrow 2.5 Edit SVG](https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2-5-edit-svg/code)
