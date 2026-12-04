---
url: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-1-kontext/code/
title: FLUX.1 Kontext mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:57.509482+00:00
---

# FLUX.1 Kontext mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-1-kontext/code/

## Auf dieser Seite

Nach oben

  * Schnellstart
  * Bevor Sie live gehen



Black Forest Labs

# FLUX.1 Kontext mit Comfy Router verwenden

Seite kopierenSeite kopieren

Python-, TypeScript- und cURL-Snippets für FLUX.1 Kontext Pro und Kontext Max über Comfy Router, plus Anfragefelder und Ergebnisformat

Seite kopierenSeite kopieren

API-Referenz für FLUX.1 Kontext. FLUX.1 Kontext ist das anweisungsgesteuerte Bildbearbeitungsmodell von Black Forest Labs: Sie senden ein Bild und eine Textanweisung und erhalten das bearbeitete Bild zurück, wobei der Rest der Szene erhalten bleibt. **Eingabe:** Bild, Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. Wählen Sie das Modell aus, das Sie aufrufen möchten. Alles Folgende, von den Snippets bis zum Schema und den Beispielen, richtet sich nach Ihrer Wahl.

  * Kontext Pro

  * Kontext Max




**Modell-ID:** `bfl/flux-kontext-pro`**Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/flux-kontext-pro`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    import base64
    from comfy_sdk import AsyncComfy
    
    with open("input.jpg", "rb") as f:
        input_image = base64.b64encode(f.read()).decode()
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "bfl/flux-kontext-pro",
                {
                    "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
                    "input_image": input_image,
                    "aspect_ratio": "1:1",
                },
            )
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    import { readFile } from "node:fs/promises";
    
    const inputImage = (await readFile("input.jpg")).toString("base64");
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    type Result = { result: { sample: string } };
    const result = await comfy.models.run<Result>("bfl/flux-kontext-pro", {
      prompt: "replace the background with a sunlit beach, keep the subject unchanged",
      input_image: inputImage,
      aspect_ratio: "1:1",
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    INPUT_IMAGE=$(base64 < input.jpg | tr -d '\n')
    
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-pro \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"replace the background with a sunlit beach, keep the subject unchanged\", \"input_image\": \"$INPUT_IMAGE\", \"aspect_ratio\": \"1:1\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/flux-kontext-pro/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereitsteht, aus diesem Prozess oder aus einem anderen. [In der Warteschlange abholen](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    import base64
    from comfy_sdk import AsyncComfy
    
    with open("input.jpg", "rb") as f:
        input_image = base64.b64encode(f.read()).decode()
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bfl/flux-kontext-pro",
                {
                    "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
                    "input_image": input_image,
                    "aspect_ratio": "1:1",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage wirft hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    import { readFile } from "node:fs/promises";
    
    const inputImage = (await readFile("input.jpg")).toString("base64");
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    type Result = { result: { sample: string } };
    const handle = await comfy.models.submit<Result>("bfl/flux-kontext-pro", {
      prompt: "replace the background with a sunlit beach, keep the subject unchanged",
      input_image: inputImage,
      aspect_ratio: "1:1",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    INPUT_IMAGE=$(base64 < input.jpg | tr -d '\n')
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url sowie cancel_url.
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-pro/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"replace the background with a sunlit beach, keep the subject unchanged\", \"input_image\": \"$INPUT_IMAGE\", \"aspect_ratio\": \"1:1\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-kontext-pro/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-pro/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Seitenverhältnis der Ausgabe zwischen 21:9 und 9:21, z. B. 16:9. Standardmäßig das Seitenverhältnis des Eingabebilds, wenn eines angegeben ist, andernfalls 1:1.

input_image

string

Zu bearbeitendes Bild, als base64-kodiertes Bild oder als http(s)-URL. Optional; ohne Angabe generiert das Modell allein aus dem Prompt.

input_image_2

string

Zusätzliches Referenzbild, base64-kodiert oder als http(s)-URL (experimentelle Mehrfachreferenz).

input_image_3

string

Zusätzliches Referenzbild, base64-kodiert oder als http(s)-URL (experimentelle Mehrfachreferenz).

input_image_4

string

Zusätzliches Referenzbild, base64-kodiert oder als http(s)-URL (experimentelle Mehrfachreferenz).

output_format

string

Standard:"\"png\""

Ausgabeformat des Bildes.Mögliche Werte: `jpeg`, `png`, `webp`

prompt

string

erforderlich

Text-Prompt, der die auf input_image anzuwendende Bearbeitung beschreibt, oder das zu generierende Bild, wenn kein input_image angegeben ist.

prompt_upsampling

boolean

Standard:"false"

Ob der Prompt hochgesampelt werden soll. Wenn aktiv, wird der Prompt automatisch für eine kreativere Generierung angepasst.

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderation von Eingabe und Ausgabe, zwischen 0 (am strengsten) und 6 (am wenigsten streng).Bereich: `0` bis `6`

seed

integer

Optionaler Seed für Reproduzierbarkeit. Wird er weggelassen, wird ein zufälliger Seed verwendet.

webhook_secret

string

Optionales Secret für die Verifizierung der Webhook-Signatur.

webhook_url

string (uri)

URL zum Empfang von Webhook-Benachrichtigungen.Format: `uri`

Generiert aus dem Schema, das Router unter `GET /v2/models/bfl/flux-kontext-pro/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cost

