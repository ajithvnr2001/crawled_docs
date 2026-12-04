---
url: https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-sfx-v2/code/
title: Eleven Sfx V2 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:03.459260+00:00
---

# Eleven Sfx V2 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-sfx-v2/code/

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

# Eleven Sfx V2 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie elevenlabs/eleven_sfx_v2 über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `elevenlabs/eleven_sfx_v2`, bereitgestellt von Comfy Router über Elevenlabs. **Eingabe:** Text · **Ausgabe:** Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `elevenlabs/eleven_sfx_v2` **Endpunkt:** `POST https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v2`

  * Auf das Ergebnis warten

  * In Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "elevenlabs/eleven_sfx_v2",
            {
                "duration_seconds": 5,
                "text": "A distant rumble of thunder rolling across a valley.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("elevenlabs/eleven_sfx_v2", {
      duration_seconds: 5,
      text: "A distant rumble of thunder rolling across a valley.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_seconds\": 5, \"text\": \"A distant rumble of thunder rolling across a valley.\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v2/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. Die [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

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
                "elevenlabs/eleven_sfx_v2",
                {
                    "duration_seconds": 5,
                    "text": "A distant rumble of thunder rolling across a valley.",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("elevenlabs/eleven_sfx_v2", {
      duration_seconds: 5,
      text: "A distant rumble of thunder rolling across a valley.",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration_seconds\": 5, \"text\": \"A distant rumble of thunder rolling across a valley.\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/elevenlabs/eleven_sfx_v2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

duration_seconds

number

erforderlich

Die Dauer des zu generierenden Tons in Sekunden. Muss mindestens 0.5 und höchstens 30 betragen. ERFORDERLICH auf dieser Route: Anders als die vorgelagerte ElevenLabs-API, die bei null eine optimale Dauer schätzt, lehnt diese Route eine Anfrage, die das Feld weglässt, mit 400 „Duration is required“ ab. Das Feld bleibt nur deshalb nullable, damit ein explizites null ein wohlgeformtes Dokument ist; es wird dennoch abgelehnt. Dieser Wert ist die Größe, nach der die Anfrage abgerechnet wird.Bereich: `0.5` bis `30`Format: `double`

loop

boolean

Standard:"false"

Ob ein Soundeffekt erstellt werden soll, der nahtlos in einer Schleife läuft.

model_id

string

Die Modell-ID, die für die Soundgenerierung verwendet werden soll. Diese Route lässt nur die Comfy-IDs im Enum der v1-Anfrage zu; jeder andere Wert wird mit 400 abgelehnt, bevor die Anfrage ElevenLabs erreicht. Jede davon ist Comfys ID für ein ElevenLabs-Modell (‘eleven_sfx_v2’ ist das Modell, das ElevenLabs ‘eleven_text_to_sound_v2’ nennt). Der Proxy schreibt den weitergeleiteten Body auf die Schreibweise des Anbieters um, die das eigene Enum von ElevenLabs erfordert (es lehnt ‘eleven_sfx_v2’ mit 422 ab), sodass ein Aufrufer die Anbieter-ID nie sendet. Es steht NICHT in der `required`-Liste dieses Schemas, weil Comfy Router es aus dem `{model}`-Pfadsegment von /v2/models/elevenlabs/{model} befüllt; deshalb lässt ein Router-Aufrufer es weg.

prompt_influence

number

Ein höherer Prompt-Einfluss sorgt dafür, dass Ihre Generierung dem Prompt genauer folgt, und macht die Generierungen zugleich weniger variabel. Muss ein Wert zwischen 0 und 1 sein. Standardwert ist 0.3.Bereich: `0` bis `1`Format: `double`

text

string

erforderlich

Der Text, der in einen Soundeffekt umgewandelt wird.

Generiert aus dem Schema, das Router unter `GET /v2/models/elevenlabs/eleven_sfx_v2/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

*/*

string (binary)

Rohe Audio-Bytes. Content-Type und Kodierung folgen dem angeforderten output_format und werden von ElevenLabs weitergeleitet. Das Beispiel ist ein Platzhalter für den binären Body, nicht für JSON oder base64.

## Beispiele

### Eingaben
    
    
    {
      "duration_seconds": 5,
      "text": "A distant rumble of thunder rolling across a valley."
    }
    

### Ausgaben

Binärer Body: Rohbytes anstelle eines JSON-Dokuments, zurückgegeben als `*/*`, daher gibt es kein JSON-Beispiel. Der `Content-Type` und die Kodierung der Antwort richten sich nach der Anfrage, wie das obige Schema für die Ausgaben beschreibt.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/elevenlabs/eleven-sfx-v2/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/elevenlabs/eleven-sfx-v2/code)

[Eleven Multilingual V2](https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code)[Eleven Sfx V3](https://docs.comfy.org/de/development/comfy-router/models/elevenlabs/eleven-sfx-v3/code)
