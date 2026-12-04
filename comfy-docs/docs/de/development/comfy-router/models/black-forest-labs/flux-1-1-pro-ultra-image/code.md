---
url: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code/
title: Flux 1.1 Pro Ultra Image mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:57.938368+00:00
---

# Flux 1.1 Pro Ultra Image mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code/

## Auf dieser Seite

Nach oben

  * Schnellstart
  * Bevor Sie live gehen



Black Forest Labs

# Flux 1.1 Pro Ultra Image mit Comfy Router verwenden

Seite kopierenSeite kopieren

Python-, TypeScript- und cURL-Snippets für FLUX 1.1 [pro] Ultra und FLUX 1.1 [pro] über Comfy Router, dazu Anfragefelder und Ergebnisstruktur

Seite kopierenSeite kopieren

API-Referenz für Flux 1.1 Pro Ultra Image. FLUX 1.1 [pro] ist ein Text zu Bild-Modell von Black Forest Labs. Der Ultra-Modus generiert Bilder mit bis zu 4 MP Auflösung. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. Wählen Sie das Modell aus, das Sie aufrufen möchten. Alles unten, von den Snippets bis zum Schema und den Beispielen, richtet sich nach Ihrer Wahl.

  * FLUX 1.1 [pro] Ultra

  * FLUX 1.1 [pro]