number

Vom Anbieter gemeldete Kosten in Credits, befüllt, sobald die Aufgabe den Status Ready hat.Format: `float`

id

string

erforderlich

Kennung der BFL-Aufgabe.

progress

number

Optionaler, von BFL gemeldeter Fortschritt der Generierung.Bereich: `0` bis `1`Format: `float`

result

object

erforderlich

Die abgeschlossene Generierung. Hier nicht nullable: Der `required`-Eintrag dieser Komponente ist das Versprechen, dass ein `200` das Ergebnis enthält, und ein nullable `result` würde dies auf eine Prüfung reduzieren, ob der Schlüssel vorhanden ist.

result.cost

number

Vom Anbieter gemeldete Kosten der Generierung. Dies ist BFLs Zahl, nicht die Abbuchung von Comfy.Format: `double`

result.duration

number

Vom Anbieter gemeldete Dauer der Generierung in Sekunden.Format: `double`

result.end_time

number

Vom Anbieter gemeldeter Abschlusszeitpunkt der Generierung in Sekunden seit der Unix-Epoche. `double` aus demselben Grund wie `start_time`.Format: `double`

result.prompt

string

Der Prompt, mit dem die Generierung tatsächlich lief, nach einem eventuellen Prompt-Upsampling.

result.sample

string (uri)

Signierte URL für das generierte Asset. Router hostet das Asset auf den Comfy-Speicher um und schreibt dieses Feld neu, daher ist es normalerweise eine von Comfy gehostete URL, die bis zu 24 Stunden gültig ist: beim Ausstellen für 24 Stunden signiert und aus einem 23-Stunden-Memo wiedergegeben, sodass eine spätere Abfrage eine URL zurückgeben kann, von der nur noch etwa eine Stunde übrig ist. Ein Leaf, dessen Re-Host nicht durchgeführt werden konnte, behält stattdessen BFLs eigene kurzlebige Auslieferungs-URL: etwa zwei Stunden für Video, etwa zehn Minuten für Bilder. So oder so läuft der Link ab, daher sollten Sie das Asset herunterladen, statt die URL zu speichern.Format: `uri`

result.seed

integer

Der Seed, den die Generierung verwendet hat, ob geliefert oder vom Anbieter gewählt. Als `int64` deklariert, weil BFL Seeds über 2^31 zurückgibt (z. B. 2784347701), die ein unformatiertes `integer` in vielen SDK-Generatoren als 32-Bit-Feld erzeugt.Format: `int64`

result.start_time

number

Vom Anbieter gemeldeter Startzeitpunkt der Generierung in Sekunden seit der Unix-Epoche. `double`, nicht `float`: Der float32-Abstand nahe einem heutigen Epochenwert liegt bei ~128 Sekunden, wodurch die gesamte Spanne einer Generierung auf einen einzigen dekodierten Wert zusammenfällt.Format: `double`

status

string

erforderlich

