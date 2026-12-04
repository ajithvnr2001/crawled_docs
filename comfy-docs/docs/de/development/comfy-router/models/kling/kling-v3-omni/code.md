---
url: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-v3-omni/code/
title: Kling V3 Omni mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:08.981865+00:00
---

# Kling V3 Omni mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-v3-omni/code/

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

# Kling V3 Omni mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie kling/kling-v3-omni über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `kling/kling-v3-omni`, bereitgestellt von Comfy Router von Kling. **Eingabe:** Text, Bild, Video · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`). Das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `kling/kling-v3-omni` **Endpunkt:** `POST https://api.comfy.org/v2/models/kling/kling-v3-omni`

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
            "kling/kling-v3-omni",
            {
                "aspect_ratio": "16:9",
                "duration": "5",
                "mode": "pro",
                "prompt": "A paper boat drifting down a rain-soaked street at dusk.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("kling/kling-v3-omni", {
      aspect_ratio: "16:9",
      duration: "5",
      mode: "pro",
      prompt: "A paper boat drifting down a rain-soaked street at dusk.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-v3-omni \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"pro\", \"prompt\": \"A paper boat drifting down a rain-soaked street at dusk.\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/kling/kling-v3-omni/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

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
                "kling/kling-v3-omni",
                {
                    "aspect_ratio": "16:9",
                    "duration": "5",
                    "mode": "pro",
                    "prompt": "A paper boat drifting down a rain-soaked street at dusk.",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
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
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("kling/kling-v3-omni", {
      aspect_ratio: "16:9",
      duration: "5",
      mode: "pro",
      prompt: "A paper boat drifting down a rain-soaked street at dusk.",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-v3-omni/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": \"5\", \"mode\": \"pro\", \"prompt\": \"A paper boat drifting down a rain-soaked street at dusk.\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-v3-omni/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/kling/kling-v3-omni/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Das Seitenverhältnis des generierten Videobildes (Breite:Höhe). Erforderlich, wenn keine First-Frame-Referenz- oder Videobearbeitungsfunktionen verwendet werden.Mögliche Werte: `16:9`, `9:16`, `1:1`

callback_url

string (uri)

Die Callback-Benachrichtigungsadresse für das Ergebnis dieser Aufgabe. Wenn konfiguriert, benachrichtigt der Server aktiv, sobald sich der Aufgabenstatus ändert. Wird ignoriert: comfy-api verwirft dieses Feld vor der Weiterleitung; Comfy Router fragt stellvertretend für Sie ab.Format: `uri`

duration

string

Standard:"\"5\""

Videolänge in Sekunden. Bei Verwendung der Videobearbeitungsfunktion (refer_type: base) entspricht die Ausgabedauer der des Eingabevideos und dieser Parameter ist ungültig.Mögliche Werte: `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`

element_list

object[]

Referenzelementliste, die anhand der Element-ID konfiguriert wird.

element_list[].element_id

integer

erforderlich

Element-IDFormat: `int64`

external_task_id

string

Benutzerdefinierte Aufgaben-ID. Muss innerhalb eines einzelnen Benutzerkontos eindeutig sein. Wird ignoriert: comfy-api verwirft dieses Feld vor der Weiterleitung; Comfy Router fragt stellvertretend für Sie ab.

image_list

object[]

Referenzbildliste. Kann Referenzbilder des Elements, der Szene, des Stils usw. enthalten oder als erstes bzw. letztes Frame zur Videogenerierung dienen.

image_list[].image_url

string

Base64-Kodierung des Bildes oder Bild-URL (Erreichbarkeit sicherstellen). Unterstützte Formate sind .jpg/.jpeg/.png. Die Dateigröße darf 10 MB nicht überschreiten. Breite und Höhe dürfen nicht unter 300 px liegen, das Seitenverhältnis muss zwischen 1:2.5 ~ 2.5:1 liegen.

image_list[].type

string

Ob das Bild das erste oder das letzte Frame ist. first_frame ist das erste Frame, end_frame das letzte Frame. Derzeit wird die Angabe nur des End-Frames nicht unterstützt.Mögliche Werte: `first_frame`, `end_frame`

model_name

string

Modellname. Lassen Sie ihn weg oder senden Sie null, wenn Sie Comfy Router verwenden; das Modell wird über den Anfragepfad ausgewählt. Ein angegebener Name muss zu diesem Pfad passen.

multi_prompt

object[]

Informationen zu jedem Storyboard, etwa Prompts und Dauer. Unterstützt bis zu 6 Storyboards, mindestens 1. Erforderlich, wenn multi_shot true ist und shot_type customize ist.

multi_prompt[].duration

string

Dauer dieses Storyboards in Sekunden. Darf die Gesamtdauer der Aufgabe nicht überschreiten und nicht weniger als 1 betragen. Die Summe aller Storyboard-Dauern entspricht der Gesamtdauer der Aufgabe.

multi_prompt[].index

integer

Sequenznummer des Shots

multi_prompt[].prompt

string

Prompt-Text für dieses Storyboard. Maximale Länge 512 Zeichen.

multi_shot

boolean

Standard:"false"

Ob ein Multi-Shot-Video generiert wird. Bei true ist der Parameter prompt ungültig. Bei false sind die Parameter shot_type und multi_prompt ungültig.

prompt

string

Text-Prompt, der positive und negative Beschreibungen enthalten kann. Darf 2.500 Zeichen nicht überschreiten. Kann Elemente, Bilder oder Videos im Format <<<>>> angeben, etwa <<element_1>>, <<<image_1>>>, <<<video_1>>>.

shot_type

string

Storyboard-Methode. Erforderlich, wenn der Parameter multi_shot auf true gesetzt ist.Mögliche Werte: `customize`, `intelligence`

sound

string

Standard:"\"off\""

Ob beim Generieren von Videos gleichzeitig Ton erzeugt wird.Mögliche Werte: `on`, `off`

video_list

object[]

Referenzvideoliste. Kann als Referenzvideo für ein Feature oder als zu bearbeitendes Video verwendet werden, wobei standardmäßig das zu bearbeitende Video gemeint ist.

video_list[].keep_original_sound

string

Ob der Originalton des Videos behalten wird. yes bedeutet beibehalten, no bedeutet nicht beibehalten.Mögliche Werte: `yes`, `no`

video_list[].refer_type

string

Typ des Referenzvideos. feature ist das Feature-Referenzvideo, base ist das zu bearbeitende Video.Mögliche Werte: `feature`, `base`

video_list[].video_url

string

erforderlich

URL des hochgeladenen Videos. Nur die Formate .mp4/.mov werden unterstützt. Dauer zwischen 3 und 10 Sekunden. Die Auflösung muss zwischen 720 px und 2160 px liegen. Bildraten von 24 bis 60 fps werden unterstützt. Es kann nur 1 Video hochgeladen werden, dessen Größe 200 MB nicht überschreiten darf.

watermark_info

object

Ob gleichzeitig Ergebnisse mit Wasserzeichen generiert werden. Ein benutzerdefiniertes Wasserzeichen wird derzeit nicht unterstützt.

watermark_info.enabled

boolean

true bedeutet, ein Wasserzeichen wird generiert, false bedeutet, es wird keines generiert.

mode

string

Standard:"\"pro\""

Modus der Videogenerierung. std: Standardmodus, generiert 720P-Videos, kosteneffizient. pro: Professional-Modus, generiert 1080P-Videos, höhere Videoqualität. 4k: Ultra-HD-Modus, generiert ein Video in 4K-Auflösung. Nur kling-v3-omni unterstützt 4k; kling-video-o1 unterstützt nur pro/std.Mögliche Werte: `pro`, `std`, `4k`

Generiert aus dem Schema, das der Router unter `GET /v2/models/kling/kling-v3-omni/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

integer

Fehlercode

data

object

data.created_at

integer

Zeitpunkt der Task-Erstellung, Unix-Zeitstempel in Millisekunden

data.task_id

string

Task-ID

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

URL zum generierten VideoFormat: `uri`

data.task_result.videos[].watermark_url

string (uri)

URL zum generierten Video mit Wasserzeichen im Hotlink-Schutz-FormatFormat: `uri`

data.task_status

string

Task-StatusMögliche Werte: `submitted`, `processing`, `succeed`, `failed`

data.task_status_msg

string

Informationen zum Task-Status; bei einem fehlgeschlagenen Task wird der Grund für das Fehlschlagen angezeigt

data.updated_at

integer

Zeitpunkt der Task-Aktualisierung, Unix-Zeitstempel in Millisekunden

data.watermark_info

object

data.watermark_info.enabled

boolean

message

string

Fehlermeldung

request_id

string

Request-ID

## Beispiele

### Eingaben
    
    
    {
      "aspect_ratio": "16:9",
      "duration": "5",
      "mode": "pro",
      "prompt": "A paper boat drifting down a rain-soaked street at dusk."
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/kling/kling-v3-omni/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/kling/kling-v3-omni/code)

[Kling V2.6](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-v2-6/code)[Kling V3](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-v3/code)
