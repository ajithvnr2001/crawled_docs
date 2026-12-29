---
url: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-1-image/code/
title: FLUX 3.1 Image mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:05.318590+00:00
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

Rufen Sie bfl/flux-3.1-image über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `bfl/flux-3.1-image`, bereitgestellt über Comfy Router von Black Forest Labs. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `bfl/flux-3.1-image` **Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/flux-3.1-image`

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
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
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
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "bfl/flux-3.1-image",
                {
                    "aspect_ratio": "16:9",
                    "mode": "fast",
                    "prompt": "A red fox in a snowy forest",
                    "resolution": "1MP",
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
    const handle = await comfy.models.submit("bfl/flux-3.1-image", {
      aspect_ratio: "16:9",
      mode: "fast",
      prompt: "A red fox in a snowy forest",
      resolution: "1MP",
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
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"mode\": \"fast\", \"prompt\": \"A red fox in a snowy forest\", \"resolution\": \"1MP\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-image/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"auto\""

Seitenverhältnis der Ausgabe: auto, match_first_image, 21:9, 2:1, 16:9, 3:2, 7:5, 4:3, 5:4, 1:1, 4:5, 3:4, 5:7, 2:3, 9:16, 1:2 oder 9:21. auto wählt ein Seitenverhältnis anhand des Prompts; match_first_image behält den Bildausschnitt des ersten Bildes bei.

bounding_boxes

object[]

Bis zu 32 Rechtecke, die angeben, wohin die Dinge gehören. Jedes Rechteck ist [top, left, bottom, right] als Bruchteile des Bildes von der oberen linken Ecke aus. Verwenden Sie bbox, um ein Objekt in einem neuen Bild zu platzieren, oder src_bbox und tgt_bbox mit from, um ein Objekt in einer Bearbeitung zu verschieben.

bounding_boxes[].bbox

number[]

Wohin ein neues Objekt in der Ausgabe platziert wird, bei einer Anfrage ohne Bilder. Verwende bei Anfragen mit Bildern stattdessen `from`, `src_bbox` und `tgt_bbox`.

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

Wo sich das Objekt jetzt befindet, in dem Bild, das `from` angibt. Lass es weg, wenn `from` den Wert `target` hat: Ein neues Objekt hat noch keine aktuelle Position.

bounding_boxes[].tgt_bbox

number[]

Wohin das Objekt in der Ausgabe platziert wird.

grounding

string

Standard:"\"off\""

Ermöglicht dem Modell, vor der Generierung im Web nach Referenzbildern und Fakten zu suchen: off sucht nie, auto entscheidet pro Anfrage, force sucht immer.Mögliche Werte: `off`, `auto`, `force`

height

integer

Genaue Ausgabehöhe in Pixeln. Zusammen mit der Breite festlegen; das Paar überschreibt aspect_ratio und Auflösung, bis zu 16 MP und 8:1.Bereich: `1` bis `…`

images

string | string[]

Ein bis zehn Referenzbilder, die der Prompt bearbeitet oder aus denen er schöpft, jeweils eine http(s)-URL oder ein Base64-String, jeweils höchstens 20 MB. Ein einzelner String wird als Liste mit einem Element behandelt. Mit einer Maskierung sind es höchstens neun.

mask

string

Eine Schwarz-Weiß-Maskierung für eine lokale Bearbeitung des ersten Bildes in der Bilder-Liste, als http(s)-URL oder Base64-String, im Seitenverhältnis des ersten Bildes. Weiße Bereiche können sich ändern; schwarze Bereiche bleiben unverändert.

mode

string

Standard:"\"quality\""

fast kostet weniger und ist auf hohes Aufkommen ausgelegt; quality ist besser bei Typografie, Konsistenz über viele Referenzen hinweg und feinen Details. Beide Modi verwenden dieselben Felder.Mögliche Werte: `fast`, `quality`

output_format

string

Standard:"\"jpeg\""

Bildformat der Ausgabe.Mögliche Werte: `jpeg`, `png`

prompt

string

erforderlich

Textbeschreibung des zu generierenden Bildes oder der Bearbeitung, die auf die Referenzbilder angewendet werden soll.

resolution

string

Ausgabegröße: eine Megapixel-Anzahl (1MP, 2MP, 4MP, 8MP, 12MP, 16MP), eine quadratäquivalente Größe (1k, 2k, 4k) oder eine Videogröße (hd, fhd, qhd, uhd, die auch das Seitenverhältnis festlegt). Der Preis richtet sich nach der Ausgabegröße. Erforderlich, sofern Breite und Höhe nicht festgelegt sind. auto und match_first_image werden vorerst mit einem 400 abgelehnt, da BFL sie beim Absenden des Auftrags mit dem 16MP-Tarif berechnet.

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderation von Eingaben und Ausgaben, wobei 0 am strengsten ist. BFL dokumentiert ein Maximum von 4, sofern es für die Organisation keine höhere Stufe genehmigt hat.Bereich: `0` bis `…`

user

string

Optionale Kennung des Endbenutzers für eine Plattform, die ihre eigenen Benutzer bedient.

version

string

Standard:"\"latest\""

Endpunktversion. latest ist während der Early-Access-Phase die einzige Option.

width

integer

Exakte Ausgabebreite in Pixeln. Wird zusammen mit der Höhe festgelegt; das Paar überschreibt aspect_ratio und Auflösung, bis zu 16 MP und 8:1.Bereich: `1` bis `…`

Generiert aus dem Schema, das Router unter `GET /v2/models/bfl/flux-3.1-image/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cost

