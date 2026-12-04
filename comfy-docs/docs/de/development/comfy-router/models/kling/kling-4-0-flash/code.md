---
url: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-4-0-flash/code/
title: Kling 4.0 Flash mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:07.976488+00:00
---

# Kling 4.0 Flash mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-4-0-flash/code/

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



Kling

# Kling 4.0 Flash mit Comfy Router verwenden

Seite kopierenSeite kopieren

kling/kling-4.0-flash über Comfy Router aufrufen: Endpoint, Anfrageform und Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `kling/kling-4.0-flash`, bereitgestellt von Comfy Router von Kling. **Eingabe:** Text, Bild, Video · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über direktes HTTP. **Modell-ID:** `kling/kling-4.0-flash` **Endpunkt:** `POST https://api.comfy.org/v2/models/kling/kling-4.0-flash`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "kling/kling-4.0-flash",
            {
                "contents": [
                    {
                        "text": "The fox turns toward the camera.",
                        "type": "prompt",
                    },
                    {
                        "type": "first_frame",
                        "url": "https://example.com/fox.png",
                    },
                ],
                "settings": {
                    "duration": 5,
                    "resolution": "720p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("kling/kling-4.0-flash", {
      contents: [
        {
          text: "The fox turns toward the camera.",
          type: "prompt",
        },
        {
          type: "first_frame",
          url: "https://example.com/fox.png",
        },
      ],
      settings: {
        duration: 5,
        resolution: "720p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-4.0-flash \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"The fox turns toward the camera.\",\"type\":\"prompt\"},{\"type\":\"first_frame\",\"url\":\"https://example.com/fox.png\"}], \"settings\": {\"duration\":5,\"resolution\":\"720p\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/kling/kling-4.0-flash/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "kling/kling-4.0-flash",
                {
                    "contents": [
                        {
                            "text": "The fox turns toward the camera.",
                            "type": "prompt",
                        },
                        {
                            "type": "first_frame",
                            "url": "https://example.com/fox.png",
                        },
                    ],
                    "settings": {
                        "duration": 5,
                        "resolution": "720p",
                    },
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("kling/kling-4.0-flash", {
      contents: [
        {
          text: "The fox turns toward the camera.",
          type: "prompt",
        },
        {
          type: "first_frame",
          url: "https://example.com/fox.png",
        },
      ],
      settings: {
        duration: 5,
        resolution: "720p",
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201, request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-4.0-flash/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"The fox turns toward the camera.\",\"type\":\"prompt\"},{\"type\":\"first_frame\",\"url\":\"https://example.com/fox.png\"}], \"settings\": {\"duration\":5,\"resolution\":\"720p\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-4.0-flash/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/kling/kling-4.0-flash/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

contents

object[]

Der Prompt und die Eingabemedien. Die Elementtypen bestimmen die Kling 4.0 Flash-Operation: Enthält die Liste nur “prompt”- und “first_frame”-Elemente, wird Bild zu Video gewählt (ein Prompt und ein erstes Frame, höchstens 2 Elemente); enthält sie einen anderen Elementtyp, wird Omni-Video gewählt; fehlt `contents` oder ist es leer (oder null), bleibt es bei Text zu Video. Omni-Video akzeptiert “prompt”-, “first_frame”-, “refer_image”-, “feature_video”-, “base_video”- und “element”-Elemente, insgesamt bis zu 16 Elemente, davon höchstens 10 Bilder (“first_frame” und “refer_image”), 5 Videos (“feature_video” und “base_video”, höchstens ein “base_video”) und 7 Elemente; eine Anfrage, die eines dieser Limits überschreitet oder ein “middle_frame”-, “last_frame”- oder “voice”-Element enthält, wird mit einem 422 abgelehnt, das `contents` nennt. Um ein Subjekt zu verwenden, fügen Sie ein Element `{"type": "element", "element_id": "<Kling element ID>", "id": "hero"}` hinzu; das Prompt-Element verweist als @hero darauf. Element-IDs gehören zu dem Kling-Konto, das sie erstellt hat.

contents[].element_id

string

Kling-Element-ID, wenn type “element” ist. Ein Element ist ein Subjekt (eine Figur oder ein Objekt), das bereits auf Kling existiert; dieses Element benennt es und lädt es nicht hoch. Kling beschränkt Element-IDs auf das Kling-Konto, das sie erstellt hat, daher lässt sich eine ID, die auf einem anderen Kling-Konto erstellt wurde, nicht auflösen. Bis zu 7 Elemente pro Omni-Video-Anfrage. Ein Figuren-Element in einem Video wird zum Tarif für Videoeingaben abgerechnet; comfy-api kann es nicht anhand der `element_id` erkennen, daher kann die Schätzung es zum niedrigeren Tarif zählen.

contents[].id

string

Referenz-ID für diese Eingabe, vom Aufrufer gewählt, die der Prompt als @id verwendet. Muss innerhalb der Aufgabe eindeutig sein. Erforderlich für “element” und “voice”.

contents[].text

string

Text-Prompt, wenn type “prompt” ist. Bis zu 26.000 englische Zeichen oder 11.000 nicht-englische Zeichen; comfy-api erzwingt 1 bis 26.000 Zeichen, und Kling selbst lehnt längere nicht-englische Texte ab. Verweisen Sie auf ein anderes Element, indem Sie @ gefolgt von der `id` dieses Elements schreiben: mit einem element-Element, dessen `id` “hero” ist, und einem voice-Element, dessen `id` “narrator” ist, schreiben Sie zum Beispiel “@hero walks into the room and @narrator says hello”.

contents[].type

string

erforderlich

Eingabetyp. Bild zu Video akzeptiert nur “prompt”, “first_frame”, “middle_frame” und “last_frame” und lehnt jeden anderen Typ ab. Omni-Video akzeptiert außerdem “refer_image”, “feature_video” (ein Referenzvideo), “base_video” (das zu bearbeitende Video, höchstens eines), “element” (ein Subjekt, benannt durch `element_id`) und “voice” (eine Stimme, benannt durch `voice_id`). Kling 4.0 Flash akzeptiert sowohl auf seinen /proxy-Routen für Bild zu Video und Omni-Video als auch als Comfy Router-ID kling/kling-4.0-flash eine engere Auswahl als Kling 4.0: “prompt” und “first_frame” für Bild zu Video sowie “prompt”, “first_frame”, “refer_image”, “feature_video”, “base_video” und “element” für Omni-Video, ohne “voice”.Mögliche Werte: `prompt`, `first_frame`, `middle_frame`, `last_frame`, `refer_image`, `feature_video`, `base_video`, `element`, `voice`

contents[].url

string

Bild- oder Video-URL, wenn type ein Frame, “refer_image”, “feature_video” oder “base_video” ist. Bilder dürfen auch Base64 sein. Bilder sind .jpg, .jpeg oder .png mit bis zu 30 MB, mindestens 300 px pro Seite, mit einem Seitenverhältnis zwischen 2:5 und 5:2. Videos sind .mp4 oder .mov mit bis zu 300 MB und 3 bis 30 Sekunden Länge.

contents[].voice_id

string

Kling-Stimmen-ID, wenn type “voice” ist: eine Kling-Preset-Stimme oder eine benutzerdefinierte Stimme. Kling beschränkt benutzerdefinierte Stimmen-IDs auf das Kling-Konto, das sie erstellt hat. Bis zu 3 Stimmen pro Omni-Video-Anfrage. Kling 4.0 Flash (seine /proxy-Routen und die Router-ID kling/kling-4.0-flash) akzeptiert keine voice-Elemente.

options

object

Allgemeine Konfiguration wie Wasserzeichen-Optionen. `options.callback_url` und `options.external_task_id` werden bei Kling 4.0 nicht unterstützt; Comfy Router lehnt eine Anfrage ab, die eines davon innerhalb von `options` setzt. Ein `callback_url` oder `external_task_id` auf oberster Ebene ist nicht Teil dieses Schemas und wird entfernt, bevor die Anfrage Kling erreicht.

options.watermark_info

object

Ob Ergebnisse zusätzlich mit Wasserzeichen generiert werden. Benutzerdefinierte Wasserzeichen werden nicht unterstützt. Ein explizites null wird wie ein fehlender Wert behandelt, ebenso wie die /proxy-Prüfung für Kling 4.0 und Kling selbst.

options.watermark_info.enabled

boolean

true bedeutet, ein Ergebnis mit Wasserzeichen generieren, false bedeutet, keines generieren. Standard: false.

prompt

string

Prompt für Text zu Video. Erforderlich, wenn `contents` fehlt oder leer ist, und wird zusammen mit einem nicht leeren `contents` abgelehnt. Bis zu 26.000 englische Zeichen oder 11.000 nicht-englische Zeichen; comfy-api erzwingt 1 bis 26.000 Zeichen, und Kling selbst lehnt längere nicht-englische Texte ab.

settings

object

erforderlich

Ausgabekonfiguration wie Auflösung, Seitenverhältnis und Dauer.

settings.aspect_ratio

string

Seitenverhältnis (Breite:Höhe) der generierten Frames. Für Text zu Video eines von “21:9”, “16:9”, “9:16”, “1:1”, “4:3” oder “3:4” (Standard “16:9”), für Omni-Video diese oder “adaptive” (Standard “adaptive”). Bild zu Video folgt dem Bild. Ein explizites null wird wie ein fehlender Wert behandelt.Mögliche Werte: `21:9`, `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `adaptive`

settings.duration

integer

Videolänge in Sekunden, 3 bis 20. Erforderlich, es sei denn, `contents` enthält ein “base_video”; in diesem Fall kann eine Bearbeitung sie weglassen, um die Länge des Basisvideos beizubehalten.Bereich: `3` bis `20`

settings.resolution

string

erforderlich

Auflösung des generierten Videos. Kling 4.0 Flash rendert nur “720p”. Erforderlich.Mögliche Werte: `720p`

Generiert aus dem Schema, das der Router unter `GET /v2/models/kling/kling-4.0-flash/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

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

Statusinformationen zur Aufgabe; bei fehlgeschlagener Aufgabe wird der Grund für das Fehlschlagen angezeigt.

data[].outputs

object[]

Generierte Ausgänge für die Aufgabe.

data[].outputs[].duration

string

Dauer des generierten Videos in Sekunden.

data[].outputs[].group_id

string

Gruppierungsmarker, nur bei gruppierten Bildern vorhanden.

data[].outputs[].id

string

Vom System generierte Ausgangs-ID.

data[].outputs[].mp3_duration

string

Dauer des generierten MP3-Audios in Sekunden.

data[].outputs[].mp3_url

string

MP3-URL des generierten Audios (Hotlink-geschützt).

data[].outputs[].name

string

Name des generierten Materials.

data[].outputs[].owned_by

string

Quelle des Materials. „kling“ bezeichnet die offizielle Bibliothek; Zahlen sind Ersteller-IDs.

data[].outputs[].status

string

Status des Materials. Entweder „succeeded“ oder „deleted“.

data[].outputs[].type

string

Inhaltstyp des Ausgangs. Entweder „video“, „image“, „audio“, „voice“ oder „element“.

data[].outputs[].url

string

URL des generierten Ergebnisses (Hotlink-geschützt). Wird nach 30 Tagen gelöscht.

data[].outputs[].watermark_url

string

URL des Ergebnisses mit Wasserzeichen (Hotlink-geschützt).

data[].outputs[].wav_duration

string

Dauer des generierten WAV-Audios in Sekunden.

data[].outputs[].wav_url

string

WAV-URL des generierten Audios (Hotlink-geschützt).

data[].status

string

Aufgabenstatus. Entweder „submitted“, „processing“, „succeeded“ oder „failed“.

data[].update_time

integer

Aktualisierungszeit der Aufgabe. Unix-Zeitstempel in Millisekunden.Format: `int64`

message

string

Fehlermeldung.

request_id

string

Vom System generierte Request-ID.

## Beispiele

### Eingaben
    
    
    {
      "contents": [
        {
          "text": "The fox turns toward the camera.",
          "type": "prompt"
        },
        {
          "type": "first_frame",
          "url": "https://example.com/fox.png"
        }
      ],
      "settings": {
        "duration": 5,
        "resolution": "720p"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/kling/kling-4-0-flash/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/kling/kling-4-0-flash/code)

[Kling 3.0 Turbo](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-3-0-turbo/code)[Kling 4.0](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-4-0/code)
