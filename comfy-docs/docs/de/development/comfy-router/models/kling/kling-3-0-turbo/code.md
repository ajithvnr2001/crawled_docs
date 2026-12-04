---
url: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-3-0-turbo/code/
title: Kling 3.0 Turbo mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:08.725393+00:00
---

# Kling 3.0 Turbo mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-3-0-turbo/code/

## Auf dieser Seite

Nach oben

  * Schnellstart
  * Bereitstellende Anbieter
  * Schema
    * Eingaben
    * Ausgaben
  * Beispiele
    * Eingaben
    * Ausgaben
  * Bevor Sie live gehen



Kling

# Kling 3.0 Turbo mit Comfy Router verwenden

Seite kopierenSeite kopieren

kling/kling-3.0-turbo über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `kling/kling-3.0-turbo`, bereitgestellt von Comfy Router von Kling. **Eingabe:** Text · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `kling/kling-3.0-turbo` **Endpunkt:** `POST https://api.comfy.org/v2/models/kling/kling-3.0-turbo`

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
            "kling/kling-3.0-turbo",
            {
                "prompt": "A neon-lit alley in the rain, slow dolly forward.",
                "settings": {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "resolution": "1080p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("kling/kling-3.0-turbo", {
      prompt: "A neon-lit alley in the rain, slow dolly forward.",
      settings: {
        aspect_ratio: "16:9",
        duration: 5,
        resolution: "1080p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-3.0-turbo \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\", \"settings\": {\"aspect_ratio\":\"16:9\",\"duration\":5,\"resolution\":\"1080p\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/kling/kling-3.0-turbo/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem oder einem anderen Prozess. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) führt durch Status, Abbruch und Abholung.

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
                "kling/kling-3.0-turbo",
                {
                    "prompt": "A neon-lit alley in the rain, slow dolly forward.",
                    "settings": {
                        "aspect_ratio": "16:9",
                        "duration": 5,
                        "resolution": "1080p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, dabei das vom Server genannte Retry-After abwarten.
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
    const handle = await comfy.models.submit("kling/kling-3.0-turbo", {
      prompt: "A neon-lit alley in the rain, slow dolly forward.",
      settings: {
        aspect_ratio: "16:9",
        duration: 5,
        resolution: "1080p",
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-3.0-turbo/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A neon-lit alley in the rain, slow dolly forward.\", \"settings\": {\"aspect_ratio\":\"16:9\",\"duration\":5,\"resolution\":\"1080p\"}}"
    
    # 2. Abfragen, bis status COMPLETED ist, dabei die Retry-After-Sekunden aus jeder Antwort abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-3.0-turbo/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/kling/kling-3.0-turbo/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Bereitstellende Anbieter

Dieses Modell wird direkt von Comfy Router bereitgestellt, sofern die Anfrage keinen anderen Anbieter angibt. Die folgenden Anbieter stellen es ebenfalls bereit, über denselben Endpunkt und mit derselben Modell-ID, ausgewählt über den Query-Parameter `model_provider`.

  * **Comfy** (Standard): `POST https://api.comfy.org/v2/models/kling/kling-3.0-turbo`
  * **Higgsfield** , als `higgsfield/higgsfield-kling-3-turbo`: `POST https://api.comfy.org/v2/models/kling/kling-3.0-turbo?model_provider=higgsfield`

`strict_mode` ist standardmäßig false, daher übersetzt Router den auf dieser Seite dokumentierten nativen Request-Body in das eigene Schema des Anbieters und übersetzt die Antwort zurück. Siehe [`model_provider`, `strict_mode` und `fallback_provider`](https://docs.comfy.org/de/development/comfy-router/reference#post-v2modelsprovidermodel) in der API-Referenz und [Bereitstellende Anbieter](https://docs.comfy.org/de/development/comfy-router/providers) für jedes Modell, das auf diese Weise geroutet wird.

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"16:9\""

Seitenverhältnis des VideosMögliche Werte: `16:9`, `9:16`, `1:1`

duration

string

Standard:"\"5\""

Videolänge in SekundenMögliche Werte: `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`

options

object

Allgemeine Konfiguration wie Callback-Adresse und Optionen für Wasserzeichen.

options.callback_url

string

Callback-Benachrichtigungs-URL für Aufgabenergebnisse. Der Server benachrichtigt, wenn sich der Aufgabenstatus ändert. Wird ignoriert: comfy-api verwirft dieses Feld vor der Weiterleitung; Comfy Router fragt in Ihrem Namen ab.

options.external_task_id

string

Benutzerdefinierte Aufgaben-ID. Überschreibt die vom System erzeugte Aufgaben-ID nicht, kann aber für Abfragen verwendet werden. Muss innerhalb eines einzelnen Benutzerkontos eindeutig sein. Wird ignoriert: comfy-api verwirft dieses Feld vor der Weiterleitung; Comfy Router fragt in Ihrem Namen ab.

options.watermark_info

object

Ob zusätzlich Ergebnisse mit Wasserzeichen generiert werden. Benutzerdefinierte Wasserzeichen werden nicht unterstützt.

options.watermark_info.enabled

boolean

true bedeutet, ein Ergebnis mit Wasserzeichen zu generieren, false bedeutet, keines zu generieren. Standard: false.

prompt

string

erforderlich

Prompt, der sowohl positive als auch negative Beschreibungen enthalten kann. Empfohlene Länge unter 2500 Zeichen. Multi-Shot-Videos verwenden das Format „shot n, m, words; shot n, m, words;“.

settings

object

Ausgabekonfiguration wie Auflösung, Seitenverhältnis und Dauer.

settings.aspect_ratio

string

Seitenverhältnis (Breite:Höhe) der generierten Frames. Eines von „16:9“, „9:16“ oder „1:1“. Standard „16:9“.Mögliche Werte: `16:9`, `9:16`, `1:1`

settings.duration

integer

Videolänge in Sekunden. Unterstützte Werte 3 bis 15. Standard 5.Bereich: `3` bis `15`

settings.resolution

string

Klarheit des generierten Videos. Eines von „720p“ oder „1080p“. Standard „720p“.Mögliche Werte: `720p`, `1080p`

Generiert aus dem Schema, das Router unter `GET /v2/models/kling/kling-3.0-turbo/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

integer

Fehlercode. 0 zeigt Erfolg an.

data

object[]

Aufgaben, die der Abfrage entsprechen.

data[].create_time

integer

Erstellungszeit der Aufgabe. Unix-Zeitstempel in Millisekunden.Format: `int64`

data[].external_id

string

Die benutzerdefinierte Aufgaben-ID für diese Aufgabe, falls vorhanden.

data[].id

string

Die Aufgaben-ID.

data[].message

string

Statusinformationen zur Aufgabe; zeigt den Fehlergrund an, wenn die Aufgabe fehlschlägt.

data[].outputs

object[]

Generierte Ausgänge für die Aufgabe.

data[].outputs[].duration

string

Dauer des generierten Videos in Sekunden.

data[].outputs[].group_id

string

Gruppierungsmarkierung, nur bei gruppierten Bildern vorhanden.

data[].outputs[].id

string

Vom System generierte Ausgabe-ID.

data[].outputs[].mp3_duration

string

Dauer des generierten MP3-Audios in Sekunden.

data[].outputs[].mp3_url

string

MP3-URL des generierten Audios (gegen Hotlinking geschützt).

data[].outputs[].name

string

Name des generierten Materials.

data[].outputs[].owned_by

string

Quelle des Materials. “kling” bezeichnet die offizielle Bibliothek; Zahlen sind Ersteller-IDs.

data[].outputs[].status

string

Status des Materials. Einer von “succeeded” oder “deleted”.

data[].outputs[].type

string

Inhaltstyp der Ausgabe. Einer von “video”, “image”, “audio”, “voice” oder “element”.

data[].outputs[].url

string

URL des generierten Ergebnisses (gegen Hotlinking geschützt). Wird nach 30 Tagen gelöscht.

data[].outputs[].watermark_url

string

URL des Ergebnisses mit Wasserzeichen (gegen Hotlinking geschützt).

data[].outputs[].wav_duration

string

Dauer des generierten WAV-Audios in Sekunden.

data[].outputs[].wav_url

string

WAV-URL des generierten Audios (gegen Hotlinking geschützt).

data[].status

string

Aufgabenstatus. Einer von “submitted”, “processing”, “succeeded” oder “failed”.

data[].update_time

integer

Aktualisierungszeit der Aufgabe. Unix-Zeitstempel in Millisekunden.Format: `int64`

message

string

Fehlermeldung.

request_id

string

Vom System generierte Anfrage-ID.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "A neon-lit alley in the rain, slow dolly forward.",
      "settings": {
        "aspect_ratio": "16:9",
        "duration": 5,
        "resolution": "1080p"
      }
    }
    

### Ausgaben
    
    
    {
      "code": 0,
      "data": [
        {
          "create_time": 1798761600000,
          "id": "kling-v2-task-7c8d9e0f1a2b",
          "message": "",
          "outputs": [
            {
              "duration": "5",
              "id": "kling-v2-output-2b1a0f9e8d7c",
              "type": "video",
              "url": "https://example.invalid/kling/v2/generated.mp4"
            }
          ],
          "status": "succeeded",
          "update_time": 1798761820000
        }
      ],
      "message": "SUCCEED",
      "request_id": "3d7e5c91-0b42-4f68-9a13-8e2c6d4b0a75"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/kling/kling-3-0-turbo/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/kling/kling-3-0-turbo/code)

[Kelly Seedance 2.5](https://docs.comfy.org/de/development/comfy-router/models/kelly/kelly-seedance-2-5/code)[Kling 4.0 Flash](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-4-0-flash/code)
