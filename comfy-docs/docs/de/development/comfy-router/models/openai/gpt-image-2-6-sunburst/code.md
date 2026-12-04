---
url: https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-2-6-sunburst/code/
title: GPT Image 2.6 Sunburst mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:14.302884+00:00
---

# GPT Image 2.6 Sunburst mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-2-6-sunburst/code/

## Auf dieser Seite

Nach oben

  * Schnellstart
  * Bereitstellende Anbieter
  * Schema
    * Eingaben
    * Ausgaben
  * Beispiele
    * Eingaben
    * Ausgaben
  * Bevor Sie live gehen



OpenAI

# GPT Image 2.6 Sunburst mit Comfy Router verwenden

Seite kopierenSeite kopieren

openai/gpt-image-2.6-sunburst über Comfy Router aufrufen: Endpoint, Aufbau der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `openai/gpt-image-2.6-sunburst`, die Comfy Router von OpenAI bereitstellt. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `openai/gpt-image-2.6-sunburst` **Endpunkt:** `POST https://api.comfy.org/v2/models/openai/gpt-image-2.6-sunburst`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "openai/gpt-image-2.6-sunburst",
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
    const { data } = await comfy.models.run("openai/gpt-image-2.6-sunburst", {
      prompt: "a rocketship on a launchpad",
      quality: "low",
      size: "1024x1024",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/openai/gpt-image-2.6-sunburst \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a rocketship on a launchpad\", \"quality\": \"low\", \"size\": \"1024x1024\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/openai/gpt-image-2.6-sunburst/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "openai/gpt-image-2.6-sunburst",
                {
                    "prompt": "a rocketship on a launchpad",
                    "quality": "low",
                    "size": "1024x1024",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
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
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("openai/gpt-image-2.6-sunburst", {
      prompt: "a rocketship on a launchpad",
      quality: "low",
      size: "1024x1024",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/openai/gpt-image-2.6-sunburst/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"a rocketship on a launchpad\", \"quality\": \"low\", \"size\": \"1024x1024\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/openai/gpt-image-2.6-sunburst/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/openai/gpt-image-2.6-sunburst/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Bereitstellende Anbieter

Dieses Modell wird direkt von Comfy Router bereitgestellt, sofern die Anfrage keinen anderen Anbieter nennt. Die folgenden Anbieter stellen es ebenfalls bereit, über denselben Endpunkt und mit derselben Modell-ID, ausgewählt mit dem Query-Parameter `model_provider`.

  * **Comfy** (Standard): `POST https://api.comfy.org/v2/models/openai/gpt-image-2.6-sunburst`
  * **MiniMax** , als `minimax/minimax-gpt-image-2.6-sunburst`: `POST https://api.comfy.org/v2/models/openai/gpt-image-2.6-sunburst?model_provider=minimax`

`strict_mode` ist standardmäßig false, daher übersetzt Router den auf dieser Seite dokumentierten nativen Request-Body in das eigene Schema des Anbieters und übersetzt die Antwort zurück. Siehe [`model_provider`, `strict_mode` und `fallback_provider`](https://docs.comfy.org/de/development/comfy-router/reference#post-v2modelsprovidermodel) in der API-Referenz und [Bereitstellende Anbieter](https://docs.comfy.org/de/development/comfy-router/providers) für jedes auf diese Weise geroutete Modell.

## Schema

### Eingaben

background

string

Hintergrundtransparenz. `auto` lässt das Modell wählen.Mögliche Werte: `transparent`, `opaque`, `auto`

frame_count

integer

Die Anzahl der Frames im animierten GIF (2-16, der Bereich von OpenAI), nur sinnvoll mit `output_format: "gif"`: bei jedem anderen `output_format` wird sie abgelehnt. Wird sie bei einer GIF-Anfrage weggelassen, gilt OpenAIs eigener Standardwert von 9, AUSSER Comfy begrenzt dieses Feld zusätzlich pro Umgebung (ROUTER_OPENAI_IMAGE_GIF_MAX_FRAMES, nie über dem eigenen Maximum dieses Felds von 16): Ein Wert über der konfigurierten Obergrenze wird abgelehnt, und ein weggelassenes `frame_count` wird abgelehnt statt still abgesenkt, wenn der Standardwert von 9 selbst die konfigurierte Obergrenze überschreitet. So wird dem Aufrufer gesagt, `frame_count` explizit zu setzen, statt eine stillschweigend kleinere Animation als den Standard von OpenAI zu erhalten. Die Anzahl der Frames begrenzt außerdem den Vorab-Kostenvoranschlag und die Ergebnisobergrenze von 64 MiB, die beide damit skalieren.Bereich: `2` bis `16`

frame_duration_ms

integer

Die Millisekunden, die jedes Frame angezeigt wird (OpenAIs eigener Bereich ist 20-2000, gerundet auf 10 ms), nur sinnvoll mit `output_format: "gif"`: bei jedem anderen `output_format` wird sie abgelehnt. Wird sie bei einer GIF-Anfrage weggelassen, gilt OpenAIs eigener Standardwert von 200.Bereich: `20` bis `2000`

image

string | string[]

Das bzw. die zu bearbeitenden Quellbild(er). DAS VORHANDENSEIN DIESES FELDS WÄHLT DEN BEARBEITUNGSVORGANG AUS: Lassen Sie es für die Text-zu-Bild-Generierung vollständig weg. Das veröffentlichte Beispiel des Modells ist der Generierungsaufruf, der dieses Feld weglässt. Das Hinzufügen von `image` ist der gesamte Unterschied zwischen den beiden Modi: gleicher Endpunkt, gleiche Modell-ID. Ausnahme: Ein Bearbeitungs-Prompt beschreibt die ÄNDERUNG, die Sie wünschen, statt die Szene, sodass sich der Bearbeitungs-Body unten anders als das Generierungsbeispiel liest, obwohl strukturell nur dieses Feld neu ist. Der Body ist genau wie abgedruckt kopierbar: `{"prompt": "give the rocketship rainbow coloring", "image": ["data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg=="], "size": "1024x1024"}` — die Nutzlast ist ein vollständiges 1x1-PNG, keine Abkürzung, und dieser Body ist als akzeptierter Fall in Routers eigenen Tests zur Anfragevalidierung angeheftet. Ersetzen Sie die Bytes durch die Ihres eigenen Bildes. Akzeptiert ein Bild oder ein Array davon; gpt-image-1 und später akzeptieren bis zu 16, was Router anhand dieses Schemas vor dem Versand erzwingt.

mask

string

Ein Bild, entweder als https-URL, die Router im Namen des Aufrufers abruft, oder als `data:image/<format>;base64,<payload>`-URI, die die Bytes inline enthält. Akzeptierte Bildtypen sind png, webp und jpeg, und diese Menge wird ZUM ZEITPUNKT DER AUFLÖSUNG ERZWUNGEN statt dem Anbieter überlassen: Ein svg, gif, avif oder tiff wird hier abgelehnt, unter Nennung des von Ihnen gesendeten Bildes, statt zu einem Partnerfehler zwei Schritte von der Ursache entfernt zu werden. Bevorzugen Sie die URL-Form. Eine Base64-Nutzlast wird um etwa 4/3 größer, und der gesamte Request-Body ist auf 100 MiB begrenzt, sodass die Inline-Form bei einem Quellbild von etwa 75 MB an ihre Grenze stößt; eine URL umgeht das vollständig. Die am Ende dieser Beschreibung genannten Medienobergrenzen pro Bild und pro Anfrage sind strenger als die Body-Obergrenze, sodass Sie bei einem Bild realistischer Größe zuerst auf diese stoßen. DIE URL MUSS OHNE IHRE ANMELDEDATEN AUFLÖSBAR SEIN. Router ruft sie serverseitig ab und sendet keine Anmeldedaten des Aufrufers mit der Anfrage, daher ist eine vorab signierte URL, deren Signatur in der Query-Zeichenkette steht, die unterstützte Form. Ein authentifizierter Endpunkt wie `/api/assets/{id}/content` antwortet Router mit 401 statt mit dem Bild; fordern Sie diese URL selbst an und übergeben Sie die signierte URL, auf die sie weiterleitet. DER ABRUF IST AUF EINE FEST DEFINIERTE MENGE VON HOSTS BESCHRÄNKT statt auf das offene Internet, und dieselbe Liste wird sowohl auf jeden Weiterleitungsschritt als auch auf die von Ihnen gesendete URL erneut angewendet. Eine URL auf einem anderen Host oder eine, die von der Liste weg weiterleitet, wird daher abgelehnt, bevor ein Anbieter kontaktiert wird. Heute umfasst diese Liste ausschließlich Comfys eigene Asset-Bereitstellung: eine signierte `storage.googleapis.com`-URL unter einem Comfy-Asset-Bucket, also die Form, auf die `/api/assets/{id}/content` Sie weiterleitet. Ein Partner-CDN oder ein einfacher https-Host steht NICHT auf der Liste. ZWEI ERWEITERUNGEN WERDEN AUSGEROLLT UND SIND HEUTE BEIDE STANDARDMÄSSIG DEAKTIVIERT. Sie werden hinter EINEM Schalter ausgeliefert und gemeinsam aktiviert. Behandeln Sie alles Folgende daher als zukünftig statt als etwas, worauf Sie bereits aufbauen sollten: Fragen Sie nach, bevor Sie sich auf eine der beiden verlassen. Die ERSTE betrifft den Bucket, in den `POST /customers/storage` Ihren Upload signiert. Bis das Rollout Ihre Umgebung erreicht, wird eine Upload-URL von diesem Endpunkt hier abgelehnt, obwohl der Bucket Comfys eigener ist und der Host derselbe ist. „Bei Comfy hochladen und dann die URL übergeben“ funktioniert daher noch NICHT; die funktionierende Form ist die signierte URL, auf die `/api/assets/{id}/content` weiterleitet. Die ZWEITE wird PRO KONTO AKTIVIERT statt für alle auf einmal, da der Bucket hinter diesen Hosts Ihnen gehört und nicht uns: Selbst wenn der obige Schalter aktiviert ist, wird ein Konto, für das eingehende Medien von Drittanbietern nicht aktiviert wurden, abgelehnt, und ihm wird genau das gesagt, statt ihm mitzuteilen, der Host sei nicht unterstützt. Bitten Sie Ihren Comfy-Kontakt, sie für Ihr Konto zu aktivieren. Sie lässt zusätzlich diese Objektspeicher-Hosts von Drittanbietern zu, bei denen der Bucket Ihnen gehört und Router keinen Eigentumsanspruch darauf erhebt: Cloudflare R2 (`<account>.r2.cloudflarestorage.com`, `pub-<hash>.r2.dev`), Amazon S3 (`s3.amazonaws.com` und `s3.<region>.amazonaws.com`, entweder im Pfadstil oder in der Form mit vorangestelltem `<bucket>.`), Azure Blob Storage (`<account>.blob.core.windows.net`) und Alibaba Cloud OSS (`<bucket>.oss-<region>.aliyuncs.com`, einschließlich des `oss-accelerate`-Endpunkts). Dabei handelt es sich ausdrücklich um Objektspeicher-Endpunkte: Ein Allzweck-Endpunkt auf derselben Anbieterdomäne, etwa ein Trigger von Alibaba Function Compute, steht nicht auf der Liste und wird abgelehnt. Abgeglichen wird die Hostnamenform, nicht der Anbieter. Die Nennung eines Anbieters oben bedeutet daher nicht, dass jede URL, die dieser Anbieter erzeugen kann, akzeptiert wird, und drei Beinahe-Treffer verdienen eine ausdrückliche Erwähnung, weil ein Aufrufer durchaus mit jedem davon ankommen kann. Eine benutzerdefinierte R2-Domain (`cdn.example.com`) wird nicht akzeptiert: Cloudflare dokumentiert `pub-<hash>.r2.dev` als rate-limitierten Debug-Hostnamen und leitet Produktionsverkehr stattdessen auf eine benutzerdefinierte Domain, aber eine benutzerdefinierte Domain enthält in ihrem Hostnamen nichts, was sie als R2 identifiziert, daher kann Router sie nicht von einem beliebigen anderen Host unterscheiden und lehnt sie ab. Signieren Sie den Endpoint `<account>.r2.cloudflarestorage.com` vorab, oder verwenden Sie die Form `pub-<hash>.r2.dev`. Der IPv6-Dualstack-Endpoint von S3 (`s3.dualstack.<region>.amazonaws.com`) wird ebenfalls nicht akzeptiert; verwenden Sie den normalen regionalen Endpoint. Auch die alternative DNS-Zone von Azure Blob (`<account>.z<N>.blob.storage.azure.net`) wird nicht akzeptiert; verwenden Sie `<account>.blob.core.windows.net`. Die Ablehnung, die Sie zurückbekommen, nennt dieselben Formen, sodass Sie nicht hierherkommen müssen, um sie zu lesen. Die Platzhalter `<account>` und `pub-<hash>` oben zeigen die Form, mit der Sie normalerweise ankommen; sie sind keine Tiefenbeschränkung. Der Abgleich erfolgt anhand des Object-Storage-Domain-Suffix, daher wird auch ein tieferer Name unter demselben Namespace (`a.b.pub-<hash>.r2.dev`) akzeptiert. Was dadurch nicht erweitert wird, ist der Namespace selbst: Das Suffix muss weiterhin eines der aufgeführten sein. Das folgende Beispiel zeigt nur die Form: Ein echter Wert enthält außerdem die Signatur-Query-Parameter, die hier bewusst weggelassen werden, weil ein veröffentlichtes Beispiel für immer in der Spezifikation steht und eine echte Signatur sowohl offengelegte Anmeldedaten als auch ein Link ist, der nicht mehr funktioniert. Jedes Bild ist auf 25 MiB begrenzt, die Bilder einer Anfrage insgesamt auf 64 MiB. Die einzige Ausnahme ist ideogram/ideogram-4-5 Precise Edit (ein Aufruf, der `image` sendet), wo `context_window` verfügbar ist: Dort darf jedes Bild bis zu 50 MB (50,000,000 Bytes) und 67,108,864 Pixel groß sein, und die Bilder einer Anfrage insgesamt bis zu 128 MiB.

model

string

Das auszuführende gpt-image-Modell. Router fügt die adressierte Modell-ID ein, daher sendet ein Aufrufer, der /v2/models/openai/gpt-image-2.6-flare adressiert, dieses Feld nicht.

moderation

string

Einstellung für die InhaltsmoderationMögliche Werte: `low`, `auto`

n

integer

Die Anzahl der zu generierenden Bilder (1-10). Eine GIF-Anfrage (siehe `output_format`) lehnt jeden Wert außer 1 ab: OpenAIs eigene Beschreibung nennt `n` bei einer GIF-Anfrage „die Anzahl der Animationen“, was Router für v1 nicht bepreist.Bereich: `1` bis `10`

output_compression

integer

Komprimierungsstufe für JPEG oder WebP (0-100). Bei einer GIF-Anfrage wird sie abgelehnt: OpenAI akzeptiert keine Komprimierungsstufe für eine animierte Ausgabe.Bereich: `0` bis `100`

output_format

string

Format des Ausgabebildes. `gif` lehnt zusätzlich `image` ab (GIF-Bearbeitungen sind noch nicht verfügbar), `n` ungleich 1, eine `size` ungleich 512x512 (einschließlich ausgelassen, `auto`, fehlerhaft oder wohlgeformte Größen wie 1024x1024), `stream: true`, `partial_images` über 0 und `output_compression`. Siehe die jeweilige Feldbeschreibung. `gif` wird vollständig abgelehnt, es sei denn, Comfy hat es für diese Umgebung aktiviert. Eine `mask` bei einer GIF-Generierung (ohne `image`) wird entfernt statt abgelehnt; siehe `mask`.Mögliche Werte: `png`, `webp`, `jpeg`, `gif`

partial_images

integer

Nur zusammen mit einem Live-Stream sinnvoll, den diese Oberfläche nicht bedienen kann, genau wie bei OpenAIImageRouterRequest: siehe die Beschreibung dieses Feldes. Werte über 0 werden bei einer GIF-Anfrage abgelehnt, aus demselben Grund wie `stream: true`; 0 wird akzeptiert.Bereich: `0` bis `3`

prompt

string

erforderlich

Eine Textbeschreibung des zu generierenden Bildes oder der an `image` vorzunehmenden Bearbeitung.

quality

string

Die Qualität des generierten oder bearbeiteten Bildes. `xhigh` und `max` sind die beiden Stufen, für die gpt-image-2.5-flare und gpt-image-2.5-sunburst hinzugefügt wurden; `standard` und `hd` sind Schreibweisen aus der DALL-E-Ära, die kein zugelassenes Modell liest.Mögliche Werte: `auto`, `low`, `medium`, `high`, `xhigh`, `max`, `standard`, `hd`

size

string

Größe des Bildes (z. B. 1024x1024, 1536x1024, auto). Eine GIF-Anfrage (siehe `output_format`) lässt nur 512x512 zu und lehnt das Auslassen dieses Feldes, `auto`, einen fehlerhaften Wert und jede andere wohlgeformte Größe (einschließlich 1024x1024) ab: Eine explizite 512x512-Größe sorgt dafür, dass der Preflight-Kostenvoranschlag und die Obergrenze von 64 MiB für das Ergebnis endlich bleiben, bevor eine Frame-Anzahl sie multipliziert.

stream

boolean

Deklariert, damit ein Aufrufer, der es sendet, nicht abgelehnt wird, aber auf dieser Oberfläche wirkungslos, genau wie bei OpenAIImageRouterRequest: siehe die Beschreibung dieses Feldes. `true` wird bei einer GIF-Anfrage abgelehnt (OpenAIs Leitfaden besagt, dass GIF-Ausgabe Streaming nicht unterstützt); `false` wird akzeptiert.

user

string

Eine eindeutige Kennung für die Endbenutzerüberwachung

Generiert aus dem Schema, das Router unter `GET /v2/models/openai/gpt-image-2.6-sunburst/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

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

Ob der Hintergrund des generierten Bildes `opaque` oder `transparent` ist, so wie OpenAI es für diese Generierung aufgelöst hat. Der Request-Parameter hat den Standardwert `auto`, daher erfährt ein Aufrufer, der ihn nicht festgelegt hat, genau hier, welcher Wert erzeugt wurde.

created

integer

Unix-Zeitstempel in Sekunden, zu dem die Generierung abgeschlossen wurde. Es ist das einzige Mitglied, das OpenAI auf einer Bildgenerierungsantwort als REQUIRED deklariert, daher ist es immer vorhanden, wenn OpenAI der Erzeuger ist; eine von fal, minimax, wavespeed oder runware bereitgestellte Antwort auf einer der alt-gestützten IDs lässt es vollständig weg, wie die anderen vier Mitglieder der aufgelösten Parameter. Deklariert als `int64`, weil ein heutiger Epoch-Wert nahe genug an 2^31 liegt, dass ein unformatiertes `integer` in vielen SDK-Generatoren ein 32-Bit-Feld erzeugt.Format: `int64`

output_format

string

Die Kodierung der Bytes in `data[].b64_json`: `png`, `webp` oder `jpeg`. Es ist das Format, das OpenAI tatsächlich kodiert hat, also der `output_format` des Requests, wenn einer gesendet wurde, und `png`, wenn keiner gesendet wurde. Ein Decoder kann sich daher darauf stützen, statt das Format erneut aus dem Request abzuleiten.

quality

string

Die Qualitätsstufe, mit der die Generierung tatsächlich ausgeführt wurde: OpenAI meldet eine von `low`, `medium`, `high`, `xhigh` oder `max`. Es ist die AUFGELÖSTE Stufe, kein Echo des Requests, dessen eigenes `quality` den Standardwert `auto` hat.

size

string

Die Pixelabmessungen, mit denen die Generierung tatsächlich ausgeführt wurde, als `<width>x<height>`. Es ist die AUFGELÖSTE Größe: Das `size` des Requests hat den Standardwert `auto` und erlaubt `auto` ausdrücklich, daher werden die tatsächlich verwendeten Abmessungen nur hier berichtet.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/openai/gpt-image-2-6-sunburst/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/openai/gpt-image-2-6-sunburst/code)

[GPT Image 2.6 Flare](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-2-6-flare/code)[GPT Image 2](https://docs.comfy.org/de/development/comfy-router/models/openai/gpt-image-2/code)
