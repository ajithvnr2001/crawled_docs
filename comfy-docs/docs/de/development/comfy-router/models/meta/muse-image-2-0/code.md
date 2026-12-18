---
url: https://docs.comfy.org/de/development/comfy-router/models/meta/muse-image-2-0/code/
title: Muse Image 2.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:47.243867+00:00
---

# Muse Image 2.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meta/muse-image-2-0/code/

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



Meta

# Muse Image 2.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie meta/muse-image-2.0 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `meta/muse-image-2.0`, bereitgestellt über Comfy Router von Meta. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `meta/muse-image-2.0` **Endpunkt:** `POST https://api.comfy.org/v2/models/meta/muse-image-2.0`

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
            "meta/muse-image-2.0",
            {
                "n": 1,
                "prompt": "A red fox sitting in fresh snow, soft morning light",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("meta/muse-image-2.0", {
      n: 1,
      prompt: "A red fox sitting in fresh snow, soft morning light",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meta/muse-image-2.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A red fox sitting in fresh snow, soft morning light\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meta/muse-image-2.0/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "meta/muse-image-2.0",
                {
                    "n": 1,
                    "prompt": "A red fox sitting in fresh snow, soft morning light",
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
    const handle = await comfy.models.submit("meta/muse-image-2.0", {
      n: 1,
      prompt: "A red fox sitting in fresh snow, soft morning light",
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
    curl https://api.comfy.org/v2/models/meta/muse-image-2.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A red fox sitting in fresh snow, soft morning light\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meta/muse-image-2.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/meta/muse-image-2.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

model

string

Modell-ID, muse-image-1.0 oder muse-image-2.0. Auf der Comfy Router-Route wird sie aus dem Pfad übernommen und kann weggelassen werden; Comfy Router stellt nur muse-image-2.0 bereit

moderation

string

Moderationsstufe für die Sicherheitspipeline: auto, low oder none. none erfordert einen Zugang pro Anwendung

n

integer

Standard:"1"

Anzahl der zu generierenden Bilder. Bereich 1-10, Standardwert ist 1Bereich: `1` bis `10`

output_format

string

Angeforderter Dateityp für die generierten Bilder: png, jpeg oder webp. Standardwert ist webp

prompt

string

erforderlich

Textbeschreibung der zu generierenden Bilder

reasoning_strength

string

Wie viel Reasoning der Bildgenerator vor dem Erzeugen des Bildes anwendet: low oder high. Standardwert ist high

response_format

string

Format der zurückgegebenen Bilder: url oder b64_json. Standardwert ist b64_json. muse-image-2.0 akzeptiert nur b64_json

size

string

Angeforderte Bildform als width x height (z. B. 1024x1024). Der Wert legt nur das Seitenverhältnis fest; das Bild wird in der festen Ausgabeauflösung des Generators erzeugt

tool_enablement

object

Steuerungen pro Tool für den Planer des Bildgenerators. Weglassen, um den Standard beizubehalten (alle Tools verfügbar)

tool_enablement.enable_image_search

boolean

Ob der Bildgenerator im Web nach visuellen Referenzen suchen darf. false deaktiviert dies

tool_enablement.enable_shell

boolean

Ob der Bildgenerator Code ausführen darf, um Layouts und Diagramme zu erstellen. false deaktiviert dies

tool_enablement.enable_web_search

boolean

Ob der Bildgenerator im Web nach Fakten suchen darf. false deaktiviert dies

user

string

Eine stabile Endbenutzer-Kennung, die hilft, Missbrauch zu erkennen und einzudämmen

images

object[]

Zu bearbeitende Bilder. Jedes Element hat image_url, die URL oder base64-Daten-URL eines Eingabebildes. Zum Generieren weglassen

images[].image_url

string

Die URL oder base64-Daten-URL eines Eingabebildes

Generiert aus dem Schema, das Router unter `GET /v2/models/meta/muse-image-2.0/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

background

string

Hintergrundeinstellung für die generierten Bilder. Immer opaque

created

integer

erforderlich

Unix-Zeitstempel (Sekunden) des Zeitpunkts, zu dem die Bilder erstellt wurden

data

object[]

erforderlich

Array der generierten Bilder, ein Eintrag pro Bild

data[].b64_json

string

Base64-kodierte Bilddaten. Wird zurückgegeben, wenn response_format b64_json ist

data[].revised_prompt

string

Überarbeiteter Prompt, der für das Bild verwendet wurde

data[].url

string

Temporäre signierte URL des generierten Bildes. Wird zurückgegeben, wenn response_format url ist

output_format

string

Dateityp der generierten Bilder

usage

object

Token-Verbrauch der Anfrage, nur zur Information angegeben

usage.input_tokens

integer

Anzahl der Eingabe-Tokens

usage.input_tokens_details

object

Aufschlüsselung der Eingabe-Tokens nach Modalität

usage.input_tokens_details.image_tokens

integer

Anzahl der Bild-Tokens in der Eingabe

usage.input_tokens_details.text_tokens

integer

Anzahl der Text-Tokens in der Eingabe

usage.output_tokens

integer

Anzahl der Ausgabe-Tokens

usage.total_tokens

integer

Gesamtzahl der Tokens

## Beispiele

### Eingaben
    
    
    {
      "n": 1,
      "prompt": "A red fox sitting in fresh snow, soft morning light"
    }
    

### Ausgaben
    
    
    {
      "created": 1797465600,
      "data": [
        {
          "b64_json": "UklGRiQAAABXRUJQVlA4IBgAAAAwAQCdASoBAAEAAwA0JaQAA3AA/vuUAAA="
        }
      ],
      "output_format": "webp"
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meta/muse-image-2-0/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meta/muse-image-2-0/code)

[Video To Motion](https://docs.comfy.org/de/development/comfy-router/models/meshy/video-to-motion/code)[Muse Video 2.0](https://docs.comfy.org/de/development/comfy-router/models/meta/muse-video-2-0/code)
