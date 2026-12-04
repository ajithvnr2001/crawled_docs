---
url: https://docs.comfy.org/de/development/comfy-router/models/synclabs/sync-3/code/
title: Sync 3 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:20.790930+00:00
---

# Sync 3 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/synclabs/sync-3/code/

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



Synclabs

# Sync 3 mit Comfy Router verwenden

Seite kopierenSeite kopieren

synclabs/sync-3 über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `synclabs/sync-3`, bereitgestellt durch Comfy Router von Synclabs. **Eingabe:** Video, Bild, Audio, Text · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `synclabs/sync-3` **Endpunkt:** `POST https://api.comfy.org/v2/models/synclabs/sync-3`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "synclabs/sync-3",
            {
                "input": [
                    {
                        "type": "video",
                        "url": "https://example.invalid/synclabs/sync-3/speaker.mp4",
                    },
                    {
                        "type": "audio",
                        "url": "https://example.invalid/synclabs/sync-3/voiceover.wav",
                    },
                ],
                "options": {
                    "sync_mode": "bounce",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("synclabs/sync-3", {
      input: [
        {
          type: "video",
          url: "https://example.invalid/synclabs/sync-3/speaker.mp4",
        },
        {
          type: "audio",
          url: "https://example.invalid/synclabs/sync-3/voiceover.wav",
        },
      ],
      options: {
        sync_mode: "bounce",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/synclabs/sync-3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": [{\"type\":\"video\",\"url\":\"https://example.invalid/synclabs/sync-3/speaker.mp4\"},{\"type\":\"audio\",\"url\":\"https://example.invalid/synclabs/sync-3/voiceover.wav\"}], \"options\": {\"sync_mode\":\"bounce\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/synclabs/sync-3/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [In der Warteschlange abholen](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung Schritt für Schritt.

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
                "synclabs/sync-3",
                {
                    "input": [
                        {
                            "type": "video",
                            "url": "https://example.invalid/synclabs/sync-3/speaker.mp4",
                        },
                        {
                            "type": "audio",
                            "url": "https://example.invalid/synclabs/sync-3/voiceover.wav",
                        },
                    ],
                    "options": {
                        "sync_mode": "bounce",
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, wobei die vom Server genannte Retry-After-Zeit abgewartet wird.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("synclabs/sync-3", {
      input: [
        {
          type: "video",
          url: "https://example.invalid/synclabs/sync-3/speaker.mp4",
        },
        {
          type: "audio",
          url: "https://example.invalid/synclabs/sync-3/voiceover.wav",
        },
      ],
      options: {
        sync_mode: "bounce",
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, wobei die vom Server genannte Retry-After-Zeit abgewartet wird.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/synclabs/sync-3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": [{\"type\":\"video\",\"url\":\"https://example.invalid/synclabs/sync-3/speaker.mp4\"},{\"type\":\"audio\",\"url\":\"https://example.invalid/synclabs/sync-3/voiceover.wav\"}], \"options\": {\"sync_mode\":\"bounce\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, wobei die in jeder Antwort genannten Retry-After-Sekunden abgewartet werden.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/synclabs/sync-3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/synclabs/sync-3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

dubParams

object

Dubbing-Parameter, die an eine Generate-Anfrage von Sync Labs angehängt werden

dubParams.numSpeakers

integer

Anzahl der Sprecher im Quellvideo; 0 aktiviert die automatische Erkennung

dubParams.providerName

string

erforderlich

Anbieter für das Dubbing (z. B. elevenlabs)

dubParams.sourceLang

string

Quellsprachcode; Standardwert ist auto

dubParams.targetLang

string

erforderlich

Zielsprachcode für das Dubbing

input

object[]

erforderlich

Eingabeelemente; genau eine visuelle Eingabe (Video oder Bild) und eine Audio- oder Texteingabe

input[].assetId

string

ID eines Assets aus der Medienbibliothek von Sync Labs

input[].provider

object

Konfiguration des Text-to-Speech-Anbieters für eine Texteingabe von Sync Labs

input[].provider.name

string

erforderlich

Name des TTS-Anbieters (z. B. elevenlabs)

input[].provider.script

string

erforderlich

Skript, das für die Generierung verwendet wird

input[].provider.similarityBoost

number

Wie stark die KI an der Originalstimme bleiben sollFormat: `double`

input[].provider.stability

number

Stimmstabilität; niedrigere Werte ermöglichen eine größere emotionale BandbreiteFormat: `double`

input[].provider.voiceId

string

erforderlich

Sync-Voice-ID (geklonte Stimme aus dem Studio) oder ElevenLabs Voice ID

input[].refId

string

Referenzbezeichner, der diese Eingabe mit Segmentdefinitionen verknüpft

input[].segments_frames

integer[][]

Veraltet. Verwenden Sie stattdessen das Array segments auf oberster Ebene.

input[].segments_secs

number[][]

Veraltet. Verwenden Sie stattdessen das Array segments auf oberster Ebene.

input[].type

string

erforderlich

Eingabetyp (video, image, audio oder text)

input[].url

string

URL der Medien, die für die Generierung verwendet werden

model

string

Name des für die Generierung zu verwendenden Modells; nur sync-3 wird unterstützt. Auf der Comfy-Router-Route `POST /v2/models/synclabs/{model}` wird dieses Feld aus dem Pfad übernommen und kann weggelassen werden.

options

object

Zusätzliche Optionen, die für eine Generierung mit Sync Labs verfügbar sind

options.active_speaker_detection

object

Konfiguration der Erkennung des aktiven Sprechers

options.active_speaker_detection.auto_detect

boolean

Ob der aktive Sprecher automatisch erkannt und die Generierung auf ihn angewendet wird

options.active_speaker_detection.bounding_boxes

integer[][]

Array von Begrenzungsrahmen [x1, y1, x2, y2] pro Frame für das erkannte Gesicht

options.active_speaker_detection.bounding_boxes_url

string

URL zu einer JSON-Datei mit Begrenzungsrahmen

options.active_speaker_detection.coordinates

integer[]

Pixelkoordinaten [x, y] im Quellvideoframe, das durch frame_number angegeben wird

options.active_speaker_detection.frame_number

integer

Frame-Index, der zu den angegebenen Koordinaten für die manuelle Sprecherauswahl gehört

options.active_speaker_detection.v3

boolean

Ob ASD v3 verwendet wird

options.model_mode

string

Bearbeitungsbereich für das Modell (lips, face, head); funktioniert nur mit react-1

options.occlusion_detection_enabled

boolean

Ob Verdeckungen während der Generierung erkannt werden

options.prompt

string

Emotions-Prompt; funktioniert nur mit react-1

options.sync_mode

string

Wie mit Dauerabweichungen zwischen Video und Audio umgegangen wird (bounce, loop, cut_off, silence, remap)

options.temperature

number

Wie ausdrucksstark das Lipsync sein kann, 0 bis 1Format: `double`

outputFileName

string

Basisdateiname für die generierte Ausgabe ohne Erweiterung

projectId

string

Diese Generierung optional einem Sync-Labs-Projekt zuordnen

segments

object[]

Segmentdefinitionen, die unterschiedliche Audioeingaben auf unterschiedliche Videosegmente anwenden

segments[].audioInput

object

erforderlich

Audioeingabekonfiguration für ein bestimmtes Segment

segments[].audioInput.endTime

number

Optionale Endzeit in Sekunden, um das referenzierte Audio zu beschneidenFormat: `double`

segments[].audioInput.refId

string

erforderlich

Referenz-ID der Audio- oder Text-to-Speech-Eingabe, die für dieses Segment verwendet wird

segments[].audioInput.startTime

number

Optionale Startzeit in Sekunden, um das referenzierte Audio zu beschneidenFormat: `double`

segments[].endTime

number

erforderlich

Endzeit des Segments in SekundenFormat: `double`

segments[].optionsOverride

object

Generierungsoptionen für ein bestimmtes Segment überschreiben

segments[].optionsOverride.active_speaker_detection

object

Konfiguration der Erkennung des aktiven Sprechers

segments[].optionsOverride.active_speaker_detection.auto_detect

boolean

Ob automatisch der aktive Sprecher erkannt und die Generierung auf ihn angewendet werden soll

segments[].optionsOverride.active_speaker_detection.bounding_boxes

integer[][]

Array von Begrenzungsrahmen [x1, y1, x2, y2] pro Frame für das erkannte Gesicht

segments[].optionsOverride.active_speaker_detection.bounding_boxes_url

string

URL zu einer JSON-Datei, die Begrenzungsrahmen enthält

segments[].optionsOverride.active_speaker_detection.coordinates

integer[]

Pixelkoordinaten [x, y] im Quellvideo-Frame, der durch frame_number identifiziert wird

segments[].optionsOverride.active_speaker_detection.frame_number

integer

Frame-Index, der den angegebenen Koordinaten für die manuelle Sprecherauswahl entspricht

segments[].optionsOverride.active_speaker_detection.v3

boolean

Ob ASD v3 verwendet werden soll

segments[].optionsOverride.occlusion_detection_enabled

boolean

Überschreibt die Verdeckungserkennung für dieses Segment

segments[].optionsOverride.sync_mode

string

Überschreibt den Synchronisierungsmodus für dieses Segment

segments[].optionsOverride.temperature

number

Überschreibt die Temperatur (0-1) für dieses SegmentFormat: `double`

segments[].startTime

number

erforderlich

Startzeit des Segments in SekundenFormat: `double`

webhookUrl

string

Webhook-URL für Aktualisierungen des Generierungsstatus

Generiert aus dem Schema, das der Router unter `GET /v2/models/synclabs/sync-3/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

createdAt

string

Datum und Uhrzeit der Erstellung der Generierung

error

string

Die Fehlermeldung, wenn die Generierung fehlgeschlagen ist

errorCode

string

Stabiler, maschinenlesbarer Fehlercode, wenn die Generierung fehlgeschlagen ist

id

string

Eindeutige Kennung für die Generierung

input

object[]

Die für die Generierung verwendeten Eingabeelemente

input[].assetId

string

ID eines Assets aus der Medienbibliothek von Sync Labs

input[].provider

object

Konfiguration des Text-to-Speech-Anbieters für eine Texteingabe von Sync Labs

input[].provider.name

string

erforderlich

Name des TTS-Anbieters (z. B. elevenlabs)

input[].provider.script

string

erforderlich

Skript, das für die Generierung verwendet wird

input[].provider.similarityBoost

number

Wie stark die KI an der ursprünglichen Stimme bleiben sollFormat: `double`

input[].provider.stability

number

Stimmstabilität; niedrigere Werte ermöglichen eine breitere emotionale BandbreiteFormat: `double`

input[].provider.voiceId

string

erforderlich

Sync-Stimmen-ID (geklonte Stimme aus dem Studio) oder ElevenLabs-Stimmen-ID

input[].refId

string

Referenzkennung, mit der diese Eingabe mit Segmentdefinitionen verknüpft wird

input[].segments_frames

integer[][]

Veraltet: Verwenden Sie stattdessen das Array segments auf oberster Ebene

input[].segments_secs

number[][]

Veraltet: Verwenden Sie stattdessen das Array segments auf oberster Ebene

input[].type

string

erforderlich

Eingabetyp (video, image, audio oder text)

input[].url

string

URL der für die Generierung zu verwendenden Medien

model

string

Der Name des für die Generierung verwendeten Modells

options

object

Zusätzliche Optionen, die für eine Sync Labs-Generierung verfügbar sind

options.active_speaker_detection

object

Konfiguration der Erkennung des aktiven Sprechers

options.active_speaker_detection.auto_detect

boolean

Ob automatisch der aktive Sprecher erkannt und die Generierung auf ihn angewendet werden soll

options.active_speaker_detection.bounding_boxes

integer[][]

Array von Begrenzungsrahmen [x1, y1, x2, y2] pro Frame für das erkannte Gesicht

options.active_speaker_detection.bounding_boxes_url

string

URL zu einer JSON-Datei mit Begrenzungsrahmen

options.active_speaker_detection.coordinates

integer[]

Pixelkoordinaten [x, y] im Quellvideoframe, das durch frame_number identifiziert wird

options.active_speaker_detection.frame_number

integer

Frame-Index, der den angegebenen Koordinaten für die manuelle Sprecherauswahl entspricht

options.active_speaker_detection.v3

boolean

Ob ASD v3 verwendet werden soll

options.model_mode

string

Bearbeitungsbereich für das Modell (lips, face, head); funktioniert nur mit react-1

options.occlusion_detection_enabled

boolean

Ob während der Generierung eine Verdeckung erkannt werden soll

options.prompt

string

Emotion-Prompt; funktioniert nur mit react-1

options.sync_mode

string

Wie mit Dauerabweichungen zwischen Video und Audio umgegangen wird (bounce, loop, cut_off, silence, remap)

options.temperature

number

Wie ausdrucksstark Lipsync sein kann, 0 bis 1Format: `double`

outputDuration

number

Die Dauer der Ausgabemedien in SekundenFormat: `double`

outputFileName

string

Der bereinigte Dateiname, der auf die Ausgabemedien angewendet wird

outputUrl

string

Die URL der Ausgabemedien

projectId

string

Die ID des Projekts, dem diese Generierung zugeordnet ist

segmentOutputUrl

string

Die URL der Segment-Ausgabemedien

segments

object[]

Die Segmente der Generierung

segments[].audioInput

object

erforderlich

Konfiguration der Audioeingabe für ein bestimmtes Segment

segments[].audioInput.endTime

number

Optionale Endzeit in Sekunden zum Zuschneiden des referenzierten AudiosFormat: `double`

segments[].audioInput.refId

string

erforderlich

Referenz-ID der Audio- oder Text-to-Speech-Eingabe, die für dieses Segment verwendet werden soll

segments[].audioInput.startTime

number

Optionale Startzeit in Sekunden zum Zuschneiden des referenzierten AudiosFormat: `double`

segments[].endTime

number

erforderlich

Endzeit des Segments in SekundenFormat: `double`

segments[].optionsOverride

object

Überschreibt die Generierungsoptionen für ein bestimmtes Segment

segments[].optionsOverride.active_speaker_detection

object

Konfiguration der Erkennung des aktiven Sprechers

segments[].optionsOverride.active_speaker_detection.auto_detect

boolean

Ob automatisch erkannt und die Generierung auf den aktiven Sprecher angewendet werden soll

segments[].optionsOverride.active_speaker_detection.bounding_boxes

integer[][]

Array von Begrenzungsrahmen [x1, y1, x2, y2] pro Frame für das erkannte Gesicht

segments[].optionsOverride.active_speaker_detection.bounding_boxes_url

string

URL zu einer JSON-Datei mit Begrenzungsrahmen

segments[].optionsOverride.active_speaker_detection.coordinates

integer[]

Pixelkoordinaten [x, y] im Frame des Quellvideos, das durch frame_number identifiziert wird

segments[].optionsOverride.active_speaker_detection.frame_number

integer

Frame-Index, der den angegebenen Koordinaten für die manuelle Sprecherauswahl entspricht

segments[].optionsOverride.active_speaker_detection.v3

boolean

Ob ASD v3 verwendet werden soll

segments[].optionsOverride.occlusion_detection_enabled

boolean

Verdeckungserkennung für dieses Segment überschreiben

segments[].optionsOverride.sync_mode

string

Sync-Modus für dieses Segment überschreiben

segments[].optionsOverride.temperature

number

Temperatur (0-1) für dieses Segment überschreibenFormat: `double`

segments[].startTime

number

erforderlich

Startzeit des Segments in SekundenFormat: `double`

status

string

Der Status der Generierung (PENDING, PROCESSING, COMPLETED, NO_OP, FAILED, REJECTED). NO_OP ist terminal; es wurde kein Lip-Sync angewendet, `outputUrl` ist das unveränderte Eingabevideo (zuzüglich eventuell generierter Sprache), Sync berechnet keine Kosten für Lip-Sync und Comfy stellt dem Aufrufer keine Kosten in Rechnung.

synthesizedAudioUrl

string

Die URL des aus einer Texteingabe (TTS) synthetisierten Audios

webhookUrl

string

Die URL des Webhook-Endpunkts

## Beispiele

### Eingaben
    
    
    {
      "input": [
        {
          "type": "video",
          "url": "https://example.invalid/synclabs/sync-3/speaker.mp4"
        },
        {
          "type": "audio",
          "url": "https://example.invalid/synclabs/sync-3/voiceover.wav"
        }
      ],
      "options": {
        "sync_mode": "bounce"
      }
    }
    

### Ausgaben
    
    
    {
      "createdAt": "2026-01-01T00:00:00.000Z",
      "id": "9a3d0c1e-0000-4000-8000-000000000000",
      "model": "sync-3",
      "outputDuration": 4.25,
      "outputFileName": "lipsync",
      "outputUrl": "https://example.invalid/synclabs/sync-3/output.mp4",
      "status": "COMPLETED"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/synclabs/sync-3/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/synclabs/sync-3/code)

[Upscale Fast](https://docs.comfy.org/de/development/comfy-router/models/stability/upscale-fast/code)[Hunyuan 3D Part](https://docs.comfy.org/de/development/comfy-router/models/tencent/hunyuan-3d-part/code)
