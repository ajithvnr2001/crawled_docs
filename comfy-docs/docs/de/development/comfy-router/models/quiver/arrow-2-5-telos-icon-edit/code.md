---
url: https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code/
title: Arrow 2.5 Telos Icon Edit mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:48.149166+00:00
---

# Arrow 2.5 Telos Icon Edit mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code/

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



Quiver

# Arrow 2.5 Telos Icon Edit mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie quiver/arrow-2.5-telos-icon-edit über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `quiver/arrow-2.5-telos-icon-edit`, bereitgestellt über Comfy Router von Quiver. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `quiver/arrow-2.5-telos-icon-edit` **Endpunkt:** `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit`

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
            "quiver/arrow-2.5-telos-icon-edit",
            {
                "prompt": "Add a small lightning bolt to the plug.",
                "svg_source": {
                    "url": "https://example.com/icons/charging-station.svg",
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("quiver/arrow-2.5-telos-icon-edit", {
      prompt: "Add a small lightning bolt to the plug.",
      svg_source: {
        url: "https://example.com/icons/charging-station.svg",
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Add a small lightning bolt to the plug.\", \"svg_source\": {\"url\":\"https://example.com/icons/charging-station.svg\"}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "quiver/arrow-2.5-telos-icon-edit",
                {
                    "prompt": "Add a small lightning bolt to the plug.",
                    "svg_source": {
                        "url": "https://example.com/icons/charging-station.svg",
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
    const handle = await comfy.models.submit("quiver/arrow-2.5-telos-icon-edit", {
      prompt: "Add a small lightning bolt to the plug.",
      svg_source: {
        url: "https://example.com/icons/charging-station.svg",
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
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Add a small lightning bolt to the plug.\", \"svg_source\": {\"url\":\"https://example.com/icons/charging-station.svg\"}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-edit/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

allow_styles

boolean

Auf wahr setzen, damit diese Anfrage einen neuen wiederverwendbaren Stil speichert

attributes

object

Optionale SVG-Root-Attribute für das Ergebnis.

attributes.viewBox

object

Die viewBox des SVG-Wurzelelements des Ergebnisses.

attributes.viewBox.height

number

Höhe der viewBox.

attributes.viewBox.minX

number

Minimale x-Koordinate der viewBox.

attributes.viewBox.minY

number

Minimale y-Koordinate der viewBox.

attributes.viewBox.width

number

Breite der viewBox.

model

string

Modellkennung für die Symbolbearbeitung

prompt

string

Anweisung zum Bearbeiten. Lassen Sie sie weg, wenn Sie stroke senden.

reasoning_effort

string

Reasoning-Aufwand für die Bearbeitung (low, medium, high oder xhigh). Wenn nicht angegeben, verwendet Quiver seinen Standardwert.

references

object[]

Optionale Referenzbilder für die Bearbeitung

references[].base64

string

Base64-kodierte Bilddaten

references[].url

string (uri)

Netzwerk-Bild-URL. Nur http/https-URLs sind zulässig.Format: `uri`

sRef

string

Eine gespeicherte Stilreferenz aus einer früheren Antwort zu einem Symbol

settings

object

Optionale Bearbeitungseinstellungen. Senden Sie temperature nicht mit `arrow-2.5-telos`, da es keine Sampling-Parameter akzeptiert.

settings.seed

integer

Zufälliger Seed

settings.temperature

number

Sampling-Temperatur

stroke

object

Exakte Konturwerte, die auf jede sichtbare Kontur angewendet werden. Legen Sie mindestens ein Feld fest.

stroke.color

string

Konturfarbe als Hex-Wert, zum Beispiel #1F2937

stroke.linecap

string

Linienabschluss (butt, round oder square)

stroke.linejoin

string

Linienverbindung (Gehrung, Rund oder Fase)

stroke.width

number

Strichbreite

svg_source

object

erforderlich

SVG-Eingabe für Quiver AI (URL oder base64)

svg_source.base64

string

Base64-kodierte SVG-Payload

svg_source.url

string (uri)

Netzwerk-SVG-URL. Nur http/https-URLs sind zulässig.Format: `uri`

Generiert aus dem Schema, das Router unter `GET /v2/models/quiver/arrow-2.5-telos-icon-edit/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

changed

boolean

Wahr, wenn die Bearbeitung das Symbol geändert hat

created

integer

erforderlich

Unix-Zeitstempel der Erstellung

credits

integer

Credit-Kosten für Modelle mit festen Credits. Bei tokenbasierten Modellen entfällt dieser Wert; sie melden die Token-Summen in der Nutzung.Bereich: `0` bis `…`

id

string

erforderlich

Eindeutige Kennung für die Bearbeitung

reasoning_effort

string

Reasoning-Aufwand Quiver angewendet

sRef

string

Die Stilreferenz des Symbols

service_tier

string

Service-Tier Quiver angewendet

svg

string

erforderlich

Rohes SVG-Markup des bearbeiteten Symbols

usage

object

Token-Gesamtsummen für die Anfrage. `input_tokens_details` gibt die gecachten Eingabe- und Cache-Write-Tokens an, für die eigene Preise gelten.

usage.input_tokens

integer

Anzahl der Eingabe-TokenBereich: `0` bis `…`

usage.input_tokens_details

object

usage.input_tokens_details.cache_write_tokens

integer

In den Cache geschriebene Eingabe-TokensBereich: `0` bis `…`

usage.input_tokens_details.cached_tokens

integer

Aus dem Cache gelesene Eingabe-TokensBereich: `0` bis `…`

usage.output_tokens

integer

Anzahl der Ausgabe-Tokens, Reasoning-Tokens enthaltenBereich: `0` bis `…`

usage.output_tokens_details

object

usage.output_tokens_details.reasoning_tokens

integer

Reasoning-Tokens, bereits in output_tokens mitgezähltBereich: `0` bis `…`

usage.total_tokens

integer

Gesamtzahl der TokensBereich: `0` bis `…`

## Beispiele

### Eingaben
    
    
    {
      "prompt": "Add a small lightning bolt to the plug.",
      "svg_source": {
        "url": "https://example.com/icons/charging-station.svg"
      }
    }
    

### Ausgaben
    
    
    {
      "changed": true,
      "created": 1767225600,
      "id": "icon_edit_018f2c7a4b1e7c3d9a056e2f8b41d0c9",
      "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 24 24\"><path d=\"M7 2h10v20H7z\"/></svg>",
      "usage": {
        "input_tokens": 900,
        "output_tokens": 900,
        "total_tokens": 1800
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code)

[Arrow 2.5 Telos Edit SVG](https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2-5-telos-edit-svg/code)[Arrow 2.5 Telos Icon Set](https://docs.comfy.org/de/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code)
