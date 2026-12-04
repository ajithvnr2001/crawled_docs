---
url: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-1-image/code/
title: FLUX 3.1 Image mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:58.193935+00:00
---

# FLUX 3.1 Image mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-1-image/code/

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



Black Forest Labs

# FLUX 3.1 Image mit Comfy Router verwenden

Seite kopierenSeite kopieren

bfl/flux-3.1-image über Comfy Router aufrufen: Endpoint, Anfrage-Form und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `bfl/flux-3.1-image`, bereitgestellt von Comfy Router von Black Forest Labs. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `bfl/flux-3.1-image` **Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/flux-3.1-image`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "bfl/flux-3.1-image",
            {
                "aspect_ratio": "16:9",
                "mode": "fast",
                "prompt": "A red fox in a snowy forest",
                "resolution": "1MP",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("bfl/flux-3.1-image", {
      aspect_ratio: "16:9",
      mode: "fast",
      prompt: "A red fox in a snowy forest",
      resolution: "1MP",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-image \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"mode\": \"fast\", \"prompt\": \"A red fox in a snowy forest\", \"resolution\": \"1MP\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "bfl/flux-3.1-image",
                {
                    "aspect_ratio": "16:9",
                    "mode": "fast",
                    "prompt": "A red fox in a snowy forest",
                    "resolution": "1MP",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("bfl/flux-3.1-image", {
      aspect_ratio: "16:9",
      mode: "fast",
      prompt: "A red fox in a snowy forest",
      resolution: "1MP",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"mode\": \"fast\", \"prompt\": \"A red fox in a snowy forest\", \"resolution\": \"1MP\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"auto\""

Ausgabeseitenverhältnis: auto, match_first_image, 21:9, 2:1, 16:9, 3:2, 7:5, 4:3, 5:4, 1:1, 4:5, 3:4, 5:7, 2:3, 9:16, 1:2 oder 9:21. auto wählt ein Seitenverhältnis aus dem Prompt; match_first_image behält den Bildausschnitt des ersten Bildes bei.

bounding_boxes

object[]

Bis zu 32 Rechtecke, die angeben, wohin Dinge gehören. Jedes Rechteck ist [top, left, bottom, right] als Anteile des Bildes von der linken oberen Ecke aus. Verwenden Sie bbox, um ein Objekt in einem neuen Bild zu platzieren, oder src_bbox und tgt_bbox mit from, um ein Objekt in einer Bearbeitung zu verschieben.

bounding_boxes[].bbox

number[]

Wohin ein neues Objekt in der Ausgabe gelangt.

bounding_boxes[].desc

string

Kurze Beschreibung des Objekts.

bounding_boxes[].from

string

Aus welchem Bild das Objekt stammt: ref_image_0 für das erste Bild in images, ref_image_1 für das zweite und so weiter, oder target für ein neues Objekt.

bounding_boxes[].id

string

Optionaler Name für das Rechteck.

bounding_boxes[].src_bbox

number[]

Wo sich das Objekt derzeit befindet, in dem Bild, das from benennt.

bounding_boxes[].tgt_bbox

number[]

Wohin das Objekt in der Ausgabe gelangt.

grounding

string

Standard:"\"off\""

Ermöglicht dem Modell, vor der Generierung das Web nach Referenzbildern und Fakten zu durchsuchen: off sucht nie, auto entscheidet pro Anfrage, force sucht immer.Mögliche Werte: `off`, `auto`, `force`

height

integer

Exakte Ausgabenhöhe in Pixeln. Zusammen mit width festlegen; das Paar überschreibt aspect_ratio und resolution, bis zu 16 MP und 8:1.Bereich: `1` bis `…`

images

string | string[]

Ein bis zehn Referenzbilder, die der Prompt bearbeitet oder aus denen er schöpft, jeweils eine http(s)-URL oder ein Base64-String, höchstens 20 MB pro Bild. Ein einzelner String wird als Liste mit einem Element behandelt. Mit einer Maske höchstens neun.

mask

string

Eine Schwarz-Weiß-Maske für eine lokale Bearbeitung des ersten Bildes in images, als http(s)-URL oder Base64-String, im Seitenverhältnis des ersten Bildes. Weiße Bereiche können sich ändern; schwarze Bereiche bleiben, wie sie sind.

mode

string

Standard:"\"quality\""

fast kostet weniger und ist für Volumen ausgelegt; quality ist besser bei Typografie, Konsistenz über viele Referenzen und feine Details. Beide Modi verwenden dieselben Felder.Mögliche Werte: `fast`, `quality`

output_format

string

Standard:"\"jpeg\""

Ausgabe-Bildformat.Mögliche Werte: `jpeg`, `png`

prompt

string

erforderlich

Textbeschreibung des zu generierenden Bildes oder der auf die Referenzbilder anzuwendenden Bearbeitung.

resolution

string

Ausgabegröße: eine Megapixel-Anzahl (1MP, 2MP, 4MP, 8MP, 12MP, 16MP), eine quadratäquivalente Größe (1k, 2k, 4k) oder eine Videogröße (hd, fhd, qhd, uhd, die auch das Seitenverhältnis festlegt). Der Preis richtet sich nach der Ausgabegröße. Erforderlich, sofern width und height nicht festgelegt sind. auto und match_first_image werden derzeit mit einem 400 abgelehnt, weil BFL sie beim Einreichen der Aufgabe mit dem 16-MP-Tarif berechnet.

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderation von Eingaben und Ausgaben, 0 ist am strengsten, bis zu der für die Organisation genehmigten Stufe.Bereich: `0` bis `…`

user

string

Optionale Kennung des Endbenutzers für eine Plattform, die ihre eigenen Benutzer bedient.

version

string

Standard:"\"latest\""

Endpunktversion. latest ist während des Early Access die einzige Option.

width

integer

Exakte Ausgabebreite in Pixeln. Zusammen mit height festlegen; das Paar überschreibt aspect_ratio und resolution, bis zu 16 MP und 8:1.Bereich: `1` bis `…`

Generiert aus dem Schema, das Router unter `GET /v2/models/bfl/flux-3.1-image/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cost

