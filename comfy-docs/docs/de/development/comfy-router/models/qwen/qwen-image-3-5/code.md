---
url: https://docs.comfy.org/de/development/comfy-router/models/qwen/qwen-image-3-5/code/
title: Qwen Image 3.5 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-31T15:08:47.409686+00:00
---

# Qwen Image 3.5 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/qwen/qwen-image-3-5/code/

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



Qwen

# Qwen Image 3.5 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie qwen/qwen-image-3.5 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `qwen/qwen-image-3.5`, bereitgestellt über Comfy Router von Qwen. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `qwen/qwen-image-3.5` **Endpunkt:** `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.5`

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
            "qwen/qwen-image-3.5",
            {
                "input": {
                    "messages": [
                        {
                            "content": [
                                {
                                    "text": "A single red maple leaf on a plain white background.",
                                },
                            ],
                            "role": "user",
                        },
                    ],
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("qwen/qwen-image-3.5", {
      input: {
        messages: [
          {
            content: [
              {
                text: "A single red maple leaf on a plain white background.",
              },
            ],
            role: "user",
          },
        ],
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "qwen/qwen-image-3.5",
                {
                    "input": {
                        "messages": [
                            {
                                "content": [
                                    {
                                        "text": "A single red maple leaf on a plain white background.",
                                    },
                                ],
                                "role": "user",
                            },
                        ],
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
    const handle = await comfy.models.submit("qwen/qwen-image-3.5", {
      input: {
        messages: [
          {
            content: [
              {
                text: "A single red maple leaf on a plain white background.",
              },
            ],
            role: "user",
          },
        ],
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
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

Das Eingabeobjekt, das die Anfragenachricht enthält

input.messages

object[]

erforderlich

Die Nachrichten der Anfrage. Das Array muss genau eine user-Nachricht enthalten. Für die iterative Bearbeitung fügen Sie dieser Nachricht das vorherige Ausgabebild und die neuen Anweisungen hinzu

input.messages[].content

object[]

erforderlich

Der Inhalt der Nachricht. Text zu Bild enthält ein Textobjekt. Bildbearbeitung enthält 1-10 Bildobjekte und ein Textobjekt

input.messages[].content[].image

string

Die URL oder Base64-Daten-URI eines Eingabebildes. Die Reihenfolge der Bilder im Array entspricht der Bildnummer, die im Prompt zu verwenden ist

input.messages[].content[].text

string

Der Prompt, der das zu generierende Bild oder die vorzunehmende Bearbeitung beschreibt

input.messages[].role

string

erforderlich

Die Rolle des Absenders der Nachricht. Muss auf user gesetzt werdenMögliche Werte: `user`

model

string

Die Modell-ID, qwen-image-3.5. Comfy Router befüllt sie aus dem Pfad, sodass ein Router-Aufrufer sie weglässt

parameters

object

Zusätzliche Parameter zur Steuerung der Bilderzeugung

parameters.consistent_edit

boolean

Standard:"false"

Legt fest, ob die iterative Bearbeitung aktiviert werden soll, bei der die Bereiche außerhalb der angeforderten Bearbeitung erhalten bleiben. Benötigt ein Referenzbild und verwendet das erste Bild als Grundlage. Kann nicht mit force_rgba kombiniert werden, wenn die Anfrage ein Eingabebild enthält. Standardwert ist false

parameters.enable_thinking

boolean

Standard:"true"

Legt fest, ob das Denken beim Umschreiben des Prompts aktiviert werden soll. Denken kann die Bildqualität verbessern, verlängert aber die Generierungszeit. Gilt nur, wenn prompt_extend true ist. Standardwert ist true

parameters.force_rgba

boolean

Standard:"false"

Legt fest, ob ein RGBA-Bild mit Alpha-Kanal zurückgegeben werden soll. Kann nicht mit consistent_edit kombiniert werden, wenn die Anfrage ein Eingabebild enthält. Standardwert ist false

parameters.n

integer

Standard:"1"

Die Anzahl der Ausgabebilder. Bereich 1-6, Standardwert ist 1Bereich: `1` bis `6`

parameters.prompt_extend

boolean

Standard:"true"

Legt fest, ob das Umschreiben von Prompts aktiviert werden soll. Standardwert ist true

parameters.prompt_extend_mode

string

Standard:"\"agent\""

Die Methode zur Prompt-Umschreibung, agent (Standard) oder direct. Beide unterstützen Generierung und Bearbeitung. Gilt nur, wenn prompt_extend true istMögliche Werte: `direct`, `agent`

parameters.seed

integer

Seed für Zufallszahlen zur Steuerung der Zufälligkeit. Reichweite [0, 2147483647]Bereich: `0` bis `2147483647`

parameters.size

string

Die Auflösung des Ausgabebilds im Format Breite _Höhe, zum Beispiel 1024_ 1024\. Die Pixelfläche beträgt mindestens 262144 (512 _512). Das Maximum liegt bei 6553600 (2560_ 2560) für Text-zu-Bild und bei 4194304 (2048*2048) für die Bearbeitung. Das Seitenverhältnis reicht von 1:8 bis 8:1. Wenn Sie nichts angeben, wählt das Modell eine Auflösung auf Grundlage des Prompts. Eine Ausgabe mit bis zu 2250000 Pixeln wird zum 1K-Preis abgerechnet, eine größere Ausgabe zum 2K-Preis

parameters.watermark

boolean

Standard:"false"

Legt fest, ob ein sichtbares Wasserzeichen hinzugefügt werden soll. Standardwert ist false

Generiert aus dem Schema, das Router unter `GET /v2/models/qwen/qwen-image-3.5/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

string

Der Fehlercode für die fehlgeschlagene Anfrage (wird nicht zurückgegeben, wenn die Anfrage erfolgreich ist)

message

string

Detaillierte Informationen über die fehlgeschlagene Anfrage (wird nicht zurückgegeben, wenn die Anfrage erfolgreich ist)

output

object

Enthält die Ergebnisse der Modellgenerierung

output.choices

object[]

Die Liste der Ergebnisoptionen

output.choices[].finish_reason

string

Der Grund, warum die Aufgabe gestoppt wurde. Der Wert ist Stopp, wenn die Aufgabe normal abgeschlossen wird

output.choices[].message

object

Die vom Modell zurückgegebene Nachricht

output.choices[].message.content

object[]

Der Inhalt der Nachricht, der die Informationen zum generierten Bild enthält

output.choices[].message.content[].image

string

Die URL des generierten Bildes im PNG-Format. Der Link ist 24 Stunden lang gültig.

output.choices[].message.content[].text

string

Ein Textelement, das anstelle eines Bildes zurückgegeben wird. Ein Element, das nur dieses Feld trägt, hat KEIN Asset erzeugt, daher richtet sich der Aufrufer bei der Fertigstellung nach `image` und nicht nach dem Vorhandensein eines Inhaltselements.

output.choices[].message.role

string

Die Rolle der Nachricht. Festgelegt als assistant

request_id

string

Eindeutige Anfragekennung

usage

object

Die Ressourcennutzung dieses Aufrufs. Wird nur bei Erfolg zurückgegeben.

usage.height

integer

Die Höhe des Ausgabebilds in Pixeln bei Modellen, deren Nutzung sie anstelle von output_height meldet

usage.image_count

integer

Die Anzahl der zurückgegebenen Ausgabebilder bei Modellen, deren Nutzung anstelle von `output_image_count` eine einfache Bildanzahl meldet

usage.input_image_count

integer

Die Anzahl der Eingabebilder in der Anfrage. Gibt für Text zu Bild 0 zurück.

usage.input_image_type

string

Die Abrechnungsstufe des Eingabebildes, qima_input_1k oder qima_input_2k, bestimmt durch die Pixelanzahl der Ausgabeauflösung

usage.output_height

integer

Die Höhe des endgültigen Ausgabebilds in Pixeln

usage.output_image_count

integer

Die tatsächliche Anzahl der zurückgegebenen Ausgabebilder

usage.output_image_type

string

Die Abrechnungsstufe für das Ausgabebild, qima_output_1k oder qima_output_2k, bestimmt durch die Pixelanzahl der Auflösung des Ausgabebilds

usage.output_width

integer

Die Breite des finalen Ausgabebilds in Pixeln

usage.width

integer

Die Breite des Ausgabebildes in Pixeln, bei Modellen, deren Nutzung sie anstelle von output_width angibt

## Beispiele

### Eingaben
    
    
    {
      "input": {
        "messages": [
          {
            "content": [
              {
                "text": "A single red maple leaf on a plain white background."
              }
            ],
            "role": "user"
          }
        ]
      }
    }
    

### Ausgaben
    
    
    {
      "output": {
        "choices": [
          {
            "finish_reason": "stop",
            "message": {
              "content": [
                {
                  "image": "https://example.invalid/qwen/generated.png"
                }
              ],
              "role": "assistant"
            }
          }
        ]
      },
      "request_id": "9f2c1b3a-5d4e-4a67-8b90-1c2d3e4f5a6b",
      "usage": {
        "input_image_count": 0,
        "output_height": 512,
        "output_image_count": 1,
        "output_image_type": "qima_output_1k",
        "output_width": 512
      }
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 30. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/qwen/qwen-image-3-5/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/qwen/qwen-image-3-5/code)

[Qwen Image 3.0](https://docs.comfy.org/de/development/comfy-router/models/qwen/qwen-image-3-0/code)[Images Vectorize](https://docs.comfy.org/de/development/comfy-router/models/recraft/images-vectorize/code)