Task-Status: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error oder Task not found.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
      "input_image": "<base64 of input.jpg>",
      "aspect_ratio": "1:1"
    }
    

### Ausgaben
    
    
    {
      "id": "0a1b2c3d-...",
      "status": "Ready",
      "result": {
        "sample": "https://.../out.png",
        "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
        "seed": 1234567890
      }
    }
    

Die URL ist temporär. Laden Sie das Bild zeitnah herunter, wenn Sie es behalten möchten.

**Modell-ID:** `bfl/flux-kontext-max`**Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/flux-kontext-max`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    import base64
    from comfy_sdk import AsyncComfy
    
    with open("input.jpg", "rb") as f:
        input_image = base64.b64encode(f.read()).decode()
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "bfl/flux-kontext-max",
                {
                    "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
                    "input_image": input_image,
                    "aspect_ratio": "1:1",
                },
            )
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    import { readFile } from "node:fs/promises";
    
    const inputImage = (await readFile("input.jpg")).toString("base64");
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    type Result = { result: { sample: string } };
    const result = await comfy.models.run<Result>("bfl/flux-kontext-max", {
      prompt: "replace the background with a sunlit beach, keep the subject unchanged",
      input_image: inputImage,
      aspect_ratio: "1:1",
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    INPUT_IMAGE=$(base64 < input.jpg | tr -d '\n')
    
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-max \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"replace the background with a sunlit beach, keep the subject unchanged\", \"input_image\": \"$INPUT_IMAGE\", \"aspect_ratio\": \"1:1\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/flux-kontext-max/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereitsteht, aus diesem Prozess oder aus einem anderen. [In der Warteschlange abholen](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    import base64
    from comfy_sdk import AsyncComfy
    
    with open("input.jpg", "rb") as f:
        input_image = base64.b64encode(f.read()).decode()
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bfl/flux-kontext-max",
                {
                    "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
                    "input_image": input_image,
                    "aspect_ratio": "1:1",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage wirft hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("image:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    import { readFile } from "node:fs/promises";
    
    const inputImage = (await readFile("input.jpg")).toString("base64");
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    type Result = { result: { sample: string } };
    const handle = await comfy.models.submit<Result>("bfl/flux-kontext-max", {
      prompt: "replace the background with a sunlit beach, keep the subject unchanged",
      input_image: inputImage,
      aspect_ratio: "1:1",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.result.sample);
    
    
    
    INPUT_IMAGE=$(base64 < input.jpg | tr -d '\n')
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url sowie cancel_url.
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-max/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"replace the background with a sunlit beach, keep the subject unchanged\", \"input_image\": \"$INPUT_IMAGE\", \"aspect_ratio\": \"1:1\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-kontext-max/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/bfl/flux-kontext-max/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Seitenverhältnis der Ausgabe zwischen 21:9 und 9:21, z. B. 16:9. Standardmäßig das Seitenverhältnis des Eingabebilds, wenn eines angegeben ist, andernfalls 1:1.

input_image

string

Zu bearbeitendes Bild, als base64-kodiertes Bild oder als http(s)-URL. Optional; ohne Angabe generiert das Modell allein aus dem Prompt.

input_image_2

string

Zusätzliches Referenzbild, base64-kodiert oder als http(s)-URL (experimentelle Mehrfachreferenz).

input_image_3

string

Zusätzliches Referenzbild, base64-kodiert oder als http(s)-URL (experimentelle Mehrfachreferenz).

input_image_4

string

Zusätzliches Referenzbild, base64-kodiert oder als http(s)-URL (experimentelle Mehrfachreferenz).

output_format

string

Standard:"\"png\""

Ausgabeformat des Bildes.Mögliche Werte: `jpeg`, `png`, `webp`

prompt

string

erforderlich

Text-Prompt, der die auf input_image anzuwendende Bearbeitung beschreibt, oder das zu generierende Bild, wenn kein input_image angegeben ist.

prompt_upsampling

boolean

Standard:"false"

Ob der Prompt hochgesampelt werden soll. Wenn aktiv, wird der Prompt automatisch für eine kreativere Generierung angepasst.

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderation von Eingabe und Ausgabe, zwischen 0 (am strengsten) und 6 (am wenigsten streng).Bereich: `0` bis `6`

seed

integer

Optionaler Seed für Reproduzierbarkeit. Wird er weggelassen, wird ein zufälliger Seed verwendet.

webhook_secret

string

Optionales Secret für die Verifizierung der Webhook-Signatur.

webhook_url

string (uri)

URL zum Empfang von Webhook-Benachrichtigungen.Format: `uri`

Generiert aus dem Schema, das Router unter `GET /v2/models/bfl/flux-kontext-max/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cost

