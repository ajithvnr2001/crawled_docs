---
url: https://docs.comfy.org/de/development/comfy-router/models/runway/aleph2/code/
title: Aleph 2 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:18.041912+00:00
---

# Aleph 2 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/runway/aleph2/code/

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



Runway

# Aleph 2 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie runway/aleph2 über Comfy Router auf: Endpunkt, Form der Anfrage und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `runway/aleph2`, bereitgestellt von Comfy Router von Runway. **Eingabe:** Video, Text, Bild · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `runway/aleph2` **Endpunkt:** `POST https://api.comfy.org/v2/models/runway/aleph2`

  * Auf das Ergebnis warten

  * In Warteschlange einreihen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "runway/aleph2",
            {
                "promptText": "recolor the scene in cool blue tones",
                "videoUri": "https://test-videos.co.uk/vids/bigbuckbunny/mp4/h264/360/Big_Buck_Bunny_360_10s_1MB.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("runway/aleph2", {
      promptText: "recolor the scene in cool blue tones",
      videoUri: "https://test-videos.co.uk/vids/bigbuckbunny/mp4/h264/360/Big_Buck_Bunny_360_10s_1MB.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/runway/aleph2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"promptText\": \"recolor the scene in cool blue tones\", \"videoUri\": \"https://test-videos.co.uk/vids/bigbuckbunny/mp4/h264/360/Big_Buck_Bunny_360_10s_1MB.mp4\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/runway/aleph2/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgerufen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abruf.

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
                "runway/aleph2",
                {
                    "promptText": "recolor the scene in cool blue tones",
                    "videoUri": "https://test-videos.co.uk/vids/bigbuckbunny/mp4/h264/360/Big_Buck_Bunny_360_10s_1MB.mp4",
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess benötigt
    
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
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("runway/aleph2", {
      promptText: "recolor the scene in cool blue tones",
      videoUri: "https://test-videos.co.uk/vids/bigbuckbunny/mp4/h264/360/Big_Buck_Bunny_360_10s_1MB.mp4",
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/runway/aleph2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"promptText\": \"recolor the scene in cool blue tones\", \"videoUri\": \"https://test-videos.co.uk/vids/bigbuckbunny/mp4/h264/360/Big_Buck_Bunny_360_10s_1MB.mp4\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die von jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/runway/aleph2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/runway/aleph2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

contentModeration

object

Einstellungen, die das Verhalten des Inhaltsmoderationssystems beeinflussen.

contentModeration.publicFigureThreshold

string

Wenn auf `low` gesetzt, ist das Inhaltsmoderationssystem weniger streng dabei, Generierungen zu verhindern, die erkennbare öffentliche Personen enthalten.Mögliche Werte: `auto`, `low`

keyframes

object[]

Zeitgesteuerte Guidance-Bilder, die an bestimmten Punkten im Eingabevideo platziert werden. Bis zu 5 Keyframes.

model

string

Modell, das für die Generierung verwendet wird. Auf der Comfy-Router-Route `POST /v2/models/runway/{model}` wird dieses Feld aus dem Pfad übernommen und DARF NICHT gesendet werden; auf der v1-Route `POST /proxy/runway/video_to_video` ist es erforderlich und auf die RunwayVideoToVideoModelEnum (`aleph2`) beschränkt.

promptImage

object[]

Eine Liste von bis zu 5 Bild-Keyframes, die die Bearbeitung an bestimmten Punkten im Video steuern.

promptImage[].position

`first`, `last` | object

erforderlich

Die Position im Ausgabevideo, an der das Bild angewendet werden soll.

promptImage[].uri

string

erforderlich

Eine HTTPS-URL, Runway- oder Daten-URI mit einem codierten Bild.

promptText

string

erforderlich

Ein nicht leerer String mit bis zu 1000 Zeichen, der beschreibt, was in der Ausgabe erscheinen soll.

seed

integer

Zufälliger Seed für die Generierung.Bereich: `0` bis `4294967295`Format: `int64`

videoUri

string

erforderlich

Das zu bearbeitende Eingabevideo (HTTPS-URL, Runway-Upload-URI oder Daten-URI). Muss 30 Sekunden oder kürzer sein.

Generiert aus dem Schema, das der Router unter `GET /v2/models/runway/aleph2/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

createdAt

string (date-time)

erforderlich

Zeitstempel der AufgabenerstellungFormat: `date-time`

id

string

erforderlich

Aufgaben-ID

output

string[]

Die Asset-URLs der abgeschlossenen Generierung: Bei `runway/gen4_turbo` und `runway/aleph2` ist jedes Element eine VIDEO-URL. Vorhanden, sobald die Aufgabe erfolgreich beendet wurde; diese Liste IST das Ergebnis.

progress

number

Gleitkommawert zwischen 0 und 1, der den Fortschritt der Aufgabe angibt. Nur verfügbar, wenn status RUNNING ist.Bereich: `0` bis `1`Format: `float`

status

string

erforderlich

Mögliche Statuswerte für eine Runway-Aufgabe.Mögliche Werte: `SUCCEEDED`, `RUNNING`, `FAILED`, `PENDING`, `CANCELLED`, `THROTTLED`

## Beispiele

### Eingaben
    
    
    {
      "promptText": "recolor the scene in cool blue tones",
      "videoUri": "https://test-videos.co.uk/vids/bigbuckbunny/mp4/h264/360/Big_Buck_Bunny_360_10s_1MB.mp4"
    }
    

### Ausgaben
    
    
    {
      "createdAt": "2027-01-01T00:00:00Z",
      "id": "5f7c1b28-9a03-4e61-8d2f-1b2c3d4e5f60",
      "output": [
        "https://example.invalid/runway/gen4_turbo/generated.mp4"
      ],
      "status": "SUCCEEDED"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/runway/aleph2/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/runway/aleph2/code)

[Recraft V4](https://docs.comfy.org/de/development/comfy-router/models/recraft/recraftv4/code)[Gen 4 Image](https://docs.comfy.org/de/development/comfy-router/models/runway/gen4-image/code)
