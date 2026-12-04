---
url: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-long-image-4-0/code/
title: Kling Long Image 4.0 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:08.469765+00:00
---

# Kling Long Image 4.0 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-long-image-4-0/code/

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

# Kling Long Image 4.0 mit Comfy Router verwenden

Seite kopierenSeite kopieren

kling/kling-long-image-4.0 über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `kling/kling-long-image-4.0`, bereitgestellt von Comfy Router von Kling. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `kling/kling-long-image-4.0` **Endpunkt:** `POST https://api.comfy.org/v2/models/kling/kling-long-image-4.0`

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
            "kling/kling-long-image-4.0",
            {
                "contents": [
                    {
                        "text": "A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.",
                        "type": "prompt",
                    },
                ],
                "settings": {
                    "resolution": "1k",
                    "skill": "webpage",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("kling/kling-long-image-4.0", {
      contents: [
        {
          text: "A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.",
          type: "prompt",
        },
      ],
      settings: {
        resolution: "1k",
        skill: "webpage",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-long-image-4.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.\",\"type\":\"prompt\"}], \"settings\": {\"resolution\":\"1k\",\"skill\":\"webpage\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/kling/kling-long-image-4.0/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgerufen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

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
                "kling/kling-long-image-4.0",
                {
                    "contents": [
                        {
                            "text": "A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.",
                            "type": "prompt",
                        },
                    ],
                    "settings": {
                        "resolution": "1k",
                        "skill": "webpage",
                    },
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die anbietereigene Payload, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("kling/kling-long-image-4.0", {
      contents: [
        {
          text: "A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.",
          type: "prompt",
        },
      ],
      settings: {
        resolution: "1k",
        skill: "webpage",
      },
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-long-image-4.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"text\":\"A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.\",\"type\":\"prompt\"}], \"settings\": {\"resolution\":\"1k\",\"skill\":\"webpage\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-long-image-4.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/kling/kling-long-image-4.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

contents

object[]

erforderlich

Der Prompt und bis zu 3 Referenzbilder.

contents[].id

string

Referenz-ID für diese Eingabe, die im Prompt als @id verwendet wird. Muss innerhalb der Aufgabe eindeutig sein.

contents[].text

string

Text-Prompt, wenn type „prompt“ ist. Bis zu 166.000 englische Zeichen oder 71.000 nicht-englische Zeichen. Referenzbilder als @id.

contents[].type

string

erforderlich

Eingabetyp. Genau ein „prompt“-Element ist erforderlich. Der „webpage“-Skill akzeptiert höchstens ein „style_refer_image“ und höchstens ein „subject_refer_image“. Der „ecommerce“-Skill akzeptiert 1 bis 3 „refer_image“-Elemente (die Produktfotos). Elemente werden nicht unterstützt.Mögliche Werte: `prompt`, `refer_image`, `style_refer_image`, `subject_refer_image`

contents[].url

string

Bild-URL oder Base64-Daten, wenn type ein Referenzbild ist. Bilder sind .jpg, .jpeg oder .png mit bis zu 30 MB, mindestens 300 px pro Seite und einem Seitenverhältnis zwischen 2:5 und 5:2.

options

object

Allgemeine Konfiguration wie Optionen für Wasserzeichen. `options.callback_url` und `options.external_task_id` werden auf Kling 4.0 nicht unterstützt; Comfy Router lehnt eine Anfrage ab, die eines der beiden in `options` setzt. Ein `callback_url` oder `external_task_id` auf oberster Ebene ist nicht Teil dieses Schemas und wird entfernt, bevor die Anfrage Kling erreicht.

options.watermark_info

object

Ob zusätzlich Ergebnisse mit Wasserzeichen generiert werden. Benutzerdefinierte Wasserzeichen werden nicht unterstützt. Ein explizites null wird als nicht vorhanden behandelt, wie es die /proxy-Prüfung für Kling 4.0 und Kling selbst tun.

options.watermark_info.enabled

boolean

true bedeutet, ein Ergebnis mit Wasserzeichen zu generieren, false bedeutet, keines zu generieren. Standard ist false.

settings

object

erforderlich

Ausgabekonfiguration wie Skill, Auflösung und Seitenlänge.

settings.length

string

Seitenlänge für den „ecommerce“-Skill, eine von „short“, „medium“ oder „long“. Standard ist „medium“. Wird für „webpage“ ignoriert.Mögliche Werte: `short`, `medium`, `long`

settings.resolution

string

Ausgabeauflösung. Eine von „1k“ oder „2k“. Standard ist „1k“.Mögliche Werte: `1k`, `2k`

settings.skill

string

erforderlich

Eines von „webpage“ (ein Webseiten-Design) oder „ecommerce“ (eine E-Commerce-Produktdetailseite). Erforderlich.Mögliche Werte: `webpage`, `ecommerce`

Generiert aus dem Schema, das Router unter `GET /v2/models/kling/kling-long-image-4.0/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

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

Statusinformationen zur Aufgabe; bei fehlgeschlagenen Aufgaben wird der Fehlergrund angezeigt.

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

Status des Materials. Einer von „succeeded“ oder „deleted“.

data[].outputs[].type

string

Inhaltstyp des Ausgangs. Einer von „video“, „image“, „audio“, „voice“ oder „element“.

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

Status der Aufgabe. Einer von „submitted“, „processing“, „succeeded“ oder „failed“.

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
      "contents": [
        {
          "text": "A landing page for a specialty coffee roaster: hero, product showcase, roasting story and footer.",
          "type": "prompt"
        }
      ],
      "settings": {
        "resolution": "1k",
        "skill": "webpage"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/kling/kling-long-image-4-0/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/kling/kling-long-image-4-0/code)

[Kling Image O1](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-image-o1/code)[Kling V2.5 Turbo](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-v2-5-turbo/code)