**Modell-ID:** `bfl/flux-pro-1.1-ultra`**Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "bfl/flux-pro-1.1-ultra",
                {
                    "prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "aspect_ratio": "16:9",
                    "raw": False,
                },
            )
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    type Result = { result: { sample: string } };
    const result = await comfy.models.run<Result>("bfl/flux-pro-1.1-ultra", {
      prompt: "a single red maple leaf on a plain white background, studio lighting",
      aspect_ratio: "16:9",
      raw: false,
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"aspect_ratio\": \"16:9\", \"raw\": false}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) führt durch Status, Abbruch und Abholung.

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
                "bfl/flux-pro-1.1-ultra",
                {
                    "prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "aspect_ratio": "16:9",
                    "raw": False,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei die vom Server genannte Retry-After-Zeit ab.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    type Result = { result: { sample: string } };
    const handle = await comfy.models.submit<Result>("bfl/flux-pro-1.1-ultra", {
      prompt: "a single red maple leaf on a plain white background, studio lighting",
      aspect_ratio: "16:9",
      raw: false,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei die vom Server genannte Retry-After-Zeit ab.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"aspect_ratio\": \"16:9\", \"raw\": false}"
    
    # 2. Fragen Sie ab, bis der Status COMPLETED ist, und warten Sie dabei die in jeder Antwort genannten Retry-After-Sekunden ab.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1-ultra/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"16:9\""

Seitenverhältnis des Bildes zwischen 21:9 und 9:21, z. B. 16:9.

image_prompt

string

Optionales base64-kodiertes Bild zum Remixen.

image_prompt_strength

number

Standard:"0.1"

Überblendung zwischen Prompt und Bild-Prompt, von 0 (nur Prompt) bis 1 (nur Bild-Prompt).Bereich: `0` bis `1`

output_format

string

Standard:"\"jpeg\""

Format des Ausgabebildes.Mögliche Werte: `jpeg`, `png`, `webp`

prompt

string

erforderlich

Text-Prompt für die Bildgenerierung.

prompt_upsampling

boolean

Standard:"false"

Ob der Prompt hochgesampelt werden soll. Wenn aktiv, wird der Prompt automatisch für eine kreativere Generierung verändert.

raw

boolean

Standard:"false"

Generiert weniger stark verarbeitete, natürlicher wirkende Bilder.

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderation von Eingabe und Ausgabe, zwischen 0 (am strengsten) und 6 (am wenigsten streng).Bereich: `0` bis `6`

seed

integer

Optionaler Seed für Reproduzierbarkeit. Wenn er weggelassen wird, wird ein zufälliger Seed verwendet.

webhook_secret

string

Optionales Secret zur Prüfung der Webhook-Signatur.

webhook_url

string (uri)

URL zum Empfang von Webhook-Benachrichtigungen.Format: `uri`

Generiert aus dem Schema, das Router unter `GET /v2/models/bfl/flux-pro-1.1-ultra/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cost

number

Vom Anbieter gemeldete Kosten in Credits, befüllt, sobald die Aufgabe Ready ist.Format: `float`

id

string

erforderlich

BFL-Aufgabenkennung.

progress

number

Optionaler, von BFL gemeldeter Fortschritt der Generierung.Bereich: `0` bis `1`Format: `float`

result

object

erforderlich

Die abgeschlossene Generierung. Hier nicht nullable: Der `required`-Eintrag dieser Komponente ist das Versprechen, dass ein `200` das Ergebnis enthält, und ein nullable `result` würde das auf eine Prüfung auf Schlüsselpräsenz reduzieren.

result.cost

number

Vom Anbieter gemeldete Kosten der Generierung. Das ist BFLs Zahl, nicht die Abbuchung von Comfy.Format: `double`

result.duration

number

Vom Anbieter gemeldete Dauer der Generierung in Sekunden.Format: `double`

result.end_time

number

Vom Anbieter gemeldeter Abschlusszeitpunkt der Generierung, in Sekunden seit der Unix-Epoche. `double` aus demselben Grund wie bei `start_time`.Format: `double`

result.prompt

string

Der Prompt, mit dem die Generierung tatsächlich ausgeführt wurde, nach einem eventuellen Prompt-Upsampling.

result.sample

string (uri)

Signierte URL für das generierte Asset. Router hostet das Asset auf Comfy-Speicher neu und schreibt dieses Feld neu, daher ist es normalerweise eine von Comfy gehostete URL, die bis zu 24 Stunden gültig ist: beim Ausstellen für 24 Stunden signiert und aus einem 23-Stunden-Memo erneut ausgegeben, sodass eine spätere Abfrage eine URL zurückgeben kann, die nur noch eine Stunde gültig ist; ein Blatt, dessen Re-Hosting nicht durchgeführt werden konnte, behält stattdessen BFLs eigene kurzlebige Auslieferungs-URL, etwa zwei Stunden für Video und etwa zehn Minuten für Bilder. In jedem Fall läuft der Link ab, laden Sie das Asset daher herunter, anstatt die URL zu speichern.Format: `uri`

result.seed

integer

Der Seed, den die Generierung verwendet hat, ob angegeben oder vom Anbieter gewählt. Als `int64` deklariert, weil BFL Seeds über 2^31 zurückgibt (z. B. 2784347701), die ein unformatiertes `integer` in vielen SDK-Generatoren als 32-Bit-Feld erzeugt.Format: `int64`

result.start_time

number

Vom Anbieter gemeldeter Startzeitpunkt der Generierung, in Sekunden seit der Unix-Epoche. `double`, nicht `float`: Der float32-Abstand nahe einem heutigen Epochenwert beträgt ~128 Sekunden, was die gesamte Spanne einer Generierung auf einen einzigen dekodierten Wert zusammenfallen lässt.Format: `double`

status

string

erforderlich

Aufgabenstatus: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error oder Task not found.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "a single red maple leaf on a plain white background, studio lighting",
      "aspect_ratio": "16:9",
      "raw": false
    }
    

### Ausgaben
    
    
    {
      "id": "0a1b2c3d-...",
      "status": "Ready",
      "result": {
        "sample": "https://.../out.jpeg",
        "prompt": "a single red maple leaf on a plain white background, studio lighting",
        "seed": 1234567890
      }
    }
    

Die URL ist temporär. Laden Sie das Bild umgehend herunter, wenn Sie es behalten möchten.

**Modell-ID:** `bfl/flux-pro-1.1`**Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/flux-pro-1.1`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "bfl/flux-pro-1.1",
                {
                    "prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "width": 1024,
                    "height": 768,
                },
            )
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    type Result = { result: { sample: string } };
    const result = await comfy.models.run<Result>("bfl/flux-pro-1.1", {
      prompt: "a single red maple leaf on a plain white background, studio lighting",
      width: 1024,
      height: 768,
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"width\": 1024, \"height\": 768}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/flux-pro-1.1/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) führt durch Status, Abbruch und Abholung.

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
                "bfl/flux-pro-1.1",
                {
                    "prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "width": 1024,
                    "height": 768,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei die vom Server genannte Retry-After-Zeit ab.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    type Result = { result: { sample: string } };
    const handle = await comfy.models.submit<Result>("bfl/flux-pro-1.1", {
      prompt: "a single red maple leaf on a plain white background, studio lighting",
      width: 1024,
      height: 768,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei die vom Server genannte Retry-After-Zeit ab.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"width\": 1024, \"height\": 768}"
    
    # 2. Fragen Sie ab, bis der Status COMPLETED ist, und warten Sie dabei die in jeder Antwort genannten Retry-After-Sekunden ab.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-pro-1.1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/bfl/flux-pro-1.1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

height

integer

Standard:"768"

Höhe des generierten Bildes in Pixeln. Muss ein Vielfaches von 32 sein.Bereich: `256` bis `1440`

image_prompt

string

Optionales base64-kodiertes Bild zur Verwendung mit FLUX Redux.

output_format

string

Standard:"\"jpeg\""

Format des Ausgabebildes.Mögliche Werte: `jpeg`, `png`, `webp`

prompt

string

erforderlich

Text-Prompt für die Bildgenerierung.

prompt_upsampling

boolean

Standard:"false"

Ob der Prompt hochgesampelt werden soll. Wenn aktiv, wird der Prompt automatisch für eine kreativere Generierung verändert.

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderation von Eingabe und Ausgabe, zwischen 0 (am strengsten) und 6 (am wenigsten streng).Bereich: `0` bis `6`

seed

integer

Optionaler Seed für Reproduzierbarkeit. Wenn er weggelassen wird, wird ein zufälliger Seed verwendet.

webhook_secret

string

Optionales Secret zur Prüfung der Webhook-Signatur.

webhook_url

string (uri)

URL zum Empfang von Webhook-Benachrichtigungen.Format: `uri`

width

integer

Standard:"1024"

Breite des generierten Bildes in Pixeln. Muss ein Vielfaches von 32 sein.Bereich: `256` bis `1440`

Generiert aus dem Schema, das Router unter `GET /v2/models/bfl/flux-pro-1.1/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cost

number

Vom Anbieter gemeldete Kosten in Credits, befüllt, sobald die Aufgabe Ready ist.Format: `float`

id

string

erforderlich

BFL-Aufgabenkennung.

progress

number

Optionaler, von BFL gemeldeter Fortschritt der Generierung.Bereich: `0` bis `1`Format: `float`

result

object

erforderlich

Die abgeschlossene Generierung. Hier nicht nullable: Der `required`-Eintrag dieser Komponente ist das Versprechen, dass ein `200` das Ergebnis enthält, und ein nullable `result` würde das auf eine Prüfung auf Schlüsselpräsenz reduzieren.

result.cost

number

Vom Anbieter gemeldete Kosten der Generierung. Das ist BFLs Zahl, nicht die Abbuchung von Comfy.Format: `double`

result.duration

number

Vom Anbieter gemeldete Dauer der Generierung in Sekunden.Format: `double`

result.end_time

number

Vom Anbieter gemeldeter Abschlusszeitpunkt der Generierung, in Sekunden seit der Unix-Epoche. `double` aus demselben Grund wie bei `start_time`.Format: `double`

result.prompt

string

Der Prompt, mit dem die Generierung tatsächlich ausgeführt wurde, nach einem eventuellen Prompt-Upsampling.

result.sample

string (uri)

Signierte URL für das generierte Asset. Router hostet das Asset auf Comfy-Speicher neu und schreibt dieses Feld neu, daher ist es normalerweise eine von Comfy gehostete URL, die bis zu 24 Stunden gültig ist: beim Ausstellen für 24 Stunden signiert und aus einem 23-Stunden-Memo erneut ausgegeben, sodass eine spätere Abfrage eine URL zurückgeben kann, die nur noch eine Stunde gültig ist; ein Blatt, dessen Re-Hosting nicht durchgeführt werden konnte, behält stattdessen BFLs eigene kurzlebige Auslieferungs-URL, etwa zwei Stunden für Video und etwa zehn Minuten für Bilder. In jedem Fall läuft der Link ab, laden Sie das Asset daher herunter, anstatt die URL zu speichern.Format: `uri`

result.seed

integer

Der Seed, den die Generierung verwendet hat, ob angegeben oder vom Anbieter gewählt. Als `int64` deklariert, weil BFL Seeds über 2^31 zurückgibt (z. B. 2784347701), die ein unformatiertes `integer` in vielen SDK-Generatoren als 32-Bit-Feld erzeugt.Format: `int64`

result.start_time

number

Vom Anbieter gemeldeter Startzeitpunkt der Generierung, in Sekunden seit der Unix-Epoche. `double`, nicht `float`: Der float32-Abstand nahe einem heutigen Epochenwert beträgt ~128 Sekunden, was die gesamte Spanne einer Generierung auf einen einzigen dekodierten Wert zusammenfallen lässt.Format: `double`

status

string

erforderlich

Aufgabenstatus: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error oder Task not found.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "a single red maple leaf on a plain white background, studio lighting",
      "width": 1024,
      "height": 768
    }
    

### Ausgaben
    
    
    {
      "id": "0a1b2c3d-...",
      "status": "Ready",
      "result": {
        "sample": "https://.../out.jpeg",
        "prompt": "a single red maple leaf on a plain white background, studio lighting",
        "seed": 1234567890
      }
    }
    

Die URL ist temporär. Laden Sie das Bild umgehend herunter, wenn Sie es behalten möchten.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code)

[Erase V1](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/erase-v1/code)[FLUX.1 Kontext](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-1-kontext/code)
