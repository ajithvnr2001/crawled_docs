---
url: https://docs.comfy.org/de/development/comfy-router/models/gemini-decisions/gemini-decision-2/code/
title: Gemini Decision 2 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:47.911866+00:00
---

# Gemini Decision 2 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/gemini-decisions/gemini-decision-2/code/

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



Gemini Decisions

# Gemini Decision 2 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie gemini-decisions/gemini-decision-2 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `gemini-decisions/gemini-decision-2`, bereitgestellt über Comfy Router von Gemini Decisions. **Eingabe:** Text, Bild, Audio, Video · **Ausgabe:** Text

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `gemini-decisions/gemini-decision-2` **Endpunkt:** `POST https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2`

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
            "gemini-decisions/gemini-decision-2",
            {
                "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
                "questions": {
                    "area": {
                        "criteria": {
                            "billing": "Payments, credits or invoices",
                            "export": "Rendering or exporting files",
                        },
                        "instructions": "Which product area is affected?",
                        "type": "choice",
                    },
                    "blocked": {
                        "instructions": "Is the customer unable to complete their work without a workaround?",
                        "type": "noul",
                    },
                    "impact": {
                        "criteria": ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
                        "instructions": "How much does this issue affect the customer's work?",
                        "type": "score",
                    },
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("gemini-decisions/gemini-decision-2", {
      input: "Video export fails for everyone on our team after today's update. We have no workaround.",
      questions: {
        area: {
          criteria: {
            billing: "Payments, credits or invoices",
            export: "Rendering or exporting files",
          },
          instructions: "Which product area is affected?",
          type: "choice",
        },
        blocked: {
          instructions: "Is the customer unable to complete their work without a workaround?",
          type: "noul",
        },
        impact: {
          criteria: ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
          instructions: "How much does this issue affect the customer's work?",
          type: "score",
        },
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Video export fails for everyone on our team after today's update. We have no workaround.\", \"questions\": {\"area\":{\"criteria\":{\"billing\":\"Payments, credits or invoices\",\"export\":\"Rendering or exporting files\"},\"instructions\":\"Which product area is affected?\",\"type\":\"choice\"},\"blocked\":{\"instructions\":\"Is the customer unable to complete their work without a workaround?\",\"type\":\"noul\"},\"impact\":{\"criteria\":[\"Cosmetic issue\",\"Work is slower, but a workaround exists\",\"Work cannot continue\"],\"instructions\":\"How much does this issue affect the customer's work?\",\"type\":\"score\"}}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "gemini-decisions/gemini-decision-2",
                {
                    "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
                    "questions": {
                        "area": {
                            "criteria": {
                                "billing": "Payments, credits or invoices",
                                "export": "Rendering or exporting files",
                            },
                            "instructions": "Which product area is affected?",
                            "type": "choice",
                        },
                        "blocked": {
                            "instructions": "Is the customer unable to complete their work without a workaround?",
                            "type": "noul",
                        },
                        "impact": {
                            "criteria": ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
                            "instructions": "How much does this issue affect the customer's work?",
                            "type": "score",
                        },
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
    const handle = await comfy.models.submit("gemini-decisions/gemini-decision-2", {
      input: "Video export fails for everyone on our team after today's update. We have no workaround.",
      questions: {
        area: {
          criteria: {
            billing: "Payments, credits or invoices",
            export: "Rendering or exporting files",
          },
          instructions: "Which product area is affected?",
          type: "choice",
        },
        blocked: {
          instructions: "Is the customer unable to complete their work without a workaround?",
          type: "noul",
        },
        impact: {
          criteria: ["Cosmetic issue", "Work is slower, but a workaround exists", "Work cannot continue"],
          instructions: "How much does this issue affect the customer's work?",
          type: "score",
        },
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
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": \"Video export fails for everyone on our team after today's update. We have no workaround.\", \"questions\": {\"area\":{\"criteria\":{\"billing\":\"Payments, credits or invoices\",\"export\":\"Rendering or exporting files\"},\"instructions\":\"Which product area is affected?\",\"type\":\"choice\"},\"blocked\":{\"instructions\":\"Is the customer unable to complete their work without a workaround?\",\"type\":\"noul\"},\"impact\":{\"criteria\":[\"Cosmetic issue\",\"Work is slower, but a workaround exists\",\"Work cannot continue\"],\"instructions\":\"How much does this issue affect the customer's work?\",\"type\":\"score\"}}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/gemini-decisions/gemini-decision-2/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

Die gemeinsame Eingabe. Ein String, ein einzelner Inhaltsblock oder ein Array aus Inhaltsblöcken (Text, Bild, Audio, Video, Dokument)

model

string

Modellname: ‘gemini-decision-1’ oder ‘gemini-decision-2’. Auf der Route von Comfy Router wird er aus dem Pfad übergeben und kann weggelassen werden; Comfy Router bietet nur gemini-decision-2

questions

object

erforderlich

1-1,000 benannte Fragen. Jeder Schlüssel wird zum passenden Schlüssel in answers

Generiert aus dem Schema, das Router unter `GET /v2/models/gemini-decisions/gemini-decision-2/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

answers

object

Eine Antwort pro Frage, mit dem Fragennamen als Schlüssel

usage

object

Token-Nutzung einer Entscheidungsanfrage

usage.input_tokens_by_modality

object[]

Token-Anzahl für eine Modalität.

usage.input_tokens_by_modality[].modality

string

Eines von `text`, `image`, `audio`, `video`, `document`.

usage.input_tokens_by_modality[].tokens

integer

usage.total_input_tokens

integer

Für diese Anfrage gelesene Eingabe-Tokens: die gemeinsame Eingabe einmal plus jede Frage. Abrechnung pro Eingabe-TokenFormat: `int64`

usage.total_output_tokens

integer

Immer 0Format: `int64`

usage.total_tokens

integer

Format: `int64`

## Beispiele

### Eingaben
    
    
    {
      "input": "Video export fails for everyone on our team after today's update. We have no workaround.",
      "questions": {
        "area": {
          "criteria": {
            "billing": "Payments, credits or invoices",
            "export": "Rendering or exporting files"
          },
          "instructions": "Which product area is affected?",
          "type": "choice"
        },
        "blocked": {
          "instructions": "Is the customer unable to complete their work without a workaround?",
          "type": "noul"
        },
        "impact": {
          "criteria": [
            "Cosmetic issue",
            "Work is slower, but a workaround exists",
            "Work cannot continue"
          ],
          "instructions": "How much does this issue affect the customer's work?",
          "type": "score"
        }
      }
    }
    

### Ausgaben
    
    
    {
      "answers": {
        "area": {
          "choice": "export",
          "confidence": 0.86,
          "probabilities": {
            "billing": 0.07,
            "export": 0.93
          },
          "type": "choice"
        },
        "blocked": {
          "confidence": 0.94,
          "noul": 0.97,
          "type": "noul"
        }
      },
      "usage": {
        "input_tokens_by_modality": [
          {
            "modality": "text",
            "tokens": 182
          }
        ],
        "total_input_tokens": 182,
        "total_output_tokens": 0,
        "total_tokens": 182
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

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/gemini-decisions/gemini-decision-2/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/gemini-decisions/gemini-decision-2/code)

[AI Skin Enhancer Flexible](https://docs.comfy.org/de/development/comfy-router/models/freepik/ai-skin-enhancer-flexible/code)[Gemini Omni 1.1 Flash](https://docs.comfy.org/de/development/comfy-router/models/gemini-interactions/gemini-omni-1-1-flash/code)
