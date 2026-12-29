---
url: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-1-video/code/
title: FLUX 3.1 Video mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:05.061820+00:00
---

# FLUX 3.1 Video mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-1-video/code/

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

# FLUX 3.1 Video mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie bfl/flux-3.1-video über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `bfl/flux-3.1-video`, bereitgestellt über Comfy Router von Black Forest Labs. **Eingabe:** Text, Bild, Video, Audio · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `bfl/flux-3.1-video` **Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/flux-3.1-video`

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
            "bfl/flux-3.1-video",
            {
                "aspect_ratio": "16:9",
                "duration": 5,
                "mode": "fast",
                "prompt": "A slow dolly shot through a rain-soaked neon street at night",
                "resolution": "hd",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("bfl/flux-3.1-video", {
      aspect_ratio: "16:9",
      duration: 5,
      mode: "fast",
      prompt: "A slow dolly shot through a rain-soaked neon street at night",
      resolution: "hd",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"mode\": \"fast\", \"prompt\": \"A slow dolly shot through a rain-soaked neon street at night\", \"resolution\": \"hd\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "bfl/flux-3.1-video",
                {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "mode": "fast",
                    "prompt": "A slow dolly shot through a rain-soaked neon street at night",
                    "resolution": "hd",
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
    const handle = await comfy.models.submit("bfl/flux-3.1-video", {
      aspect_ratio: "16:9",
      duration: 5,
      mode: "fast",
      prompt: "A slow dolly shot through a rain-soaked neon street at night",
      resolution: "hd",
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
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"mode\": \"fast\", \"prompt\": \"A slow dolly shot through a rain-soaked neon street at night\", \"resolution\": \"hd\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"auto\""

Ausgabe-Seitenverhältnis: auto, 21:9, 2:1, 16:9, 4:3, 1:1, 3:4, 9:16 oder 9:21. auto lässt BFL anhand des Prompts und aller Eingänge auswählen.

duration

integer

erforderlich

Videodauer in ganzen Sekunden, 5 bis 20. Der Preis gilt pro Sekunde der Ausgabe. Erforderlich: auto und eine fehlende Dauer werden vorerst mit einem 400 abgelehnt, da BFL sie beim Absenden der Aufgabe zum 20-Sekunden-Tarif berechnet.Bereich: `5` bis `20`

mode

string

Standard:"\"quality\""

quality liefert das beste Ergebnis, besonders bei Referenzen; fast liefert früher ein Ergebnis und kostet weniger pro Sekunde. Beide Modi verwenden dieselben Felder.Mögliche Werte: `quality`, `fast`

prompt

string

erforderlich

Textbeschreibung des Videos. Verweisen Sie auf Referenzen nach Typ und Reihenfolge: IMAGE_1, VIDEO_1, AUDIO_1.

references

object[]

Ein bis acht Referenzeingänge: Bilder, Videos oder Audio. Eine Anfrage mit Referenzen wird zum Referenz-zu-Video-Tarif abgerechnet, der auch Videobearbeitungen abdeckt. Bilder und Audio bis 20 MB, MP4-Videos bis 50 MB. Audio darf höchstens 60 Sekunden lang sein, und von einem Video werden nur die ersten 20 Sekunden verwendet. Kann nicht mit `start_frame` kombiniert werden.

references[].base64

string

Die Medien als rohes Base64 oder als Data-URI. Rohes Base64-Audio wird als WAV gelesen; der Medientyp einer Data-URI legt das Audioformat fest.

references[].type

string

erforderlich

Die Art des Mediums.Mögliche Werte: `image`, `video`, `audio`

references[].url

string

Öffentliche http(s)-URL der Mediendatei.

resolution

string

Standard:"\"hd\""

Auflösungsklasse: hd, fhd, qhd (2K) oder uhd (4K). Der Preis pro Sekunde richtet sich nach der Klasse. Die genauen Abmessungen sind Vielfache von 32 und variieren mit dem Seitenverhältnis.Mögliche Werte: `hd`, `fhd`, `qhd`, `uhd`

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderation von Eingaben und Ausgaben, wobei 0 am strengsten ist. BFL dokumentiert ein Maximum von 4, sofern es für die Organisation keine höhere Stufe genehmigt hat.Bereich: `0` bis `…`

start_frame

string

Nur Bild zu Video. Das Startbild des Videos, ein JPEG-, PNG- oder WebP-Bild als http(s)-URL oder Base64-String, maximal 20 MB. Kann nicht mit Referenzen kombiniert werden.

user

string

Optionale Kennung des Endbenutzers für eine Plattform, die ihre eigenen Benutzer bedient.

version

string

Standard:"\"latest\""

Endpunktversion. Neueste liefert die aktuelle Version.

Generiert aus dem Schema, das Router unter `GET /v2/models/bfl/flux-3.1-video/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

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
      "duration": 5,
      "mode": "fast",
      "prompt": "A slow dolly shot through a rain-soaked neon street at night",
      "resolution": "hd"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/black-forest-labs/flux-3-1-video/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/black-forest-labs/flux-3-1-video/code)

[FLUX 3.1 Image](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-1-image/code)[FLUX 3 Image](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-image/code)
