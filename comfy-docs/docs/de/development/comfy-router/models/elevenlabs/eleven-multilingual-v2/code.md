---
url: https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code/
title: Eleven Multilingual V2 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:03.226194+00:00
---

# Eleven Multilingual V2 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code/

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

# Eleven Multilingual V2 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie elevenlabs/eleven_multilingual_v2 über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `elevenlabs/eleven_multilingual_v2`, bereitgestellt von Comfy Router von Elevenlabs. **Eingabe:** Text · **Ausgabe:** Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `elevenlabs/eleven_multilingual_v2` **Endpunkt:** `POST https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "elevenlabs/eleven_multilingual_v2",
            {
                "text": "Hello from Comfy Router.",
                "voice_id": "21m00Tcm4TlvDq8ikWAM",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("elevenlabs/eleven_multilingual_v2", {
      text: "Hello from Comfy Router.",
      voice_id: "21m00Tcm4TlvDq8ikWAM",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text\": \"Hello from Comfy Router.\", \"voice_id\": \"21m00Tcm4TlvDq8ikWAM\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "elevenlabs/eleven_multilingual_v2",
                {
                    "text": "Hello from Comfy Router.",
                    "voice_id": "21m00Tcm4TlvDq8ikWAM",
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
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("elevenlabs/eleven_multilingual_v2", {
      text: "Hello from Comfy Router.",
      voice_id: "21m00Tcm4TlvDq8ikWAM",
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
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"text\": \"Hello from Comfy Router.\", \"voice_id\": \"21m00Tcm4TlvDq8ikWAM\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_multilingual_v2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

apply_language_text_normalization

boolean

Standard:"false"

Steuert die sprachspezifische Textnormalisierung. Kann die Latenz stark erhöhen. Wird derzeit nur für Japanisch unterstützt.

apply_text_normalization

string

Standard:"\"auto\""

Steuert die Textnormalisierung. „auto“ lässt das System entscheiden, „on“ wendet die Normalisierung immer an, „off“ überspringt die Normalisierung.Mögliche Werte: `auto`, `on`, `off`

language_code

string

Sprachcode (ISO 639-1), der für das Modell erzwungen wird. Wenn er nicht unterstützt wird, wird ein Fehler zurückgegeben.

model_id

string

Standard:"\"eleven_multilingual_v2\""

Bezeichner des zu verwendenden Modells. Fragen Sie /v1/models ab, um verfügbare Modelle aufzulisten.

next_request_ids

string[]

Anfrage-IDs der nächsten Generierungen für die Kontinuität. Maximal 3.

next_text

string

Text, der nach dieser Anfrage kommt, wird verwendet, um die Kontinuität der Sprachausgabe zu verbessern.

previous_request_ids

string[]

Anfrage-IDs der vorherigen Generierungen für die Kontinuität. Maximal 3.

previous_text

string

Text, der vor dieser Anfrage kam, wird verwendet, um die Kontinuität der Sprachausgabe zu verbessern.

pronunciation_dictionary_locators

object[]

Liste der Locators für Aussprachewörterbücher (id, version_id). Maximal 3 pro Anfrage.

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

Seed für die deterministische Generierung. Muss zwischen 0 und 4294967295 liegen.Bereich: `0` bis `4294967295`

text

string

erforderlich

Der Text, der in Sprache umgewandelt wird.

use_pvc_as_ivc

boolean

Standard:"false"

Veraltet. Wenn wahr, wird die IVC-Version der Stimme anstelle von PVC verwendet.

voice_settings

object

Konfiguration der Stimmeinstellungen

voice_settings.similarity_boost

number

Standard:"0.75"

Wie eng die KI sich beim Nachbilden an die Originalstimme hält.Bereich: `0` bis `1`Format: `double`

voice_settings.speed

number

Standard:"1"

Geschwindigkeitsanpassung. 1.0 ist der Standardwert, niedrigere Werte verlangsamen, höhere Werte beschleunigen.Bereich: `0.7` bis `1.2`Format: `double`

voice_settings.stability

number

Standard:"0.5"

Stabilität der Stimme. Niedrigere Werte führen zu einer breiteren emotionalen Bandbreite.Bereich: `0` bis `1`Format: `double`

voice_settings.style

number

Standard:"0"

Stilübertreibung. Verstärkt den Stil des ursprünglichen Sprechers.Bereich: `0` bis `1`Format: `double`

voice_settings.use_speaker_boost

boolean

Standard:"true"

Erhöht die Ähnlichkeit zum ursprünglichen Sprecher. Erfordert eine höhere Rechenlast.

voice_id

string

erforderlich

ID der zu verwendenden Stimme, nur Buchstaben und Ziffern. Router platziert sie im Anfragepfad von ElevenLabs.

Generiert aus dem Schema, das Router unter `GET /v2/models/elevenlabs/eleven_multilingual_v2/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

*/*

string (binary)

Roh-Audiobytes. Der Content-Type und die Kodierung folgen dem angeforderten output_format und werden von ElevenLabs weitergeleitet. Das Beispiel ist ein Platzhalter für den binären Body, nicht JSON oder base64.

## Beispiele

### Eingaben
    
    
    {
      "text": "Hello from Comfy Router.",
      "voice_id": "21m00Tcm4TlvDq8ikWAM"
    }
    

### Ausgaben

Binärer Body: Rohbytes statt eines JSON-Dokuments, als `*/*` zurückgegeben, daher gibt es kein JSON-Beispiel zu zeigen. Der `Content-Type` und die Kodierung der Antwort richten sich nach der Anfrage, wie das Ausgabeschema oben beschreibt.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code)

[Swing Sketch](https://docs.comfy.org/de/development/comfy-router/models/cartwheel/swing-sketch/code)[Eleven Sfx V2](https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-sfx-v2/code)
