---
url: https://docs.comfy.org/de/development/comfy-router/models/recraft/recraftv4-1-utility-pro-vector/code/
title: Recraft V4.1 Utility Pro Vector mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:17.044304+00:00
---

# Recraft V4.1 Utility Pro Vector mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/recraft/recraftv4-1-utility-pro-vector/code/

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



Recraft

# Recraft V4.1 Utility Pro Vector mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie recraft/recraftv4_1_utility_pro_vector über Comfy Router auf: Endpoint, Aufbau der Anfrage und die zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `recraft/recraftv4_1_utility_pro_vector`, bereitgestellt von Comfy Router von Recraft. **Eingabe:** Text · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über direktes HTTP. **Modell-ID:** `recraft/recraftv4_1_utility_pro_vector` **Endpunkt:** `POST https://api.comfy.org/v2/models/recraft/recraftv4_1_utility_pro_vector`

  * Auf das Ergebnis warten

  * In Warteschlange stellen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "recraft/recraftv4_1_utility_pro_vector",
            {
                "n": 1,
                "prompt": "A single red maple leaf on a plain white background.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("recraft/recraftv4_1_utility_pro_vector", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/recraft/recraftv4_1_utility_pro_vector \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/recraft/recraftv4_1_utility_pro_vector/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird abgerufen, sobald es bereit ist, von diesem Prozess oder einem anderen. [Die Zustellung in der Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "recraft/recraftv4_1_utility_pro_vector",
                {
                    "n": 1,
                    "prompt": "A single red maple leaf on a plain white background.",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("recraft/recraftv4_1_utility_pro_vector", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201, request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/recraft/recraftv4_1_utility_pro_vector/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/recraft/recraftv4_1_utility_pro_vector/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/recraft/recraftv4_1_utility_pro_vector/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

controls

object

Die Steuerparameter für das generierte Bild

controls.artistic_level

integer

Definiert den künstlerischen Ton Ihres Bildes. Auf einer einfachen Stufe blickt die Person gerade in die Kamera, in einem statischen und klaren Stil. Dynamische und exzentrische Stufen bringen Bewegung und Kreativität ins Spiel.Bereich: `0` bis `5`

controls.background_color

object

RGB-Farbwerte

controls.background_color.rgb

integer[]

erforderlich

controls.colors

object[]

Ein Array der bevorzugten Farben

controls.colors[].rgb

integer[]

erforderlich

controls.no_text

boolean

Keine Textlayouts einbetten

model

string

Das für die Generierung zu verwendende Modell (z. B. „recraftv3“). Dieses Feld ist NICHT auf ein Enum beschränkt: Der Proxy leitet weiter, was der Aufrufer sendet. Die Schreibweisen, die Comfy ausliefert (die Menge, die Comfy Router als `recraft/<model>` adressiert), sind recraftv2, recraftv3, recraftv4, recraftv4_pro, recraftv4_1, recraftv4_1_flash_v2, recraftv4_1_utility, recraftv4_1_pro, recraftv4_1_utility_pro, recraftv4_styles, recraftv4_styles_pro, recraftv4_1_vector, recraftv4_1_utility_vector, recraftv4_1_pro_vector, recraftv4_1_utility_pro_vector, recraftv4_styles_vector und recraftv4_styles_pro_vector. Sie sind hier ausgeschrieben statt per Referenz benannt, weil die Komponente RecraftGenerationModel, die sie deklariert, von nichts per `$ref` referenziert wird und daher aus der Spezifikation entfernt wird, die unter GET /openapi ausgeliefert wird; ein Zeiger darauf würde im ausgelieferten Dokument ins Leere zeigen. Die vier Schreibweisen `recraftv4_styles*` erfordern zusätzlich `style_id`: siehe dieses Feld.

n

integer

Die Anzahl der zu generierenden Bilder. Recraft akzeptiert 1-6.Bereich: `1` bis `6`

prompt

string

erforderlich

Der Text-Prompt, der das zu generierende Bild beschreibt

response_format

string

Mögliche Werte: `url`, `b64_json`

size

string

Die Größe des generierten Bildes (z. B. „1024x1024“)

style

string

Der Stil, der auf das generierte Bild angewendet wird (z. B. „digital_illustration“)

style_id

string

Die Style-ID, die auf das generierte Bild angewendet wird (z. B. „123e4567-e89b-12d3-a456-426614174000“). Wenn style_id angegeben wird, sollte style nicht angegeben werden. ERFORDERLICH bei den vier Modellen `recraftv4_styles*`: Recraft lehnt diese ohne style_id oder Style-Referenz ab. Erzeugen Sie eine mit `POST /proxy/recraft/styles`, die derselbe Proxy unter denselben Zugangsdaten bereitstellt. Nichts auf dieser Route erzwingt die Paarung: Der Body wird unverändert an Recraft weitergeleitet, sodass ein `recraftv4_styles*`-Aufruf ohne sie den Partner erreicht und mit 4xx zurückkommt.

Generiert aus dem Schema, das Router unter `GET /v2/models/recraft/recraftv4_1_utility_pro_vector/openapi.json` ausliefert, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created

integer

erforderlich

Unix-Zeitstempel, wann die Generierung erstellt wurde

credits

integer

erforderlich

Anzahl der für die Generierung verbrauchten Credits

data

object[]

erforderlich

Array mit Informationen zu den generierten Bildern

data[].b64_json

string

Base64-kodierte Bilddaten (vorhanden anstelle von `url`, wenn die Anfrage `response_format: b64_json` gesetzt hat)

data[].image_id

string

Eindeutige Kennung für das generierte Bild

data[].url

string

URL zum Zugriff auf das generierte Bild (vorhanden, wenn `response_format` `url` ist, der Standardwert)

style_id

string

Die aufgelöste Style-ID, die Recraft zurückgibt, wenn Style-Referenzen verwendet werden (insbesondere bei Modellen mit erforderlicher Eingabe recraftv4_styles*); wiederverwendbar als `style_id` in späteren Anfragen.

## Beispiele

### Eingaben
    
    
    {
      "n": 1,
      "prompt": "A single red maple leaf on a plain white background."
    }
    

### Ausgaben
    
    
    {
      "created": 1767225600,
      "credits": 1,
      "data": [
        {
          "image_id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
          "url": "https://example.invalid/recraft/recraftv3/generated.png"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/recraft/recraftv4-1-utility-pro-vector/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/recraft/recraftv4-1-utility-pro-vector/code)

[Recraft V4.1 Pro](https://docs.comfy.org/de/development/comfy-router/models/recraft/recraftv4-1-pro/code)[Recraft V4.1 Utility Pro](https://docs.comfy.org/de/development/comfy-router/models/recraft/recraftv4-1-utility-pro/code)
