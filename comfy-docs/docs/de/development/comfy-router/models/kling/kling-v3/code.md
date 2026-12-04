---
url: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-v3/code/
title: Kling V3 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:08.894376+00:00
---

# Kling V3 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-v3/code/

## Auf dieser Seite

Nach oben

  * Schnellstart
  * Anbieter, die das Modell bereitstellen
  * Schema
    * Eingaben
    * Ausgaben
  * Beispiele
    * Eingaben
    * Ausgaben
  * Bevor Sie live gehen



Kling

# Kling V3 mit Comfy Router verwenden

Seite kopierenSeite kopieren

kling/kling-v3 über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `kling/kling-v3`, bereitgestellt durch Comfy Router von Kling. **Eingabe:** Bild, Text · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `kling/kling-v3` **Endpunkt:** `POST https://api.comfy.org/v2/models/kling/kling-v3`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "kling/kling-v3",
            {
                "aspect_ratio": "16:9",
                "duration": "5",
                "mode": "std",
                "prompt": "A red fox trotting through falling snow, cinematic lighting.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("kling/kling-v3", {
      aspect_ratio: "16:9",
      duration: "5",
      mode: "std",
      prompt: "A red fox trotting through falling snow, cinematic lighting.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-v3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"std\", \"prompt\": \"A red fox trotting through falling snow, cinematic lighting.\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/kling/kling-v3/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "kling/kling-v3",
                {
                    "aspect_ratio": "16:9",
                    "duration": "5",
                    "mode": "std",
                    "prompt": "A red fox trotting through falling snow, cinematic lighting.",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
            # Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("kling/kling-v3", {
      aspect_ratio: "16:9",
      duration: "5",
      mode: "std",
      prompt: "A red fox trotting through falling snow, cinematic lighting.",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess braucht
    
    // Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-v3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"std\", \"prompt\": \"A red fox trotting through falling snow, cinematic lighting.\"}"
    
    # 2. Pollen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-v3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/kling/kling-v3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Anbieter, die das Modell bereitstellen

Dieses Modell wird direkt von Comfy Router bereitgestellt, sofern die Anfrage keinen anderen Anbieter nennt. Die folgenden Anbieter stellen es ebenfalls bereit, über denselben Endpoint und mit derselben Modell-ID, ausgewählt über den Query-Parameter `model_provider`.

  * **Comfy** (Standard): `POST https://api.comfy.org/v2/models/kling/kling-v3`
  * **Higgsfield** , als `higgsfield/higgsfield-kling-3-std`: `POST https://api.comfy.org/v2/models/kling/kling-v3?model_provider=higgsfield`
    * Abgelehnt mit `invalid_input`: `image`, `image_tail`, `mode` anders als `std` (z. B. `"pro"`)
    * Fallback: Wenn Higgsfield fehlschlägt, wird die Anfrage einmal auf Kling (dem Standardanbieter) wiederholt. Senden Sie `fallback_provider=false`, um dies zu deaktivieren. Bei abgelehnten Eingaben und BYOK-Anfragen greift kein Fallback.
  * **Tencent** : `POST https://api.comfy.org/v2/models/kling/kling-v3?model_provider=tencent`
    * Limits: 720P, ohne Ton; 3–15 Sekunden (Standard 5); Seitenverhältnis 16:9, 9:16 oder 1:1
    * Abgelehnt mit `invalid_input`: `image`, `image_tail`, `sound: "on"`, `mode` anders als `std` (z. B. `"pro"`), `multi_shot`, `multi_prompt`, `shot_type`
    * Fallback: Wenn Tencent fehlschlägt, wird die Anfrage einmal auf Kling (dem Standardanbieter) wiederholt. Senden Sie `fallback_provider=false`, um dies zu deaktivieren. Bei abgelehnten Eingaben und BYOK-Anfragen greift kein Fallback.

`strict_mode` ist standardmäßig falsch, daher übersetzt Router den nativen Request-Body, der auf dieser Seite dokumentiert ist, in das eigene Schema des Anbieters und übersetzt die Antwort wieder zurück. Siehe [`model_provider`, `strict_mode` und `fallback_provider`](https://docs.comfy.org/de/development/comfy-router/reference#post-v2modelsprovidermodel) in der API-Referenz und [Anbieter, die das Modell bereitstellen](https://docs.comfy.org/de/development/comfy-router/providers) für jedes Modell, das auf diese Weise geroutet wird.

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"16:9\""

Seitenverhältnis des VideosMögliche Werte: `16:9`, `9:16`, `1:1`

callback_url

string (uri)

Die Benachrichtigungsadresse für den Callback. Ignoriert: comfy-api verwirft dieses Feld vor der Weiterleitung; Comfy Router übernimmt die Abfrage für Sie.Format: `uri`

camera_control

object

camera_control.config

object

camera_control.config.horizontal

number

Steuert die Bewegung der Kamera entlang der horizontalen Achse (x-Achse). Negativ bedeutet links, positiv bedeutet rechts.Bereich: `-10` bis `10`

camera_control.config.pan

number

Steuert die Drehung der Kamera in der vertikalen Ebene (x-Achse). Negativ bedeutet Drehung nach unten, positiv bedeutet Drehung nach oben.Bereich: `-10` bis `10`

camera_control.config.roll

number

Steuert den Rollwinkel der Kamera (z-Achse). Negativ bedeutet gegen den Uhrzeigersinn, positiv bedeutet im Uhrzeigersinn.Bereich: `-10` bis `10`

camera_control.config.tilt

number

Steuert die Drehung der Kamera in der horizontalen Ebene (y-Achse). Negativ bedeutet Drehung nach links, positiv bedeutet Drehung nach rechts.Bereich: `-10` bis `10`

camera_control.config.vertical

number

Steuert die Bewegung der Kamera entlang der vertikalen Achse (y-Achse). Negativ bedeutet nach unten, positiv bedeutet nach oben.Bereich: `-10` bis `10`

camera_control.config.zoom

number

Steuert die Änderung der Brennweite der Kamera. Negativ bedeutet ein engeres Sichtfeld, positiv bedeutet ein weiteres Sichtfeld.Bereich: `-10` bis `10`

camera_control.type

string

Vordefinierter Typ der Kamerabewegung. simple: Anpassbare Kamerabewegung. down_back: Die Kamera fährt nach unten und bewegt sich rückwärts. forward_up: Die Kamera bewegt sich vorwärts und neigt sich nach oben. right_turn_forward: Nach rechts drehen und vorwärts bewegen. left_turn_forward: Nach links drehen und vorwärts bewegen.Mögliche Werte: `simple`, `down_back`, `forward_up`, `right_turn_forward`, `left_turn_forward`

cfg_scale

number

Standard:"0.5"

Flexibilität bei der Videogenerierung. Je höher der Wert, desto geringer die Flexibilität des Modells und desto stärker die Relevanz für den Prompt des Benutzers.Bereich: `0` bis `1`Format: `float`

duration

string

Standard:"\"5\""

Videolänge in SekundenMögliche Werte: `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`

external_task_id

string

Benutzerdefinierte Task-ID. Ignoriert: comfy-api verwirft dieses Feld vor der Weiterleitung; Comfy Router übernimmt die Abfrage für Sie.

model_name

string

Modellname. Lassen Sie ihn weg oder senden Sie null, wenn Sie Comfy Router verwenden; das Modell wird durch den Anfragepfad ausgewählt. Ein angegebener Name muss mit diesem Pfad übereinstimmen.

multi_prompt

object[]

Informationen zu jedem Storyboard, etwa Prompts und Dauer. Unterstützt bis zu 6 Storyboards, mindestens 1. Erforderlich, wenn multi_shot true ist und shot_type customize ist.

multi_prompt[].duration

string

Dauer dieses Storyboards in Sekunden. Darf die Gesamtdauer der Aufgabe nicht überschreiten und nicht weniger als 1 betragen. Die Summe aller Storyboard-Dauern entspricht der Gesamtdauer der Aufgabe.

multi_prompt[].index

integer

Sequenznummer der Aufnahme

multi_prompt[].prompt

string

Prompt für dieses Storyboard. Maximale Länge: 512 Zeichen.

multi_shot

boolean

Standard:"false"

Ob ein Multi-Shot-Video generiert werden soll. Bei true ist der Parameter prompt ungültig. Bei false sind die Parameter shot_type und multi_prompt ungültig.

negative_prompt

string

Negativer Text-Prompt. Es wird empfohlen, negative Prompt-Informationen direkt durch negative Sätze innerhalb positiver Prompts zu ergänzen.

prompt

string

Positiver Text-Prompt. Verwenden Sie <<<voice_1>>>, um eine Stimme anzugeben, die der Reihenfolge des Parameters voice_list entspricht. Eine Aufgabe kann bis zu 2 Stimmen referenzieren. Wenn Sie eine Stimme angeben, muss der Wert des Parameters sound on sein.

shot_type

string

Storyboard-Methode. Erforderlich, wenn der Parameter multi_shot auf true gesetzt ist.Mögliche Werte: `customize`, `intelligence`

sound

string

Standard:"\"off\""

Ob beim Generieren von Videos gleichzeitig Ton generiert werden soll. Nur V2.6 und nachfolgende Versionen des Modells unterstützen diesen Parameter.Mögliche Werte: `on`, `off`

voice_list

object[]

Liste der Stimmen, die beim Generieren von Videos referenziert werden. Unterstützt bis zu 2 Stimmen; referenzieren Sie sie in `prompt` als <<<voice_1>>> und <<<voice_2>>> in der Reihenfolge der Liste. Erfordert, dass `sound` auf „on“ gesetzt ist, was nur V2.6 und nachfolgende Versionen des Modells unterstützen; bei einem früheren Modell oder wenn `sound` auf seinem Standardwert „off“ belassen wird, werden Stimmen nicht angewendet.

voice_list[].voice_id

string

erforderlich

Stimm-ID, die über die API zur Stimmanpassung zurückgegeben wird, oder eine vordefinierte System-Stimm-ID.

watermark_info

object

Ob gleichzeitig Ergebnisse mit Wasserzeichen generiert werden sollen. Benutzerdefinierte Wasserzeichen werden derzeit nicht unterstützt.

watermark_info.enabled

boolean

true bedeutet Wasserzeichen generieren, false bedeutet nicht generieren.

image

string

Referenzbild: URL oder Base64-kodierte Zeichenfolge, darf 10 MB nicht überschreiten, Auflösung nicht kleiner als 300*300px, Seitenverhältnis zwischen 1:2.5 und 2.5:1. Base64 darf das Präfix data:image nicht enthalten.

image_tail

string

Referenzbild: End-Frame-Steuerung. URL oder Base64-kodierte Zeichenfolge, darf 10 MB nicht überschreiten, Auflösung nicht kleiner als 300*300px. Base64 darf das Präfix data:image nicht enthalten. Kann nicht gleichzeitig mit dynamic_masks/static_mask oder camera_control verwendet werden.

mode

string

Standard:"\"std\""

Modus der Videogenerierung. std: Standardmodus, kosteneffizient. pro: Professional-Modus, erzeugt Videos mit längerer Dauer, aber höherer Ausgabequalität. 4k: Ultra-HD-Modus, erzeugt ein Video mit 4K-Auflösung. Nur kling-v3 unterstützt in dieser Familie 4k; alle anderen Kling-Text-zu-Video-Modelle akzeptieren nur pro/std.Mögliche Werte: `std`, `pro`, `4k`

Generiert aus dem Schema, das der Router unter `GET /v2/models/kling/kling-v3/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

integer

Fehlercode

data

object

data.created_at

integer

Erstellungszeit der Aufgabe, Unix-Zeitstempel in Millisekunden

data.task_id

string

Aufgaben-ID

data.task_info

object

data.task_info.external_task_id

string

data.task_result

object

data.task_result.videos

object[]

data.task_result.videos[].duration

string

Gesamtdauer des Videos in Sekunden

data.task_result.videos[].id

string

ID des generierten Videos

data.task_result.videos[].url

string (uri)

URL des generierten VideosFormat: `uri`

data.task_result.videos[].watermark_url

string (uri)

URL des generierten Videos mit Wasserzeichen, Format für Hotlink-SchutzFormat: `uri`

data.task_status

string

AufgabenstatusMögliche Werte: `submitted`, `processing`, `succeed`, `failed`

data.task_status_msg

string

Statusinformation der Aufgabe, die bei einem Fehlschlag der Aufgabe den Grund angibt

data.updated_at

integer

Aktualisierungszeit der Aufgabe, Unix-Zeitstempel in Millisekunden

data.watermark_info

object

data.watermark_info.enabled

boolean

message

string

Fehlermeldung

request_id

string

Anfrage-ID

## Beispiele

### Eingaben
    
    
    {
      "aspect_ratio": "16:9",
      "duration": "5",
      "mode": "std",
      "prompt": "A red fox trotting through falling snow, cinematic lighting."
    }
    

### Ausgaben
    
    
    {
      "code": 0,
      "data": {
        "created_at": 1798761600000,
        "task_id": "kling-task-1a2b3c4d5e6f",
        "task_result": {
          "videos": [
            {
              "duration": "5",
              "id": "kling-video-6f5e4d3c2b1a",
              "url": "https://example.invalid/kling/kling-v2-5-turbo/generated.mp4"
            }
          ]
        },
        "task_status": "succeed",
        "task_status_msg": "",
        "updated_at": 1798761840000
      },
      "message": "SUCCEED",
      "request_id": "9f2c1a04-7b6e-4d38-8a51-3c0e7d9b2f46"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/kling/kling-v3/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/kling/kling-v3/code)

[Kling V3 Omni](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-v3-omni/code)[Kling Video O1](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-video-o1/code)
