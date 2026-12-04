---
url: https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-v3/code/
title: Ideogram V3 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:07.398360+00:00
---

# Ideogram V3 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-v3/code/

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



Ideogram

# Ideogram V3 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie ideogram/ideogram-v3 über Comfy Router auf: Endpoint, Anfrageform und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `ideogram/ideogram-v3`, bereitgestellt von Comfy Router über Ideogram. **Eingabe:** Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `ideogram/ideogram-v3` **Endpunkt:** `POST https://api.comfy.org/v2/models/ideogram/ideogram-v3`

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
            "ideogram/ideogram-v3",
            {
                "prompt": "A beautiful mountain landscape",
                "rendering_speed": "TURBO",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const { data } = await comfy.models.run("ideogram/ideogram-v3", {
      prompt: "A beautiful mountain landscape",
      rendering_speed: "TURBO",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/ideogram/ideogram-v3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A beautiful mountain landscape\", \"rendering_speed\": \"TURBO\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/ideogram/ideogram-v3/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist: aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "ideogram/ideogram-v3",
                {
                    "prompt": "A beautiful mountain landscape",
                    "rendering_speed": "TURBO",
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const handle = await comfy.models.submit("ideogram/ideogram-v3", {
      prompt: "A beautiful mountain landscape",
      rendering_speed: "TURBO",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/ideogram/ideogram-v3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A beautiful mountain landscape\", \"rendering_speed\": \"TURBO\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet, und dabei in jeder Antwort die genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ideogram/ideogram-v3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/ideogram/ideogram-v3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Seitenverhältnis im Format BxH

color_palette

object

color_palette.members

object[]

Explizite Farben mit optionalen Gewichtungen

color_palette.members[].color

string

Hexadezimaler Farbcode

color_palette.members[].weight

number

Optionale Gewichtung für die Farbe (0-1)Bereich: `0` bis `1`

color_palette.name

string

Name der Farbpalette

magic_prompt

string

Legt fest, ob die Magic-Prompt-Erweiterung aktiviert wirdMögliche Werte: `AUTO`, `ON`, `OFF`

negative_prompt

string

Text-Prompt, der angibt, was bei der Generierung vermieden werden soll

num_images

integer

Anzahl der zu generierenden BilderBereich: `1` bis `…`

prompt

string

erforderlich

Der Text-Prompt für die Bildgenerierung

rendering_speed

string

Standard:"\"DEFAULT\""

erforderlich

Die Einstellung für die Rendering-Geschwindigkeit, die den Kompromiss zwischen Generierungsgeschwindigkeit und Qualität steuertMögliche Werte: `DEFAULT`, `TURBO`, `QUALITY`

resolution

string

Bildauflösung im Format BxH

seed

integer

Seed-Wert für eine reproduzierbare Generierung

style_codes

string[]

Array von Style-Codes im Hexadezimalformat

style_type

string

Standard:"\"GENERAL\""

Mögliche Werte: `AUTO`, `GENERAL`, `REALISTIC`, `DESIGN`, `FICTION`

Generiert aus dem Schema, das Router unter `GET /v2/models/ideogram/ideogram-v3/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created

string (date-time)

Zeitstempel, zu dem die Generierung erstellt wurde.Format: `date-time`

data

object[]

Array mit Informationen zu den generierten Bildern.

data[].is_image_safe

boolean

Gibt an, ob das Bild als unbedenklich gilt.

data[].prompt

string

Der Prompt, mit dem dieses Bild generiert wurde.

data[].resolution

string

Die Auflösung des generierten Bildes (z. B. ‘1024x1024’).

data[].seed

integer

Der für diese Generierung verwendete Seed-Wert.

data[].style_type

string

Der für die Generierung verwendete Style-Typ (z. B. ‘REALISTIC’, ‘ANIME’).

data[].url

string

URL zum generierten Bild.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "A beautiful mountain landscape",
      "rendering_speed": "TURBO"
    }
    

### Ausgaben
    
    
    {
      "created": "2026-01-01T00:00:00Z",
      "data": [
        {
          "is_image_safe": true,
          "prompt": "A poster for a jazz festival, bold typography, warm colours",
          "resolution": "1024x1024",
          "seed": 918273645,
          "style_type": "REALISTIC",
          "url": "https://example.invalid/ideogram/ideogram-v3/generated.png"
        }
      ]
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/ideogram/ideogram-v3/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/ideogram/ideogram-v3/code)

[Ideogram 4.6](https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-4-6/code)[Ideogram 4.0](https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-v4/code)
