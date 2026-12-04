---
url: https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-v4-turbo/code/
title: Eleven V4 Turbo mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:03.841643+00:00
---

# Eleven V4 Turbo mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-v4-turbo/code/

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

# Eleven V4 Turbo mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie elevenlabs/eleven_v4_turbo über Comfy Router auf: Endpoint, Form der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `elevenlabs/eleven_v4_turbo`, bereitgestellt von Comfy Router von Elevenlabs. **Eingabe:** Text · **Ausgabe:** Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `elevenlabs/eleven_v4_turbo` **Endpunkt:** `POST https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo`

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
            "elevenlabs/eleven_v4_turbo",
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
    const { data } = await comfy.models.run("elevenlabs/eleven_v4_turbo", {
      inputs: [
        {
          text: "Hello from Comfy Router.",
          voice_id: "21m00Tcm4TlvDq8ikWAM",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [{\"text\":\"Hello from Comfy Router.\",\"voice_id\":\"21m00Tcm4TlvDq8ikWAM\"}]}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "elevenlabs/eleven_v4_turbo",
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
    
            # Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wirft hier den typisierten Router-Fehler.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("elevenlabs/eleven_v4_turbo", {
      inputs: [
        {
          text: "Hello from Comfy Router.",
          voice_id: "21m00Tcm4TlvDq8ikWAM",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [{\"text\":\"Hello from Comfy Router.\",\"voice_id\":\"21m00Tcm4TlvDq8ikWAM\"}]}"
    
    # 2. Pollen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_v4_turbo/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

apply_text_normalization

string

Standard:"\"auto\""

Steuert die Textnormalisierung mit drei Modi: ‘auto’: Das System entscheidet automatisch, ob die Textnormalisierung angewendet wird. ‘on’: Die Textnormalisierung wird immer angewendet. ‘off’: Die Textnormalisierung wird übersprungen.Mögliche Werte: `auto`, `on`, `off`

inputs

object[]

erforderlich

Eine Liste von Dialog-Eingaben, die jeweils Text und eine Voice-ID enthalten und in Sprachausgabe umgewandelt werden. Die maximale Anzahl eindeutiger Voice-IDs beträgt 10.

inputs[].text

string

erforderlich

Der Text, der in Sprachausgabe umgewandelt werden soll.

inputs[].voice_id

string

erforderlich

Die ID der Voice, die für die Generierung verwendet wird.

language_code

string

Sprachcode (ISO 639-1), mit dem eine Sprache für das Modell und die Textnormalisierung erzwungen wird. Wenn das Modell den angegebenen Sprachcode nicht unterstützt, wird ein Fehler zurückgegeben.

model_id

string

Bezeichner des Modells, das verwendet wird. Diese Route akzeptiert ‘eleven_v3’, ‘eleven_v4’ und ‘eleven_v4_turbo’ und nichts anderes; jeder andere Wert wird mit 400 abgelehnt, bevor die Anfrage ElevenLabs erreicht. Der Hinweis von ElevenLabs, GET /v1/models für die verfügbaren Modelle abzufragen, beschreibt diese Route NICHT, die ausschließlich diese Modelle bedient. Er steht NICHT in der `required`-Liste dieses Schemas, weil Comfy Router ihn aus dem `{model}`-Pfadsegment von /v2/models/elevenlabs/{model} füllt, sodass ein Aufrufer des Routers ihn weglässt.

pronunciation_dictionary_locators

object[]

Eine Liste von Locators für Aussprachewörterbücher (id, version_id), die auf den Text angewendet werden. Sie werden in der angegebenen Reihenfolge angewendet. Sie können bis zu 3 Locators pro Anfrage verwenden.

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

Wenn angegeben, ist unser System bemüht, deterministisch zu samplen. Wiederholte Anfragen mit demselben Seed und denselben Parametern sollten dasselbe Ergebnis liefern. Muss eine Ganzzahl zwischen 0 und 4294967295 sein.Bereich: `0` bis `4294967295`

settings

object

Einstellungen, die die Dialoggenerierung steuern

settings.stability

number

Standard:"0.5"

Bestimmt, wie stabil die Voice ist und wie viel Zufälligkeit zwischen den einzelnen Generierungen besteht. Niedrigere Werte führen zu einer breiteren emotionalen Bandbreite der Voice. Höhere Werte können zu einer monotonen Voice mit begrenzter Emotion führen.Format: `double`

Generiert aus dem Schema, das der Router unter `GET /v2/models/elevenlabs/eleven_v4_turbo/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

*/*

string (binary)

Rohe Audio-Bytes. Der Content-Type und die Kodierung richten sich nach dem angeforderten output_format und werden von ElevenLabs weitergeleitet. Das Beispiel ist ein Platzhalter für den Binär-Body, nicht JSON oder base64.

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

Binärer Body: rohe Bytes anstelle eines JSON-Dokuments, zurückgegeben als `*/*`, daher gibt es kein JSON-Beispiel anzuzeigen. Der `Content-Type` und die Kodierung der Antwort richten sich nach der Anfrage, wie das obige Ausgabeschema beschreibt.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/elevenlabs/eleven-v4-turbo/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/elevenlabs/eleven-v4-turbo/code)

[Eleven V3](https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-v3/code)[Eleven V4](https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-v4/code)