number

Vom Anbieter gemeldete Kosten in Credits, befüllt, sobald die Aufgabe den Status Ready hat.Format: `float`

id

string

erforderlich

Kennung der BFL-Aufgabe.

progress

number

Optionaler, von BFL gemeldeter Fortschritt der Generierung.Bereich: `0` bis `1`Format: `float`

result

object

erforderlich

Die abgeschlossene Generierung. Hier nicht nullable: Der `required`-Eintrag dieser Komponente ist das Versprechen, dass ein `200` das Ergebnis enthält, und ein nullable `result` würde dies auf eine Prüfung reduzieren, ob der Schlüssel vorhanden ist.

result.cost

number

Vom Anbieter gemeldete Kosten der Generierung. Dies ist BFLs Zahl, nicht die Abbuchung von Comfy.Format: `double`

result.duration

number

Vom Anbieter gemeldete Dauer der Generierung in Sekunden.Format: `double`

result.end_time

number

Vom Anbieter gemeldeter Abschlusszeitpunkt der Generierung in Sekunden seit der Unix-Epoche. `double` aus demselben Grund wie `start_time`.Format: `double`

result.prompt

string

Der Prompt, mit dem die Generierung tatsächlich lief, nach einem eventuellen Prompt-Upsampling.

result.sample

string (uri)

Signierte URL für das generierte Asset. Router hostet das Asset auf den Comfy-Speicher um und schreibt dieses Feld neu, daher ist es normalerweise eine von Comfy gehostete URL, die bis zu 24 Stunden gültig ist: beim Ausstellen für 24 Stunden signiert und aus einem 23-Stunden-Memo wiedergegeben, sodass eine spätere Abfrage eine URL zurückgeben kann, von der nur noch etwa eine Stunde übrig ist. Ein Leaf, dessen Re-Host nicht durchgeführt werden konnte, behält stattdessen BFLs eigene kurzlebige Auslieferungs-URL: etwa zwei Stunden für Video, etwa zehn Minuten für Bilder. So oder so läuft der Link ab, daher sollten Sie das Asset herunterladen, statt die URL zu speichern.Format: `uri`

result.seed

integer

Der Seed, den die Generierung verwendet hat, ob geliefert oder vom Anbieter gewählt. Als `int64` deklariert, weil BFL Seeds über 2^31 zurückgibt (z. B. 2784347701), die ein unformatiertes `integer` in vielen SDK-Generatoren als 32-Bit-Feld erzeugt.Format: `int64`

result.start_time

number

Vom Anbieter gemeldeter Startzeitpunkt der Generierung in Sekunden seit der Unix-Epoche. `double`, nicht `float`: Der float32-Abstand nahe einem heutigen Epochenwert liegt bei ~128 Sekunden, wodurch die gesamte Spanne einer Generierung auf einen einzigen dekodierten Wert zusammenfällt.Format: `double`

status

string

erforderlich

Task-Status: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error oder Task not found.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
      "input_image": "<base64 of input.jpg>",
      "aspect_ratio": "1:1"
    }
    

### Ausgaben
    
    
    {
      "id": "0a1b2c3d-...",
      "status": "Ready",
      "result": {
        "sample": "https://.../out.png",
        "prompt": "replace the background with a sunlit beach, keep the subject unchanged",
        "seed": 1234567890
      }
    }
    

Die URL ist temporär. Laden Sie das Bild zeitnah herunter, wenn Sie es behalten möchten.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/black-forest-labs/flux-1-kontext/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/black-forest-labs/flux-1-kontext/code)

[Flux 1.1 Pro Ultra Image](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code)[FLUX 2 Max](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-2-max/code)