number

Vom Anbieter gemeldete Kosten in Credits, befüllt, sobald die Aufgabe den Status Ready erreicht hat.Format: `float`

id

string

erforderlich

BFL-Aufgabenkennung.

progress

number

Optionaler Generierungsfortschritt, gemeldet von BFL.Bereich: `0` bis `1`Format: `float`

result

object

erforderlich

Die abgeschlossene Generierung. Hier nicht nullbar: Der `required`-Eintrag dieser Komponente verspricht, dass ein `200` das Ergebnis enthält, und ein nullbares `result` würde dies auf eine Prüfung der Schlüsselpräsenz reduzieren.

result.cost

number

Vom Anbieter gemeldete Kosten der Generierung. Dies ist die Zahl von BFL, nicht die Abbuchung von Comfy.Format: `double`

result.duration

number

Vom Anbieter gemeldete Dauer der Generierung in Sekunden.Format: `double`

result.end_time

number

Vom Anbieter gemeldete Abschlusszeit der Generierung in Sekunden seit der Unix-Epoche. `double` aus demselben Grund wie bei `start_time`.Format: `double`

result.prompt

string

Der Prompt, mit dem die Generierung tatsächlich ausgeführt wurde, nach einem etwaigen Prompt-Upsampling.

result.sample

string (uri)

Signierte URL für das generierte Asset. Der Router hostet das Asset erneut im Comfy-Speicher und schreibt dieses Feld um, sodass es normalerweise eine von Comfy gehostete URL ist, die bis zu 24 Stunden gültig ist: beim Ausstellen für 24 Stunden signiert und aus einem 23-Stunden-Memo erneut ausgeliefert, sodass eine spätere Abfrage eine URL zurückgeben kann, die nur noch eine Stunde gültig ist. Ein Leaf, dessen erneutes Hosting nicht durchgeführt werden konnte, behält stattdessen BFLs eigene kurzlebige Auslieferungs-URL: etwa zwei Stunden für Video, etwa zehn Minuten für Bilder. In jedem Fall läuft der Link ab, daher sollten Sie das Asset herunterladen, anstatt die URL zu speichern.Format: `uri`

result.seed

integer

Der Seed, den die Generierung verwendet hat, ob bereitgestellt oder vom Anbieter gewählt. Als `int64` deklariert, weil BFL Seeds über 2^31 zurückgibt (z. B. 2784347701), die ein unformatiertes `integer` in vielen SDK-Generatoren als 32-Bit-Feld erzeugt.Format: `int64`

result.start_time

number

Vom Anbieter gemeldete Startzeit der Generierung in Sekunden seit der Unix-Epoche. `double`, nicht `float`: Die float32-Auflösung nahe einem heutigen Epochenwert beträgt ~128 Sekunden, wodurch die gesamte Zeitspanne einer Generierung auf einen einzigen dekodierten Wert zusammenfällt.Format: `double`

status

string

erforderlich

Aufgabenstatus: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error oder Task not found.

## Beispiele

### Eingaben
    
    
    {
      "aspect_ratio": "16:9",
      "mode": "fast",
      "prompt": "A red fox in a snowy forest",
      "resolution": "1MP"
    }
    

### Ausgaben
    
    
    {
      "cost": null,
      "id": "b2e0c1a4-0f2f-4a55-9f2e-2f9a1c0d4e77",
      "progress": null,
      "result": {
        "cost": null,
        "duration": 3.4,
        "end_time": 1767225603.4,
        "prompt": "A watercolor painting of a lighthouse at dawn, soft light on the water",
        "sample": "https://example.invalid/bfl/flux-pro-1.1/sample.png",
        "seed": 2784347701,
        "start_time": 1767225600
      },
      "status": "Ready"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/black-forest-labs/flux-3-1-image/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/black-forest-labs/flux-3-1-image/code)

[FLUX 2 Pro](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-2-pro/code)[FLUX 3 Image](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-image/code)
