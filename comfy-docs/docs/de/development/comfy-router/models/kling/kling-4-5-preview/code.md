---
url: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-4-5-preview/code/
title: Kling 4.5 Preview mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-26T14:00:35.389655+00:00
---

# Kling 4.5 Preview mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/kling/kling-4-5-preview/code/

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

# Kling 4.5 Preview mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie kling/kling-4.5-preview über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `kling/kling-4.5-preview`, bereitgestellt über Comfy Router von Kling. **Eingabe:** Text, Bild · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `kling/kling-4.5-preview` **Endpunkt:** `POST https://api.comfy.org/v2/models/kling/kling-4.5-preview`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "kling/kling-4.5-preview",
            {
                "prompt": "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
                "settings": {
                    "duration": 5,
                    "resolution": "480p",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("kling/kling-4.5-preview", {
      prompt: "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
      settings: {
        duration: 5,
        resolution: "480p",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/kling/kling-4.5-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A lighthouse keeper climbs the stairs at dusk and lights the lamp.\", \"settings\": {\"duration\":5,\"resolution\":\"480p\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "kling/kling-4.5-preview",
                {
                    "prompt": "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
                    "settings": {
                        "duration": 5,
                        "resolution": "480p",
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("kling/kling-4.5-preview", {
      prompt: "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
      settings: {
        duration: 5,
        resolution: "480p",
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Der Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A lighthouse keeper climbs the stairs at dusk and lights the lamp.\", \"settings\": {\"duration\":5,\"resolution\":\"480p\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/kling/kling-4.5-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

contents

object[]

Der Prompt und die Bilder für Bild zu Video. Der type jedes Elements ist “prompt”, “first_frame”, “last_frame” oder “refer_image”. Ein nicht leeres `contents` wählt Bild zu Video aus.

contents[].id

string

Vom Aufrufer gewählte Referenz-ID für dieses Bild, die der Prompt als @id verwendet. Muss innerhalb der Aufgabe eindeutig sein. Erforderlich für “refer_image”.

contents[].text

string

Text-Prompt, wenn type “prompt” ist. Bis zu 52.000 englische Zeichen oder 22.000 nicht-englische Zeichen. Bei Referenzbildern erforderlich. Verweisen Sie auf ein Referenzbild, indem Sie @ gefolgt von dessen `id` schreiben.

contents[].type

string

erforderlich

Eingabetyp. Einer von “prompt”, “first_frame”, “last_frame” oder “refer_image”. Senden Sie ein erstes Bild, ein erstes und ein letztes Bild oder 1 bis 9 Referenzbilder. Kling lehnt ein letztes Bild ohne erstes Bild ab und lehnt Referenzbilder zusammen mit einem ersten oder letzten Bild ab.Mögliche Werte: `prompt`, `first_frame`, `last_frame`, `refer_image`

contents[].url

string

Bild-URL oder Base64-Daten, wenn type “first_frame”, “last_frame” oder “refer_image” ist.

draft_id

string

Die Video-ID eines abgeschlossenen 480p-Entwurfs, `data[].outputs[].id` seines Tasks. Wählt die Umwandlung von Entwurf zu Video aus. Nur ein Entwurf, den dieses Konto in den letzten 14 Tagen generiert hat, wird akzeptiert.

options

object

Allgemeine Konfiguration wie Wasserzeichenoptionen. `callback_url` und `external_task_id` werden nicht unterstützt. `/v2/models` lehnt eine Anfrage ab, die eines der beiden in `options` setzt; `/v2/native` und `/proxy` entfernen beide, bevor die Anfrage Kling erreicht.

options.watermark_info

object

Ob gleichzeitig Ergebnisse mit Wasserzeichen generiert werden sollen. Benutzerdefinierte Wasserzeichen werden nicht unterstützt. Ein explizites null wird als nicht vorhanden behandelt, wie bei der /proxy Kling 4.0-Prüfung und bei Kling.

options.watermark_info.enabled

boolean

wahr bedeutet, ein Ergebnis mit Wasserzeichen zu generieren, falsch bedeutet, nicht zu generieren. Standard: falsch.

prompt

string

Prompt für Text zu Video. Bis zu 52,000 englische Zeichen oder 22,000 Zeichen in anderen Sprachen.

settings

object

Ausgabekonfiguration wie Auflösung, Seitenverhältnis und Dauer. Wird nicht mit `draft_id` verwendet.

settings.aspect_ratio

string

Seitenverhältnis (Breite:Höhe) eines Videos, das aus einem Prompt oder aus Referenzbildern erstellt wird. Standardwert ist “adaptive”: Dabei wird das im Prompt angegebene Seitenverhältnis verwendet oder 16:9, wenn keines angegeben ist. Bei einem ersten Bild ignoriert Kling dieses Feld, weil das Video diesem Bild folgt. Ein explizites null wird als nicht vorhanden behandelt.Mögliche Werte: `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `adaptive`

settings.duration

integer

Videolänge in Sekunden, 3 bis 45.Bereich: `3` bis `45`

settings.prompt_mode

string

Prompt-Modus. `director` (Standard) erweitert den Prompt zu Shots; `precision` folgt dem Prompt exakt und ist nur für Konten verfügbar, die Kling freigibt.Mögliche Werte: `director`, `precision`

settings.resolution

string

Auflösung des generierten Videos. Einer von “480p” (ein Entwurf) oder “1080p”.Mögliche Werte: `480p`, `1080p`

Generiert aus dem Schema, das Router unter `GET /v2/models/kling/kling-4.5-preview/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

integer

Fehlercode. 0 bedeutet Erfolg.

data

object[]

Aufgaben, die der Suchanfrage entsprechen.

data[].create_time

integer

Erstellungszeit der Aufgabe. Unix-Zeitstempel in Millisekunden.Format: `int64`

data[].external_id

string

Die benutzerdefinierte Task-ID für diese Aufgabe, sofern eine vorhanden ist.

data[].id

string

Die Task-ID.

data[].message

string

Statusinformationen zur Aufgabe, die bei einem Fehlschlag der Aufgabe den Grund dafür anzeigen.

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

Quelle des Materials. „kling“ bezeichnet die offizielle Bibliothek; Zahlen sind Creator-IDs.

data[].outputs[].status

string

Status des Materials. Einer von „succeeded“ oder „deleted“.

data[].outputs[].type

string

Ausgabetyp des Inhalts. Einer der Werte „video“, „image“, „audio“, „voice“ oder „element“.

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

Aufgabenstatus. Einer von “submitted”, “processing”, “succeeded” oder “failed”.

data[].update_time

integer

Zeit der Aufgabenaktualisierung. Unix-Zeitstempel in Millisekunden.Format: `int64`

message

string

Fehlermeldung.

request_id

string

Vom System generierte Anfrage-ID.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "A lighthouse keeper climbs the stairs at dusk and lights the lamp.",
      "settings": {
        "duration": 5,
        "resolution": "480p"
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

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 25. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/kling/kling-4-5-preview/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/kling/kling-4-5-preview/code)

[Kling 4.0](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-4-0/code)[Kling Image 4.0](https://docs.comfy.org/de/development/comfy-router/models/kling/kling-image-4-0/code)
