---
url: https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-v4/code/
title: Ideogram 4.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:07.806328+00:00
---

# Ideogram 4.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-v4/code/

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

# Ideogram 4.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Python-, TypeScript- und cURL-Snippets zum Erzeugen von Bildern mit Ideogram 4.0 über HTTP via Comfy Router, inklusive Anfragefelder und Form des Ergebnisses

Seite kopierenSeite kopieren

API-Referenz für Ideogram 4.0. Ideogram 4.0 ist Ideograms Text-zu-Bild-Modell, das lesbaren Text in generierten Bildern darstellt. **Eingabe:** Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `ideogram/ideogram-v4` **Endpunkt:** `POST https://api.comfy.org/v2/models/ideogram/ideogram-v4`

  * Auf das Ergebnis warten

  * In Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "ideogram/ideogram-v4",
                {
                    "text_prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "resolution": "1024x1024",
                    "rendering_speed": "DEFAULT",
                },
            )
    
        print("image:", result["data"][0]["url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    type Result = { data: { url: string }[] };
    const result = await comfy.models.run<Result>("ideogram/ideogram-v4", {
      text_prompt: "a single red maple leaf on a plain white background, studio lighting",
      resolution: "1024x1024",
      rendering_speed: "DEFAULT",
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.data[0].url);
    
    
    
    curl https://api.comfy.org/v2/models/ideogram/ideogram-v4 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text_prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"resolution\": \"1024x1024\", \"rendering_speed\": \"DEFAULT\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/ideogram/ideogram-v4/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erklärt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "ideogram/ideogram-v4",
                {
                    "text_prompt": "a single red maple leaf on a plain white background, studio lighting",
                    "resolution": "1024x1024",
                    "rendering_speed": "DEFAULT",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Nutzlast des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("image:", result["data"][0]["url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    type Result = { data: { url: string }[] };
    const handle = await comfy.models.submit<Result>("ideogram/ideogram-v4", {
      text_prompt: "a single red maple leaf on a plain white background, studio lighting",
      resolution: "1024x1024",
      rendering_speed: "DEFAULT",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image:", result.data.data[0].url);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/ideogram/ideogram-v4/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text_prompt\": \"a single red maple leaf on a plain white background, studio lighting\", \"resolution\": \"1024x1024\", \"rendering_speed\": \"DEFAULT\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ideogram/ideogram-v4/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/ideogram/ideogram-v4/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

enable_copyright_detection

boolean

Urheberrechtserkennung nach der Generierung aktivieren (Hive-Prüfung auf Ähnlichkeiten und Logos).

json_prompt

object

Strukturierter V4-Prompt. Deaktiviert Magic Prompt; wird direkt verarbeitet. Geben Sie genau eines von text_prompt oder json_prompt an.

rendering_speed

string

Standard:"\"DEFAULT\""

Die Einstellung für die Rendering-Geschwindigkeit, die den Kompromiss zwischen Generierungsgeschwindigkeit und Qualität steuertMögliche Werte: `DEFAULT`, `TURBO`, `QUALITY`

resolution

string

Ausgabeauflösung im Format BREITExHÖHE. Lassen Sie den Wert weg, damit das Modell ein Seitenverhältnis wählt. Unterstützte 2K-Werte: 2048x2048, 1440x2880, 2880x1440, 1664x2496, 2496x1664, 1792x2240, 2240x1792, 1440x2560, 2560x1440, 1600x2560, 2560x1600, 1728x2304, 2304x1728, 1296x3168, 3168x1296, 1152x2944, 2944x1152, 1248x3328, 3328x1248, 1280x3072, 3072x1280.

text_prompt

string

Prompt in natürlicher Sprache. Aktiviert Magic Prompt automatisch. Geben Sie genau eines von text_prompt oder json_prompt an.

Generiert aus dem Schema, das Router unter `GET /v2/models/ideogram/ideogram-v4/openapi.json` bereitstellt, also demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created

string (date-time)

Zeitstempel, zu dem die Generierung erstellt wurde.Format: `date-time`

data

object[]

Array mit Informationen zu den generierten Bildern.

data[].is_image_safe

boolean

Gibt an, ob das Bild als sicher eingestuft wird.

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

Der für die Generierung verwendete Stiltyp (z. B. ‘REALISTIC’, ‘ANIME’).

data[].url

string

URL zum generierten Bild.

## Beispiele

### Eingaben
    
    
    {
      "text_prompt": "a single red maple leaf on a plain white background, studio lighting",
      "resolution": "1024x1024",
      "rendering_speed": "DEFAULT"
    }
    

### Ausgaben
    
    
    {
      "response_type": "url",
      "created": "2026-08-27T21:00:00Z",
      "data": [
        {
          "url": "https://.../image.png",
          "prompt": "a single red maple leaf on a plain white background, studio lighting",
          "resolution": "1024x1024",
          "seed": 1234567890,
          "is_image_safe": true
        }
      ]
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/ideogram/ideogram-v4/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/ideogram/ideogram-v4/code)

[Ideogram V3](https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-v3/code)[P Image Ideogram](https://docs.comfy.org/de/development/comfy-router/models/ideogram/p-image-ideogram/code)
