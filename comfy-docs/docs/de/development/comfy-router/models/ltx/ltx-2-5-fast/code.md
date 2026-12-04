---
url: https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-2-5-fast/code/
title: LTX 2.5 Fast mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:10.069894+00:00
---

# LTX 2.5 Fast mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-2-5-fast/code/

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



LTX

# LTX 2.5 Fast mit Comfy Router verwenden

Seite kopierenSeite kopieren

ltx/ltx-2-5-fast über Comfy Router aufrufen: Endpoint, Anfrageform und die zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `ltx/ltx-2-5-fast`, bereitgestellt von Comfy Router von LTX. **Eingabe:** Text · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `ltx/ltx-2-5-fast` **Endpunkt:** `POST https://api.comfy.org/v2/models/ltx/ltx-2-5-fast`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "ltx/ltx-2-5-fast",
            {
                "duration": 2,
                "fps": 24,
                "generate_audio": False,
                "prompt": "A single red maple leaf resting on a plain white background.",
                "resolution": "1280x720",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("ltx/ltx-2-5-fast", {
      duration: 2,
      fps: 24,
      generate_audio: false,
      prompt: "A single red maple leaf resting on a plain white background.",
      resolution: "1280x720",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/ltx/ltx-2-5-fast \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 2, \"fps\": 24, \"generate_audio\": false, \"prompt\": \"A single red maple leaf resting on a plain white background.\", \"resolution\": \"1280x720\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/ltx/ltx-2-5-fast/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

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
                "ltx/ltx-2-5-fast",
                {
                    "duration": 2,
                    "fps": 24,
                    "generate_audio": False,
                    "prompt": "A single red maple leaf resting on a plain white background.",
                    "resolution": "1280x720",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei die vom Server genannte Retry-After-Zeit ab.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("ltx/ltx-2-5-fast", {
      duration: 2,
      fps: 24,
      generate_audio: false,
      prompt: "A single red maple leaf resting on a plain white background.",
      resolution: "1280x720",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Fragen Sie ab, bis die Anfrage abgeschlossen ist, und warten Sie dabei die vom Server genannte Retry-After-Zeit ab.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/ltx/ltx-2-5-fast/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 2, \"fps\": 24, \"generate_audio\": false, \"prompt\": \"A single red maple leaf resting on a plain white background.\", \"resolution\": \"1280x720\"}"
    
    # 2. Fragen Sie ab, bis der Status COMPLETED ist, und warten Sie dabei die in jeder Antwort genannten Retry-After-Sekunden ab.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ltx/ltx-2-5-fast/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/ltx/ltx-2-5-fast/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

duration

integer

erforderlich

Videodauer in Sekunden (das Maximum hängt von der Auflösung und der Bildrate ab)Mögliche Werte: `2`, `3`, `4`, `5`, `6`, `8`, `10`, `12`, `14`, `16`, `18`, `20`

fps

integer

Standard:"25"

Bildrate in Frames pro SekundeMögliche Werte: `24`, `25`, `48`, `50`

generate_audio

boolean

Standard:"true"

Audio für das Video generieren

model

string

Modell, das für die Generierung verwendet wird. Auf der Comfy Router-Route `POST /v2/models/ltx/{model}` wird dieses Feld aus dem Pfad übernommen und kann weggelassen werden. Die Schreibweisen, die LTX bei dieser Operation anbietet, also die Menge, die Comfy Router als `ltx/<model>` adressiert, sind ltx-2-5-fast und ltx-2-5-pro. Sie sind hier ausgeschrieben und nicht auf ein Enum beschränkt, aus dem Grund, den der obige Kommentar nennt. Welche Auflösungen jedes von ihnen zulässt, steht in der Matrix `x-comfy-model-resolutions` an der Eigenschaft `resolution` weiter unten.

prompt

string

erforderlich

Text-Prompt, der den gewünschten Videoinhalt beschreibt

resolution

string

erforderlich

Auflösung des Ausgabevideos. Das Enum ist die Vereinigung über alle Modelle; der unterstützte Satz gilt pro Modell. Unterstützte Paare: ltx-2-5-fast: 1280x720, 720x1280, 1920x1080, 1080x1920, 2560x1440, 1440x2560, 3840x2160, 2160x3840; ltx-2-5-pro: 1280x720, 720x1280, 1920x1080, 1080x1920. Andere (Modell, Auflösung)-Paare werden nicht unterstützt; die v2-Routen lehnen sie mit 400 ab. Dieselbe Matrix wird maschinenlesbar in der Erweiterung `x-comfy-model-resolutions` dieser Eigenschaft veröffentlicht.Mögliche Werte: `1280x720`, `720x1280`, `1920x1080`, `1080x1920`, `2560x1440`, `1440x2560`, `3840x2160`, `2160x3840`

Generiert aus dem Schema, das Router unter `GET /v2/models/ltx/ltx-2-5-fast/openapi.json` bereitstellt, also demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

completed_at

string

Zeitstempel des Abschlusses der Aufgabe (ISO 8601)

created_at

string

Zeitstempel der Erstellung der Aufgabe (ISO 8601)

error

object

Vorhanden, wenn der Status fehlgeschlagen ist

error.message

string

error.type

string

id

string

Eindeutige Kennung der Aufgabe

result

object

Vorhanden, wenn der Status abgeschlossen ist; die Ausgabe-URLs verfallen 24 Stunden nach dem Abschluss

result.video_url

string

URL des generierten Videos

status

string

Status der Aufgabe (pending, processing, completed, failed)

## Beispiele

### Eingaben
    
    
    {
      "duration": 2,
      "fps": 24,
      "generate_audio": false,
      "prompt": "A single red maple leaf resting on a plain white background.",
      "resolution": "1280x720"
    }
    

### Ausgaben
    
    
    {
      "completed_at": "2026-01-01T00:02:10Z",
      "created_at": "2026-01-01T00:00:00Z",
      "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
      "result": {
        "video_url": "https://example.invalid/ltx/generated.mp4"
      },
      "status": "completed"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/ltx/ltx-2-5-fast/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/ltx/ltx-2-5-fast/code)

[Krea 3](https://docs.comfy.org/de/development/comfy-router/models/krea/krea-3/code)[LTX 2.5 Pro](https://docs.comfy.org/de/development/comfy-router/models/ltx/ltx-2-5-pro/code)