number

Die vom Anbieter gemeldeten Kosten in Credits, eingetragen, sobald die Aufgabe den Status „Bereit“ erreicht.Format: `float`

id

string

erforderlich

BFL-Aufgabenkennung.

progress

number

Optionaler Generierungsfortschritt, den BFL meldet.Bereich: `0` bis `1`Format: `float`

result

object

erforderlich

Die abgeschlossene Generierung. Hier nicht nullable: Der `required`-Eintrag dieser Komponente ist ein Versprechen, dass ein `200` das Ergebnis enthält, und ein nullable `result` würde dies auf eine Prüfung der Schlüsselpräsenz reduzieren.

result.cost

number

Die vom Anbieter gemeldeten Kosten der Generierung. Dies ist der Wert von BFL, nicht die Abbuchung von Comfy.Format: `double`

result.duration

number

Vom Anbieter gemeldete Generierungsdauer in Sekunden.Format: `double`

result.end_time

number

Vom Anbieter gemeldete Abschlusszeit der Generierung, in Sekunden seit der Unix-Epoche. `double` aus demselben Grund wie bei `start_time`.Format: `double`

result.prompt

string

Der Prompt, mit dem die Generierung tatsächlich ausgeführt wurde, nach einem eventuellen Prompt-Upsampling.

result.sample

string (uri)

Signierte URL für das generierte Asset. Der Router hostet das Asset erneut auf dem Comfy-Speicher und schreibt dieses Feld um. Daher ist es normalerweise eine von Comfy gehostete URL, die bis zu 24 Stunden gültig ist: Bei der Ausstellung wird sie für 24 Stunden signiert und aus einem 23-Stunden-Memo erneut ausgegeben, sodass eine spätere Abfrage eine URL zurückgeben kann, bei der nur noch eine Stunde verbleibt. Ein Leaf, dessen Re-Hosting nicht durchgeführt werden konnte, behält stattdessen BFLs eigene kurzlebige Auslieferungs-URL: etwa zwei Stunden für Video, etwa zehn Minuten für Bilder. In jedem Fall läuft der Link ab. Laden Sie das Asset daher herunter, statt die URL zu speichern.Format: `uri`

result.seed

integer

Der Seed, den die Generierung verwendet hat, egal ob übergeben oder vom Anbieter gewählt. Als `int64` deklariert, weil BFL Seeds oberhalb von 2^31 zurückgibt (z. B. 2784347701), die ein unformatiertes `integer` in vielen SDK-Generatoren als 32-Bit-Feld erzeugt.Format: `int64`

result.start_time

number

Vom Anbieter gemeldete Startzeit der Generierung, in Sekunden seit der Unix-Epoche. `double`, nicht `float`: Der float32-Abstand nahe einem heutigen Epochenwert beträgt ~128 Sekunden, wodurch die gesamte Zeitspanne einer Generierung auf einen einzigen dekodierten Wert zusammenfällt.Format: `double`

status

string

erforderlich

Task-Status: Ausstehend, Reasoning, Generierend, Bereit, Anfrage moderiert, Inhalt moderiert, Fehler oder Aufgabe nicht gefunden.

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

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 29. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/black-forest-labs/flux-3-1-image/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/black-forest-labs/flux-3-1-image/code)

[FLUX 2 Pro](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-2-pro/code)[FLUX 3.1 Video](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-1-video/code)
