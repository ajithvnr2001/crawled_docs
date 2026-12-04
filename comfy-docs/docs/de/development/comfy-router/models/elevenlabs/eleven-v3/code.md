---
url: https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-v3/code/
title: Eleven V3 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:03.066756+00:00
---

# Eleven V3 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-v3/code/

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



Elevenlabs

# Eleven V3 mit Comfy Router verwenden

Seite kopierenSeite kopieren

elevenlabs/eleven_v3 über Comfy Router aufrufen: Endpunkt, Anfrageform und Antwort des Routers.

Seite kopierenSeite kopieren

API-Referenz für `elevenlabs/eleven_v3`, bereitgestellt von Comfy Router von Elevenlabs. **Eingabe:** Text · **Ausgabe:** Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `elevenlabs/eleven_v3` **Endpunkt:** `POST https://api.comfy.org/v2/models/elevenlabs/eleven_v3`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "elevenlabs/eleven_v3",
            {
                "inputs": [
                    {
                        "text": "Hello from Comfy Router.",
                        "voice_id": "21m00Tcm4TlvDq8ikWAM",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("elevenlabs/eleven_v3", {
      inputs: [
        {
          text: "Hello from Comfy Router.",
          voice_id: "21m00Tcm4TlvDq8ikWAM",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_v3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [{\"text\":\"Hello from Comfy Router.\",\"voice_id\":\"21m00Tcm4TlvDq8ikWAM\"}]}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/elevenlabs/eleven_v3/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wird, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "elevenlabs/eleven_v3",
                {
                    "inputs": [
                        {
                            "text": "Hello from Comfy Router.",
                            "voice_id": "21m00Tcm4TlvDq8ikWAM",
                        },
                    ],
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage wirft hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("elevenlabs/eleven_v3", {
      inputs: [
        {
          text: "Hello from Comfy Router.",
          voice_id: "21m00Tcm4TlvDq8ikWAM",
        },
      ],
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
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_v3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [{\"text\":\"Hello from Comfy Router.\",\"voice_id\":\"21m00Tcm4TlvDq8ikWAM\"}]}"
    
    # 2. Abfragen, bis status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/elevenlabs/eleven_v3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_v3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

apply_text_normalization

string

Standard:"\"auto\""

Steuert die Textnormalisierung mit drei Modi: ‘auto’ - Das System entscheidet automatisch, ob die Textnormalisierung angewendet wird. ‘on’ - Die Textnormalisierung wird immer angewendet. ‘off’ - Die Textnormalisierung wird übersprungen.Mögliche Werte: `auto`, `on`, `off`

inputs

object[]

erforderlich

Eine Liste von Dialogeingaben. Jede Eingabe enthält einen Text und eine Stimmen-ID; der Text wird in Sprache umgewandelt. Die maximale Anzahl eindeutiger Stimmen-IDs ist 10.

inputs[].text

string

erforderlich

Der Text, der in Sprache umgewandelt werden soll.

inputs[].voice_id

string

erforderlich

Die ID der Stimme, die für die Generierung verwendet wird.

language_code

string

Sprachcode (ISO 639-1), der verwendet wird, um eine Sprache für das Modell und die Textnormalisierung zu erzwingen. Wenn das Modell den angegebenen Sprachcode nicht unterstützt, wird ein Fehler zurückgegeben.

model_id

string

Kennung des Modells, das verwendet wird. Diese Route akzeptiert ausschließlich ‘eleven_v3’, ‘eleven_v4’ und ‘eleven_v4_turbo’ und nichts anderes; jeder andere Wert wird mit 400 abgelehnt, bevor die Anfrage ElevenLabs erreicht. Der Upstream-Hinweis von ElevenLabs, GET /v1/models abzufragen, um die verfügbaren Modelle zu ermitteln, beschreibt diese Route NICHT; diese Route stellt ausschließlich diese Modelle bereit. Er steht NICHT in der `required`-Liste dieses Schemas, weil Comfy Router ihn aus dem `{model}`-Pfadsegment von /v2/models/elevenlabs/{model} füllt. Ein Router-Aufrufer lässt ihn daher weg.

pronunciation_dictionary_locators

object[]

Eine Liste von Verweisen auf Aussprachewörterbücher (ID, version_id), die auf den Text angewendet werden. Sie werden in der angegebenen Reihenfolge angewendet. Sie können bis zu 3 Verweise pro Anfrage verwenden.

pronunciation_dictionary_locators[].pronunciation_dictionary_id

string

erforderlich

Die ID des Aussprachewörterbuchs

pronunciation_dictionary_locators[].version_id

string

erforderlich

Die Versions-ID des Aussprachewörterbuchs

seed

integer

Wenn angegeben, versucht unser System, deterministisch zu samplen. Wiederholte Anfragen mit demselben Seed und denselben Parametern sollten dasselbe Ergebnis liefern. Muss eine ganze Zahl zwischen 0 und 4294967295 sein.Bereich: `0` bis `4294967295`

settings

object

Einstellungen, die die Dialoggenerierung steuern

settings.stability

number

Standard:"0.5"

Bestimmt, wie stabil die Stimme ist und wie viel Zufälligkeit zwischen den einzelnen Generierungen besteht. Niedrigere Werte führen zu einer größeren emotionalen Bandbreite der Stimme. Höhere Werte können zu einer monotonen Stimme mit begrenzter Emotion führen.Format: `double`

Generiert aus dem Schema, das der Router unter `GET /v2/models/elevenlabs/eleven_v3/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

*/*

string (binary)

Rohe Audio-Bytes. Der Content-Type und die Kodierung entsprechen dem angeforderten output_format und werden von ElevenLabs weitergeleitet. Das Beispiel ist ein Platzhalter für den binären Body, nicht JSON oder base64.

## Beispiele

### Eingaben
    
    
    {
      "inputs": [
        {
          "text": "Hello from Comfy Router.",
          "voice_id": "21m00Tcm4TlvDq8ikWAM"
        }
      ]
    }
    

### Ausgaben

Binärer Body: rohe Bytes statt eines JSON-Dokuments, zurückgegeben als `*/*`. Daher gibt es kein JSON-Beispiel zum Anzeigen. Der `Content-Type` und die Kodierung der Antwort richten sich nach der Anfrage, wie das obige Ausgabe-Schema beschreibt.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/elevenlabs/eleven-v3/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/elevenlabs/eleven-v3/code)

[Eleven Sfx V3](https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-sfx-v3/code)[Eleven V4 Turbo](https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-v4-turbo/code)
