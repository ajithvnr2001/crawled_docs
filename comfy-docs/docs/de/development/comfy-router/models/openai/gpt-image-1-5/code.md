---
url: https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-1-5/code/
title: GPT Image 1.5 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:13.624945+00:00
---

# GPT Image 1.5 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-1-5/code/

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



OpenAI

# GPT Image 1.5 mit Comfy Router verwenden

Seite kopierenSeite kopieren

openai/gpt-image-1.5 über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `openai/gpt-image-1.5`, bereitgestellt von Comfy Router aus OpenAI. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `openai/gpt-image-1.5` **Endpunkt:** `POST https://api.comfy.org/v2/models/openai/gpt-image-1.5`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "openai/gpt-image-1.5",
            {
                "prompt": "a rocketship on a launchpad",
                "quality": "low",
                "size": "1024x1024",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("openai/gpt-image-1.5", {
      prompt: "a rocketship on a launchpad",
      quality: "low",
      size: "1024x1024",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/openai/gpt-image-1.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a rocketship on a launchpad\", \"quality\": \"low\", \"size\": \"1024x1024\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/openai/gpt-image-1.5/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgeholt. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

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
                "openai/gpt-image-1.5",
                {
                    "prompt": "a rocketship on a launchpad",
                    "quality": "low",
                    "size": "1024x1024",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("openai/gpt-image-1.5", {
      prompt: "a rocketship on a launchpad",
      quality: "low",
      size: "1024x1024",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201, request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/openai/gpt-image-1.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a rocketship on a launchpad\", \"quality\": \"low\", \"size\": \"1024x1024\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/openai/gpt-image-1.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/openai/gpt-image-1.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

background

string

Hintergrundtransparenz. `auto` überlässt die Auswahl dem Modell.Mögliche Werte: `transparent`, `opaque`, `auto`

image

string | string[]

Das zu bearbeitende Quellbild bzw. die zu bearbeitenden Quellbilder. DAS VORHANDENSEIN DIESES FELDS WÄHLT DIE BEARBEITUNGSOPERATION AUS: Lassen Sie es für die Text-zu-Bild-Generierung vollständig weg. Das veröffentlichte Beispiel des Modells ist der GENERIERUNGSAUFRUF, der dieses Feld weglässt. Das Hinzufügen von `image` macht den gesamten Unterschied zwischen den beiden Modi aus: gleicher Endpunkt, gleiche Modell-ID. Die Ausnahme ist, dass ein Bearbeitungs-Prompt die GEWÜNSCHTE ÄNDERUNG beschreibt und nicht die Szene, weshalb sich der unten stehende Bearbeitungs-Body vom Generierungsbeispiel unterscheidet, obwohl strukturell nur dieses Feld neu ist. Er ist genau so kopierbar, wie er abgedruckt ist: `{"prompt": "give the rocketship rainbow coloring", "image": ["data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg=="], "size": "1024x1024"}`: Die Payload ist ein vollständiges 1x1-PNG, keine Abkürzung, und dieser Body ist als akzeptierter Fall in Routers eigenen Tests zur Validierung von Anfragen festgeschrieben. Ersetzen Sie die Payload durch die Bytes Ihres eigenen Bildes. Es akzeptiert ein Bild oder ein Array davon; gpt-image-1 und später akzeptieren bis zu 16, was Router anhand dieses Schemas vor dem Versand durchsetzt.

mask

string

Ein Bild, entweder als HTTPS-URL, die Router im Namen des Aufrufers abruft, oder als `data:image/<format>;base64,<payload>`-URI, die die Bytes inline enthält. Akzeptierte Bildtypen sind png, webp und jpeg, und diese Menge wird zur Auflösungszeit DURCHGESETZT und nicht dem Anbieter überlassen: Ein svg, gif, avif oder tiff wird hier abgelehnt, wobei das von Ihnen gesendete Bild benannt wird, statt zu einem Partnerfehler zwei Stationen von der Ursache entfernt zu werden. Bevorzugen Sie die URL-Form. Eine Base64-Payload wird um etwa den Faktor 4/3 größer, und der gesamte Request-Body ist auf 100 MiB begrenzt, sodass die Inline-Form bei einem Quellbild von etwa 75 MB an ihre Grenze stößt; eine URL umgeht das vollständig. Die am Ende dieser Beschreibung genannten Medienobergrenzen pro Bild und pro Anfrage sind strenger als die Body-Obergrenze, sodass Sie bei einem Bild realistischer Größe zuerst auf diese stoßen. DIE URL MUSS OHNE IHRE ZUGANGSDATEN AUFLÖSBAR SEIN. Router ruft sie serverseitig ab und sendet keine Anmeldedaten des Aufrufers mit der Anfrage, daher ist eine vorab signierte URL die unterstützte Form: eine, deren Signatur in der Query-Zeichenfolge steht. Ein authentifizierter Endpunkt wie `/api/assets/{id}/content` antwortet Router mit 401 statt mit dem Bild; fordern Sie diese URL selbst an und übergeben Sie die signierte URL, auf die sie weiterleitet. DER ABRUF IST AUF EINE BENANNTE MENGE VON HOSTS BESCHRÄNKT und nicht auf das offene Internet, und dieselbe Liste wird sowohl auf jeden Weiterleitungsschritt als auch auf die von Ihnen gesendete URL erneut angewendet: Eine URL auf einem anderen Host oder eine, die von der Liste weg weiterleitet, wird daher abgelehnt, bevor irgendein Anbieter kontaktiert wird. Heute umfasst diese Liste ausschließlich Comfys eigene Asset-Auslieferung: eine signierte `storage.googleapis.com`-URL unter einem Comfy-Asset-Bucket, und genau darauf leitet `/api/assets/{id}/content` Sie weiter. Ein Partner-CDN oder ein einfacher HTTPS-Host steht NICHT auf der Liste. ZWEI ERWEITERUNGEN WERDEN AUSGEROLLT UND SIND HEUTE BEIDE STANDARDMÄSSIG DEAKTIVIERT. Sie werden hinter EINEM Schalter ausgeliefert und gemeinsam aktiviert; betrachten Sie alles Folgende daher als zukünftig und nicht als etwas, auf das Sie schon bauen sollten: Fragen Sie nach, bevor Sie sich auf eine der beiden verlassen. DIE ERSTE betrifft den Bucket, in den `POST /customers/storage` Ihren Upload signiert. Bis das Rollout Ihre Umgebung erreicht, wird eine Upload-URL von diesem Endpunkt hier abgelehnt, obwohl der Bucket Comfy gehört und der Host derselbe ist: „Laden Sie zu Comfy hoch und übergeben Sie dann die URL“ funktioniert also NOCH NICHT, und die Form, die funktioniert, ist die signierte URL, auf die `/api/assets/{id}/content` weiterleitet. DIE ZWEITE WIRD PRO KONTO AKTIVIERT und nicht für alle auf einmal, da der Bucket hinter diesen Hosts Ihnen und nicht uns gehört: Selbst wenn der obige Schalter aktiviert ist, wird ein Konto, für das eingehende Medien von Drittanbietern nicht aktiviert wurden, abgelehnt, und ihm wird genau das gesagt, statt dass ihm mitgeteilt wird, der Host werde nicht unterstützt. Bitten Sie Ihren Comfy-Ansprechpartner, sie für Ihr Konto zu aktivieren. Sie lässt zusätzlich diese Objektspeicher-Hosts von Drittanbietern zu, bei denen der Bucket Ihnen gehört und Router keinen Eigentümerschaftsanspruch darauf erhebt: Cloudflare R2 (`<account>.r2.cloudflarestorage.com`, `pub-<hash>.r2.dev`), Amazon S3 (`s3.amazonaws.com` und `s3.<region>.amazonaws.com`, entweder in der Path-Style-Form oder in der Form mit vorangestelltem `<bucket>.`), Azure Blob Storage (`<account>.blob.core.windows.net`) und Alibaba Cloud OSS (`<bucket>.oss-<region>.aliyuncs.com`, einschließlich des `oss-accelerate`-Endpunkts). Dabei handelt es sich speziell um Objektspeicher-Endpunkte: Ein Allzweck-Endpunkt auf derselben Anbieterdomain, etwa ein Alibaba Function Compute-Trigger, steht nicht auf der Liste und wird abgelehnt. ABGEGLICHEN WIRD DIE HOSTNAMEN-FORM, NICHT DER ANBIETER: Die Nennung eines Anbieters oben bedeutet also NICHT, dass jede URL, die dieser Anbieter ausstellen kann, akzeptiert wird, und drei Beinahe-Treffer sollten ausdrücklich genannt werden, weil ein Aufrufer berechtigterweise mit jedem davon ankommen kann. Eine BENUTZERDEFINIERTE R2-DOMAIN (`cdn.example.com`) wird NICHT akzeptiert: Cloudflare dokumentiert `pub-<hash>.r2.dev` als rate-limitierten Debug-Hostnamen und leitet Produktionsverkehr stattdessen auf eine benutzerdefinierte Domain, aber eine benutzerdefinierte Domain enthält in ihrem Hostnamen nichts, was sie als R2 identifiziert, sodass Router sie nicht von einem anderen Host unterscheiden kann und sie ablehnt: Signieren Sie den Endpunkt `<account>.r2.cloudflarestorage.com` vorab, oder verwenden Sie die Form `pub-<hash>.r2.dev`. Auch der IPv6-Dualstack-Endpunkt von S3 (`s3.dualstack.<region>.amazonaws.com`) wird nicht akzeptiert; verwenden Sie den einfachen regionalen Endpunkt. Auch die alternative DNS-Zone von Azure Blob (`<account>.z<N>.blob.storage.azure.net`) wird nicht akzeptiert; verwenden Sie `<account>.blob.core.windows.net`. Die Ablehnung, die Sie erhalten, nennt dieselben Formen, sodass Sie nicht hierherkommen müssen, um sie nachzulesen. Die Platzhalter `<account>` und `pub-<hash>` oben zeigen die Form, mit der Sie normalerweise eintreffen; sie sind keine Tiefenbeschränkung. Der Abgleich erfolgt über das Domänensuffix des Objektspeichers, daher wird auch ein tieferer Name unter demselben Namespace (`a.b.pub-<hash>.r2.dev`) akzeptiert. Was dadurch NICHT erweitert wird, ist der Namespace selbst: Das Suffix muss weiterhin eines der aufgeführten sein. Das folgende Beispiel zeigt nur die Form: Ein echter Wert enthält außerdem die Signatur-Query-Parameter, die hier bewusst weggelassen werden, weil ein veröffentlichtes Beispiel für immer in der Spezifikation steht und eine echte Signatur sowohl ein offengelegtes Zugangsdatum als auch ein Link ist, der nicht mehr funktioniert. Jedes Bild ist auf 25 MiB begrenzt, und die Bilder einer Anfrage sind insgesamt auf 64 MiB begrenzt. Die einzige Ausnahme ist ideogram/ideogram-4-5 Precise Edit (ein Aufruf, der `image` sendet), wo `context_window` verfügbar ist: Dort darf jedes Bild bis zu 50 MB (50,000,000 Bytes) und 67,108,864 Pixel groß sein, und die Bilder einer Anfrage dürfen insgesamt bis zu 128 MiB groß sein.

model

string

Das auszuführende gpt-image-Modell. Router fügt die adressierte Modell-ID ein, daher sendet ein Aufrufer, der /v2/models/openai/gpt-image-2 adressiert, dieses Feld nicht.

moderation

string

Einstellung für die InhaltsmoderationMögliche Werte: `low`, `auto`

n

integer

Die Anzahl der zu generierenden Bilder (1-10).Bereich: `1` bis `10`

output_compression

integer

Komprimierungsstufe für JPEG oder WebP (0-100)Bereich: `0` bis `100`

output_format

string

Format des AusgabebildesMögliche Werte: `png`, `webp`, `jpeg`

partial_images

integer

Nur zusammen mit einem Live-Stream sinnvoll, den diese Schnittstelle nicht bereitstellen kann: `stream` wird auf `false` gesetzt, selbst wenn Sie es senden. Bei einer Generierung wird jeder andere Wert als `0` oder `null` mit einem 400 abgelehnt, unabhängig davon, ob die Anfrage auch `stream: true` sendet; bei einer Anfrage mit `image` wird das Feld verworfen statt weitergeleitet. Lassen Sie es weg.Bereich: `0` bis `3`

prompt

string

erforderlich

Eine Textbeschreibung des zu generierenden Bildes oder der an `image` vorzunehmenden Bearbeitung.

quality

string

Die Qualität des generierten oder bearbeiteten Bildes. `xhigh` und `max` sind die beiden Stufen, für die gpt-image-2.5-flare und gpt-image-2.5-sunburst hinzugefügt wurden; `standard` und `hd` sind Schreibweisen aus der DALL-E-Ära, die kein zugelassenes Modell liest.Mögliche Werte: `auto`, `low`, `medium`, `high`, `xhigh`, `max`, `standard`, `hd`

size

string

Größe des Bildes (z. B. 1024x1024, 1536x1024, auto)

stream

boolean

Deklariert, damit ein Aufrufer, der es sendet, nicht abgelehnt wird, auf dieser Schnittstelle jedoch wirkungslos: Router setzt es vor dem Versand auf `false`, weil er die Anbieterantwort erfasst, statt einen `text/event-stream` weiterzuleiten (eine Anfrage mit `image` verwirft das Feld stattdessen, da die Bearbeitung ohne es neu kodiert wird). Keine Comfy-Schnittstelle bietet das Streaming von Teilbildern für gpt-image an: Der v1-Ingress `POST /proxy/openai/images/generations` lehnt `stream: true` mit einem 400 ab und leitet die Anfrage nie an den Upstream weiter; lassen Sie das Feld daher weg und lesen Sie die abgeschlossene Antwort als einen einzigen JSON-Body. Da der Stream nie geöffnet wird, gilt die Einschränkung von OpenAI zur Kombination von `stream: true` mit `n` größer als 1 hier nicht; `n` wird so weitergeleitet, wie es gesendet wurde.

user

string

Eine eindeutige Kennung für die Überwachung von Endbenutzern

Generiert aus dem Schema, das Router unter `GET /v2/models/openai/gpt-image-1.5/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

data

object[]

data[].b64_json

string

Base64-kodierte Bilddaten

data[].revised_prompt

string

Überarbeiteter Prompt

data[].url

string

URL des Bildes

usage

object

usage.input_tokens

integer

usage.input_tokens_details

object

usage.input_tokens_details.image_tokens

integer

usage.input_tokens_details.text_tokens

integer

usage.output_tokens

integer

usage.output_tokens_details

object

usage.output_tokens_details.image_tokens

integer

usage.output_tokens_details.text_tokens

integer

usage.total_tokens

integer

background

string

Ob der Hintergrund des generierten Bildes `opaque` oder `transparent` ist, so wie OpenAI ihn für diese Generierung aufgelöst hat. Der Parameter der Anfrage hat den Standardwert `auto`; hier erfährt also ein Aufrufer, der ihn nicht festgelegt hat, welcher Wert tatsächlich erzeugt wurde.

created

integer

Unix-Zeitstempel in Sekunden, wann die Generierung abgeschlossen wurde. Er ist das einzige Mitglied, das OpenAI in einer Bildgenerierungsantwort als erforderlich deklariert, daher ist er immer vorhanden, wenn OpenAI der Erzeuger ist; eine von fal, minimax, wavespeed oder runware bereitgestellte Antwort auf einer der IDs, die über ein alternatives Backend laufen, lässt ihn vollständig weg, genau wie die anderen vier Mitglieder der aufgelösten Parameter. Als `int64` deklariert, weil ein heutiger Epoch-Wert nahe genug an 2^31 liegt, sodass ein unformatierter `integer` in vielen SDK-Generatoren ein 32-Bit-Feld erzeugt.Format: `int64`

output_format

string

Die Kodierung der Bytes in `data[].b64_json`: `png`, `webp` oder `jpeg`. Es ist das Format, das OpenAI tatsächlich kodiert hat, also `output_format` der Anfrage, wenn eines gesendet wurde, und `png`, wenn keines gesendet wurde; ein Decoder kann sich darauf stützen, statt das Format aus der Anfrage erneut abzuleiten.

quality

string

Die Qualitätsstufe, mit der die Generierung tatsächlich ausgeführt wurde: OpenAI meldet eine der Stufen `low`, `medium`, `high`, `xhigh` oder `max`. Es ist die aufgelöste Stufe, keine bloße Wiedergabe der Anfrage, deren eigenes `quality` den Standardwert `auto` hat.

size

string

Die Pixelabmessungen, mit denen die Generierung tatsächlich ausgeführt wurde, im Format `<width>x<height>`. Es ist die aufgelöste Größe: Das `size` der Anfrage hat den Standardwert `auto` und lässt `auto` ausdrücklich zu; daher werden die tatsächlich verwendeten Abmessungen nur hier gemeldet.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "a rocketship on a launchpad",
      "quality": "low",
      "size": "1024x1024"
    }
    

### Ausgaben
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "b64_json": "PGJhc2U2ND4="
        }
      ],
      "usage": {
        "input_tokens": 12,
        "input_tokens_details": {
          "image_tokens": 0,
          "text_tokens": 12
        },
        "output_tokens": 1056,
        "total_tokens": 1068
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/openai/gpt-image-1-5/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/openai/gpt-image-1-5/code)

[GPT 6 Sol](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-6-sol/code)[GPT Image 2.5 Flare](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-2-5-flare/code)
