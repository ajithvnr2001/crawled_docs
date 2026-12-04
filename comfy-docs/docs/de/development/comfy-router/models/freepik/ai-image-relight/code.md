---
url: https://docs.comfy.org/de/development/comfy-router/models/freepik/ai-image-relight/code/
title: AI Image Relight mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:03.994131+00:00
---

# AI Image Relight mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/freepik/ai-image-relight/code/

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



Freepik

# AI Image Relight mit Comfy Router verwenden

Seite kopierenSeite kopieren

freepik/ai-image-relight über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `freepik/ai-image-relight`, bereitgestellt von Comfy Router von Freepik. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `freepik/ai-image-relight` **Endpunkt:** `POST https://api.comfy.org/v2/models/freepik/ai-image-relight`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "freepik/ai-image-relight",
            {
                "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
                "prompt": "warm golden-hour sunlight from the left",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("freepik/ai-image-relight", {
      image: "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      prompt: "warm golden-hour sunlight from the left",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/freepik/ai-image-relight \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\", \"prompt\": \"warm golden-hour sunlight from the left\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/freepik/ai-image-relight/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) führt durch Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "freepik/ai-image-relight",
                {
                    "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
                    "prompt": "warm golden-hour sunlight from the left",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess benötigt
    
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("freepik/ai-image-relight", {
      image: "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      prompt: "warm golden-hour sunlight from the left",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/freepik/ai-image-relight/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80\", \"prompt\": \"warm golden-hour sunlight from the left\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/freepik/ai-image-relight/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/freepik/ai-image-relight/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

advanced_settings

object

advanced_settings.blacks

integer

Standard:"50"

Passt den Anteil der schwarzen Farbe im Bild an.Bereich: `0` bis `100`

advanced_settings.brightness

integer

Standard:"50"

Passt die Helligkeit im Bild an.Bereich: `0` bis `100`

advanced_settings.contrast

integer

Standard:"50"

Passt den Kontrast im Bild an.Bereich: `0` bis `100`

advanced_settings.engine

string

Standard:"\"automatic\""

Engine-Preset für das Relighting:

  * balanced: Ausgewogene, vielseitige Allzweck-Option
  * cool: Heller mit kühleren Tönen
  * real: Zielt darauf ab, die fotografische Qualität zu verbessern (Experimentell)
  * illusio: Optimiert für Illustrationen und Zeichnungen
  * fairy: Geeignet für Fantasy-Bilder
  * colorful_anime: Ideal für Anime, Cartoons und kräftige Farben
  * hard_transform: Verändert das Originalbild deutlich
  * softy: Etwas weicherer Effekt, geeignet für Grafikdesigns Mögliche Werte: `automatic`, `balanced`, `cool`, `real`, `illusio`, `fairy`, `colorful_anime`, `hard_transform`, `softy`



advanced_settings.fixed_generation

boolean

Standard:"false"

Wenn aktiviert, erzeugen gleiche Einstellungen stets dasselbe Bild.

advanced_settings.saturation

integer

Standard:"50"

Passt die Sättigung im Bild an.Bereich: `0` bis `100`

advanced_settings.transfer_light_a

string

Standard:"\"automatic\""

Passt die Intensität der Lichtübertragung an.Mögliche Werte: `automatic`, `low`, `medium`, `normal`, `high`, `high_on_faces`

advanced_settings.transfer_light_b

string

Standard:"\"automatic\""

Ändert ebenfalls die Intensität der Lichtübertragung. Kann mit transfer_light_a kombiniert werden, um unterschiedliche Effekte zu erzielen.Mögliche Werte: `automatic`, `composition`, `straight`, `smooth_in`, `smooth_out`, `smooth_both`, `reverse_both`, `soft_in`, `soft_out`, `soft_mid`, `strong_mid`, `style_shift`, `strong_shift`

advanced_settings.whites

integer

Standard:"50"

Passt den Anteil der weißen Farbe im Bild an.Bereich: `0` bis `100`

change_background

boolean

Standard:"true"

Wenn aktiviert, wird der Hintergrund anhand des Prompts und/oder des Referenzbilds geändert. Nützlich für Produktplatzierungen und Porträts.

image

string

erforderlich

Base64 oder URL des Bildes, für das das Relight durchgeführt werden soll

interpolate_from_original

boolean

Standard:"false"

Wenn aktiviert, wird das endgültige Bild über den Regler für die Stärke der Lichtübertragung aus dem Original interpoliert.

light_transfer_strength

integer

Standard:"100"

Stärke der Lichtübertragung. 0 % bleibt am nächsten am Original, 100 % ist die maximale Übertragung.Bereich: `0` bis `100`

preserve_details

boolean

Standard:"true"

Bewahrt Textur und kleine Details des Originalbilds. Gut für Produktfotografie, Texte usw.

prompt

string

Mit einem beschreibenden Prompt können Sie den Generierungsprozess steuern und die Lichtübertragung beeinflussen. WICHTIG: Sie können bestimmte Aspekte des Lichts in Ihrem Prompt betonen, indem Sie eine Zahl in Klammern von 1 bis 1.4 verwenden, etwa „(dark scene:1.3)“.

style

string

Standard:"\"standard\""

Style-Preset für die Relight-Operation.Mögliche Werte: `standard`, `darker_but_realistic`, `clean`, `smooth`, `brighter`, `contrasted_n_hdr`, `just_composition`

transfer_light_from_lightmap

string

Base64 oder URL der Lightmap für die Lichtübertragung. Inkompatibel mit „transfer_light_from_reference_image“

transfer_light_from_reference_image

string

Base64 oder URL des Referenzbilds für die Lichtübertragung. Inkompatibel mit „transfer_light_from_lightmap“

webhook_url

string (uri)

Optionale Callback-URL, die asynchrone Benachrichtigungen erhält, sobald sich der Status der Aufgabe ändert.Format: `uri`

Generiert aus dem Schema, das Router unter `GET /v2/models/freepik/ai-image-relight/openapi.json` bereitstellt, also demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

data

object

erforderlich

data.generated

string (uri)[]

erforderlich

Die Bild-URLs der abgeschlossenen Generierung. Im Dokument, das Router zurückgibt, vorhanden und nicht leer; diese Liste IST das Ergebnis. Die Links gehören Freepik und laufen ab.

data.status

string

erforderlich

Mögliche Werte: `COMPLETED`

data.task_id

string (uuid)

Format: `uuid`

## Beispiele

### Eingaben
    
    
    {
      "image": "https://img.magnific.com/free-photo/light-through-mountains_395237-33.jpg?semt=ais_hybrid&w=740&q=80",
      "prompt": "warm golden-hour sunlight from the left"
    }
    

### Ausgaben
    
    
    {
      "data": {
        "generated": [
          "https://example.invalid/freepik/ai-image-relight/relit.png"
        ],
        "status": "COMPLETED",
        "task_id": "046b6c7f-0b8a-43b9-b35d-6489e6daee91"
      }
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/freepik/ai-image-relight/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/freepik/ai-image-relight/code)

[Patina](https://docs.comfy.org/de/development/comfy-router/models/fal/patina/code)[AI Image Style Transfer](https://docs.comfy.org/de/development/comfy-router/models/freepik/ai-image-style-transfer/code)
