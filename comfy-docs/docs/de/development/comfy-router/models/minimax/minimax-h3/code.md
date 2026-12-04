---
url: https://docs.comfy.org/de/development/comfy-router/models/minimax/minimax-h3/code/
title: MiniMax H3 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:11.664618+00:00
---

# MiniMax H3 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/minimax/minimax-h3/code/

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



MiniMax

# MiniMax H3 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie minimax/minimax-h3 über Comfy Router auf: Endpoint, Aufbau der Anfrage und MP4 mit nativem Stereo-Audio, das Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für MiniMax H3. MiniMax H3 (Hailuo 03) ist ein omni-modales Videomodell. Es erzeugt das Bild und seine Tonspur in einem einzigen Durchgang, sodass ein fertiger Clip bereits Dialoge, Toneffekte und Musik enthält. **Eingabe:** Text, Bild · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `minimax/minimax-h3` **Endpunkt:** `POST https://api.comfy.org/v2/models/minimax/minimax-h3`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "minimax/minimax-h3",
                {
                    "content": [
                        {
                            "text": "A single red maple leaf resting on a plain white background.",
                            "type": "text",
                        },
                    ],
                    "duration": 5,
                    "ratio": "16:9",
                    "resolution": "768P",
                },
            )
    
        print("video:", result["task"]["content"]["url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    type Result = { task: { content: { url: string } } };
    const result = await comfy.models.run<Result>("minimax/minimax-h3", {
      content: [
        {
          text: "A single red maple leaf resting on a plain white background.",
          type: "text",
        },
      ],
      duration: 5,
      ratio: "16:9",
      resolution: "768P",
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.task.content.url);
    
    
    
    curl https://api.comfy.org/v2/models/minimax/minimax-h3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A single red maple leaf resting on a plain white background.\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"768P\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/minimax/minimax-h3/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "minimax/minimax-h3",
                {
                    "content": [
                        {
                            "text": "A single red maple leaf resting on a plain white background.",
                            "type": "text",
                        },
                    ],
                    "duration": 5,
                    "ratio": "16:9",
                    "resolution": "768P",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("video:", result["task"]["content"]["url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    type Result = { task: { content: { url: string } } };
    const handle = await comfy.models.submit<Result>("minimax/minimax-h3", {
      content: [
        {
          text: "A single red maple leaf resting on a plain white background.",
          type: "text",
        },
      ],
      duration: 5,
      ratio: "16:9",
      resolution: "768P",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Pollen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.task.content.url);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/minimax/minimax-h3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A single red maple leaf resting on a plain white background.\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"768P\"}"
    
    # 2. Pollen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/minimax/minimax-h3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/minimax/minimax-h3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aigc_watermark

boolean

Ob dem Ergebnis ein AIGC-Wasserzeichen hinzugefügt werden soll. Standardwert ist false.

callback_url

string

Optional. URL, die nach der Challenge-Verifizierung Statusänderungen der Aufgabe empfängt.

content

object[]

erforderlich

Inhaltselemente, die die Generierung steuern. Muss genau ein nicht leeres Textelement enthalten; optional können first_frame/last_frame-Bilder oder reference_*-Medien hinzugefügt werden.

content[].audio_url

object

Audioquelle. Erforderlich für audio_url-Elemente.

content[].audio_url.url

string

Eine öffentlich erreichbare URL, eine mm_file://{file_id}-Referenz oder eine Daten-URI.

content[].image_url

object

Bildquelle. Erforderlich für image_url-Elemente.

content[].image_url.url

string

Eine öffentlich erreichbare URL, eine mm_file://{file_id}-Referenz oder eine Daten-URI.

content[].role

string

Rolle eines Medienelements. Optionen: first_frame, last_frame, reference_image, reference_video, reference_audio, base_video. Keyframe-Rollen und reference_*-Rollen schließen sich innerhalb einer Anfrage gegenseitig aus; base_video kennzeichnet das Quellvideo einer Video-Neugenerierungsanfrage.

content[].text

string

Der Prompt-Text. Pro Anfrage ist genau ein nicht leeres Textelement erforderlich.

content[].type

string

erforderlich

Typ des Inhaltselements. Optionen: text, image_url, video_url, audio_url.

content[].video_url

object

Videoquelle. Erforderlich für video_url-Elemente.

content[].video_url.url

string

Eine öffentlich erreichbare URL, eine mm_file://{file_id}-Referenz oder eine Daten-URI.

duration

integer

erforderlich

Videolänge in Sekunden. Comfy Router akzeptiert 4 bis 15 und lehnt alle anderen Werte ab, bevor der Anbieter aufgerufen wird. Die eigene Dokumentation von MiniMax zu diesem Modell nennt 5 bis 15; die ComfyUI MiniMax H3 Nodes bieten 4 bis 15, und eine 4-sekündige Generierung wurde erfolgreich beobachtet, daher wird 4 hier akzeptiert.Bereich: `4` bis `15`

model

string

ID des Modells. Optionen: MiniMax-H3. Aufrufer von Router können dieses Feld weglassen oder null senden; Router fügt das über den Anfragepfad ausgewählte Modell ein, bevor die Anfrage an den Anbieter weitergeleitet wird.

ratio

string

Seitenverhältnis. Optionen: adaptive (Standard), 21:9, 16:9, 4:3, 1:1, 3:4, 9:16. Erforderlich und darf für Text zu Video nicht adaptive sein; wird bei der Generierung aus erstem oder letztem Frame ignoriert (als adaptive behandelt).

resolution

string

erforderlich

Videoauflösung. Optionen: 2K, 768P. Der Wert wird ohne Beachtung der Groß-/Kleinschreibung abgeglichen und vor der Weiterleitung vereinheitlicht, sodass `2k` und `768p` akzeptiert und als `2K` und `768P` gesendet werden.Mögliche Werte: `2K`, `2k`, `768P`, `768p`

seed

integer

Zufälliger Seed in [-1, 2^32 - 1]; weggelassen oder -1 bedeutet zufällig.Format: `int64`

Generiert aus dem Schema, das Router unter `GET /v2/models/minimax/minimax-h3/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

task

object

Eine Video-Generierungsaufgabe von Minimax V2.

task.content

object

Generierte Ausgabe; vorhanden, wenn der Status succeeded ist.

task.content.prompt

string

Der erweiterte Video-Prompt, der von einer erfolgreichen h3_context_ir-Aufgabe erzeugt wurde.

task.content.url

string

Zeitlich begrenzte URL des generierten MP4. Fragen Sie erneut ab, um eine aktualisierte URL zu erhalten.

task.duration

number

Die Dauer des generierten Videos in Sekunden.

task.error

object

Fehlerdetails, wenn der Status failed ist; enthält code und message.

task.id

string

Die Aufgaben-ID.

task.model

string

Das für die Aufgabe verwendete Modell.

task.ratio

string

Das tatsächliche Seitenverhältnis des generierten Videos.

task.resolution

string

Die Auflösung des generierten Videos.

task.status

string

Aufgabenstatus. Optionen: queued, running, succeeded, failed, cancelled, expired.

task.task_type

string

Der Typ der Aufgabe.

task.usage

object

Für die Aufgabe erfasste Nutzung.

task.usage.completion_tokens

integer

task.usage.input_image_count

integer

task.usage.input_seconds

number

task.usage.output_seconds

number

task.usage.prompt_tokens

integer

task.usage.total_seconds

number

task.usage.total_tokens

integer

## Beispiele

### Eingaben
    
    
    {
      "content": [
        {
          "text": "A single red maple leaf resting on a plain white background.",
          "type": "text"
        }
      ],
      "duration": 5,
      "ratio": "16:9",
      "resolution": "768P"
    }
    

### Ausgaben
    
    
    {
      "task": {
        "content": {
          "url": "https://example.invalid/minimax/minimax-h3/generated.mp4"
        },
        "duration": 6,
        "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
        "model": "MiniMax-H3",
        "ratio": "16:9",
        "resolution": "768P",
        "status": "succeeded",
        "usage": {
          "output_seconds": 6,
          "total_seconds": 6
        }
      }
    }
    

**Die MP4-Datei enthält eine generierte Audiospur.** H3 ist omni-modal: Stimme, Soundeffekte und Musik werden gemeinsam mit dem Bild in einem einzigen Forward-Pass synthetisiert, nicht nachträglich darübergelegt, und das Ergebnis ist eine einzelne MP4-Datei mit nativem Stereo-Audio. Nichts im obigen Request-Body schaltet das ab: Die dokumentierten Felder sind der Prompt-Inhalt, `duration`, `ratio`, `resolution`, `seed`, `aigc_watermark` und `callback_url`, und keines davon wählt ein stummes Rendering aus. Eine Pipeline, die ihr eigenes Voiceover über den Clip legen möchte, muss daher die zurückgegebene Tonspur zuerst stummschalten oder entfernen, andernfalls wird über einen Clip gemuxt, der bereits spricht. Der Prompt steuert das Audio: Beschreiben Sie den Dialog, die Soundeffekte und die Musik im selben Prompt-Block wie den Shot. Wie Sie einen solchen aufbauen, erfahren Sie im [MiniMax H3 Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3-prompt-guide); was das Modell in ComfyUI macht, steht in der [MiniMax H3 Übersicht](https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3). Die Video-URL läuft ab. Router hostet die MP4-Datei erneut und liefert eine von Comfy signierte URL, die 12 Stunden lang gültig ist; wenn das erneute Hosten fehlschlägt, wird auf MiniMax’ eigenen kurzlebigeren Link zurückgegriffen. Die Beschreibung von `task.content.url` im obigen Response-Schema weist Sie an, erneut abzufragen, um eine aktualisierte URL zu erhalten: Das ist MiniMax’ eigene Formulierung für ihre API, unverändert übernommen, und Router stellt MiniMax’ Task-Query-Route nicht bereit. Das erneute Lesen der Ergebnis-Route einer Anfrage in der Warteschlange gibt das gespeicherte Ergebnisdokument zurück, solange die Anfrage [24 Stunden nach ihrem Abschluss aufbewahrt wird](https://docs.comfy.org/de/development/comfy-router/queue#idempotenz-und-abrechnung), aber nichts dokumentiert, dass dieses Lesen eine neu signierte URL ausstellt. Laden Sie die MP4 zeitnah herunter, anstatt den Link zu speichern.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/minimax/minimax-h3/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/minimax/minimax-h3/code)

[MiniMax H3 Image](https://docs.comfy.org/de/development/comfy-router/models/minimax/minimax-h3-image/code)[GPT 4.1 Mini](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-4-1-mini/code)
