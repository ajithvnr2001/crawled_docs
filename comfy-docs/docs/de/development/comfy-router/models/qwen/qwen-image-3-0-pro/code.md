---
url: https://docs.comfy.org/de/development/comfy-router/models/qwen/qwen-image-3-0-pro/code/
title: Qwen Image 3.0 Pro mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:16.324549+00:00
---

# Qwen Image 3.0 Pro mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/qwen/qwen-image-3-0-pro/code/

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

# Qwen Image 3.0 Pro mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie qwen/qwen-image-3.0-pro über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `qwen/qwen-image-3.0-pro`, bereitgestellt von Comfy Router von Qwen. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `qwen/qwen-image-3.0-pro` **Endpunkt:** `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.0-pro`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "qwen/qwen-image-3.0-pro",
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
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("qwen/qwen-image-3.0-pro", {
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
    
    
    
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.0-pro \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/qwen/qwen-image-3.0-pro/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde. Das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgerufen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abruf.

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
                "qwen/qwen-image-3.0-pro",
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
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Nutzlast des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("qwen/qwen-image-3.0-pro", {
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
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.0-pro/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"messages\":[{\"content\":[{\"text\":\"A single red maple leaf on a plain white background.\"}],\"role\":\"user\"}]}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet, und dabei die in jeder Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/qwen/qwen-image-3.0-pro/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/qwen/qwen-image-3.0-pro/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

Das Parameterobjekt `input` mit den Anfrage-Nachrichten

input.messages

object[]

erforderlich

Das Array mit dem Inhalt der Anfrage. Es werden nur einrundige Unterhaltungen unterstützt, daher muss das Array genau ein Objekt enthalten

input.messages[].content

object[]

erforderlich

Das Array mit dem Inhalt der Nachricht. Text zu Bild enthält ein Textobjekt; die Bildbearbeitung enthält 1-3 Bildobjekte und ein Textobjekt

input.messages[].content[].image

string

Die URL oder die Base64-kodierten Daten eines Eingabebildes. Für die Bildbearbeitung werden 1-3 Bilder unterstützt

input.messages[].content[].text

string

Der Positiv-Prompt, der Bildinhalt, Stil und Komposition beschreibt, die generiert oder bearbeitet werden sollen

input.messages[].role

string

erforderlich

Die Rolle des Absenders der Nachricht. Muss auf user gesetzt werdenMögliche Werte: `user`

model

string

Die ID des Modells, das für multimodale Bildgenerierung und -bearbeitung aufgerufen wird. Verfügbare Werte sind qwen-image-3.0-pro und qwen-image-3.0. Sie steht NICHT in der Liste `required` dieses Schemas, weil Comfy Router sie aus dem Pfadsegment `{model}` von /v2/models/qwen/{model} füllt. Ein Aufrufer über den Router lässt sie daher weg; ein direkter v1-Aufruf der Route /proxy/ muss sie angeben.

parameters

object

Zusätzliche Parameter zur Steuerung der Bildgenerierung

parameters.n

integer

Standard:"1"

Die Anzahl der Ausgabebilder. Bereich 1-6, Standard ist 1Bereich: `1` bis `6`

parameters.negative_prompt

string

Der Negativ-Prompt, der Inhalte beschreibt, die nicht im Bild erscheinen sollen

parameters.prompt_extend

boolean

Standard:"true"

Ob die intelligente Prompt-Umschreibung aktiviert wird. Standard ist true

parameters.prompt_extend_mode

string

Standard:"\"direct\""

Die Methode der Prompt-Umschreibung, direct (Standard, unterstützt für T2I und I2I) oder agent (nur T2I)Mögliche Werte: `direct`, `agent`

parameters.seed

integer

Der Zufallszahlen-Seed zur Steuerung der Zufälligkeit. Bereich [0, 2147483647]Bereich: `0` bis `2147483647`

parameters.size

string

Die Auflösung des Ausgabebildes im Format Breite _Höhe, zum Beispiel 1024_ 1024\. Die API akzeptiert eine Pixelfläche zwischen 262144 (512 _512) und 6553600 (2560_ 2560) mit einem Seitenverhältnis zwischen 1:8 und 8:1. Wenn nichts angegeben wird, empfiehlt das Modell automatisch eine Auflösung auf Basis des Prompts

parameters.watermark

boolean

Standard:"false"

Ob ein Wasserzeichen hinzugefügt wird. Standard ist false

Generiert aus dem Schema, das der Router unter `GET /v2/models/qwen/qwen-image-3.0-pro/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das er einen Aufruf prüft, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

code

string

Der Fehlercode der fehlgeschlagenen Anfrage (wird bei erfolgreicher Anfrage nicht zurückgegeben)

message

string

Detaillierte Informationen zur fehlgeschlagenen Anfrage (wird bei erfolgreicher Anfrage nicht zurückgegeben)

output

object

Enthält die Ergebnisse der Modellgenerierung

output.choices

object[]

Die Liste der Ergebnisoptionen

output.choices[].finish_reason

string

Der Grund, warum die Aufgabe gestoppt wurde. Der Wert ist stop, wenn die Aufgabe normal abgeschlossen wird

output.choices[].message

object

Die vom Modell zurückgegebene Nachricht

output.choices[].message.content

object[]

Der Inhalt der Nachricht mit den Informationen zum generierten Bild

output.choices[].message.content[].image

string

Die URL des generierten Bildes im PNG-Format. Der Link ist 24 Stunden gültig

output.choices[].message.content[].text

string

Ein Textelement, das anstelle eines Bildes zurückgegeben wird. Ein Element, das nur dieses Feld enthält, hat KEIN Asset erzeugt. Der Aufrufer richtet die Erkennung des Abschlusses daher nach `image` und nicht nach dem Vorhandensein eines Inhaltselements

output.choices[].message.role

string

Die Rolle der Nachricht. Fest auf assistant gesetzt

request_id

string

Eindeutige Kennung der Anfrage

usage

object

Die Ressourcennutzung dieses Aufrufs. Wird nur bei Erfolg zurückgegeben

usage.height

integer

Die Höhe des Ausgabebildes in Pixeln, bei Modellen, deren Nutzung sie anstelle von output_height meldet

usage.image_count

integer

Die Anzahl der zurückgegebenen Ausgabebilder, bei Modellen, deren Nutzung eine direkte Bildanzahl anstelle von output_image_count meldet

usage.input_image_count

integer

Die Anzahl der Eingabebilder in der Anfrage. Gibt 0 für Text zu Bild zurück

usage.input_image_type

string

Die Abrechnungsstufe der Eingabebilder, qima_input_1k oder qima_input_2k, bestimmt durch die Pixel-Fläche der Ausgabeauflösung

usage.output_height

integer

Die Höhe des finalen Ausgabebildes in Pixeln

usage.output_image_count

integer

Die tatsächlich zurückgegebene Anzahl an Ausgabebildern

usage.output_image_type

string

Die Abrechnungsstufe der Ausgabebilder, qima_output_1k oder qima_output_2k, bestimmt durch die Pixel-Fläche der Ausgabeauflösung

usage.output_width

integer

Die Breite des finalen Ausgabebildes in Pixeln

usage.width

integer

Die Breite des Ausgabebildes in Pixeln, bei Modellen, deren Nutzung sie anstelle von output_width meldet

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

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/qwen/qwen-image-3-0-pro/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/qwen/qwen-image-3-0-pro/code)

[Arrow 2](https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2/code)[Qwen Image 3.0](https://docs.comfy.org/de/development/comfy-router/models/qwen/qwen-image-3-0/code)
