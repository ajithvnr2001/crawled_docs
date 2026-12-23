---
url: https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-4-6-layerize/code/
title: Ideogram 4.6 Layerize mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-23T14:43:28.076364+00:00
---

# Ideogram 4.6 Layerize mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-4-6-layerize/code/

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



Ideogram

# Ideogram 4.6 Layerize mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie ideogram/ideogram-4-6-layerize über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `ideogram/ideogram-4-6-layerize`, bereitgestellt über Comfy Router von Ideogram. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `ideogram/ideogram-4-6-layerize` **Endpunkt:** `POST https://api.comfy.org/v2/models/ideogram/ideogram-4-6-layerize`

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
            "ideogram/ideogram-4-6-layerize",
            {
                "image": "https://example.invalid/ideogram/ideogram-4-6-layerize/poster.png",
                "prompt": "Separate the headline, the product and the background",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("ideogram/ideogram-4-6-layerize", {
      image: "https://example.invalid/ideogram/ideogram-4-6-layerize/poster.png",
      prompt: "Separate the headline, the product and the background",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/ideogram/ideogram-4-6-layerize \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://example.invalid/ideogram/ideogram-4-6-layerize/poster.png\", \"prompt\": \"Separate the headline, the product and the background\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/ideogram/ideogram-4-6-layerize/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "ideogram/ideogram-4-6-layerize",
                {
                    "image": "https://example.invalid/ideogram/ideogram-4-6-layerize/poster.png",
                    "prompt": "Separate the headline, the product and the background",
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
    const handle = await comfy.models.submit("ideogram/ideogram-4-6-layerize", {
      image: "https://example.invalid/ideogram/ideogram-4-6-layerize/poster.png",
      prompt: "Separate the headline, the product and the background",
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
    curl https://api.comfy.org/v2/models/ideogram/ideogram-4-6-layerize/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image\": \"https://example.invalid/ideogram/ideogram-4-6-layerize/poster.png\", \"prompt\": \"Separate the headline, the product and the background\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ideogram/ideogram-4-6-layerize/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/ideogram/ideogram-4-6-layerize/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

image

string

erforderlich

Ein Bild, entweder als https-URL, die Router im Auftrag des Aufrufers abruft, oder als `data:image/<format>;base64,<payload>`-URI, der die Bytes inline trägt. Akzeptierte Bildtypen sind png, webp und jpeg, und dieser Satz wird beim Auflösen ERZWUNGEN und nicht dem Anbieter überlassen: Eine svg-, gif-, avif- oder tiff-Datei wird hier abgelehnt, wobei das von Ihnen gesendete Bild benannt wird, statt zu einem Partnerfehler zwei Stationen von der Ursache entfernt zu werden.Die URL-Form ist zu bevorzugen. Ein Base64-Payload wächst auf etwa das 4/3-Fache, und der gesamte Request-Body ist auf 100 MiB begrenzt. Die Inline-Form stößt daher bei etwa einem 75-MB-Quellbild an ihre Grenze; eine URL umgeht das vollständig. Die am Ende dieser Beschreibung genannten Medienobergrenzen pro Bild und pro Anfrage liegen unter der Body-Grenze, sodass Sie bei einem Bild realistischer Größe zuerst diese erreichen.DIE URL MUSS OHNE IHRE ZUGANGSDATEN AUFLÖSBAR SEIN. Router ruft sie serverseitig ab und sendet keine Zugangsdaten des Aufrufers mit der Anfrage, daher ist eine vorab signierte URL (also eine, deren Signatur in der Query-Zeichenfolge steht) die unterstützte Form. Ein authentifizierter Endpunkt wie `/api/assets/{id}/content` antwortet Router mit 401 statt mit dem Bild; fragen Sie diese URL selbst an und übergeben Sie die signierte URL, auf die weitergeleitet wird.STABILE COMFY-CLOUD-ASSET-LINKS. Wenn `router_media_cloud_asset_refs_enabled` aktiviert ist, akzeptiert Router auch `https://cloud.comfy.org/api/assets/{id}/content` (sowie die Ingest-Hosts der Staging- und Testumgebung) und löst diese URL serverseitig mit den eigenen Zugangsdaten des Aufrufers in eine neue signierte Weiterleitung auf. Das Flag ist standardmäßig deaktiviert; solange es deaktiviert ist, gilt ausschließlich der vorstehende Absatz.DER ABRUF IST AUF EINE BENANNTE MENGE VON HOSTS BESCHRÄNKT und nicht auf das offene Internet, und dieselbe Liste wird sowohl auf jeden Weiterleitungsschritt als auch auf die von Ihnen gesendete URL erneut angewendet. Eine URL auf einem beliebigen anderen Host oder eine, die von der Liste weg weiterleitet, wird daher abgelehnt, bevor ein Anbieter kontaktiert wird. Heute umfasst diese Liste nur die eigene Asset-Bereitstellung von Comfy: eine signierte `storage.googleapis.com`-URL unter einem Comfy-Asset-Bucket, also die Form, auf die `/api/assets/{id}/content` Sie weiterleitet. Ein Partner-CDN oder ein einfacher https-Host steht NICHT auf der Liste.ZWEI ERWEITERUNGEN WERDEN AUSGERROLLT UND SIND HEUTE BEIDE STANDARDMÄSSIG DEAKTIVIERT. Sie werden hinter EINEM Schalter ausgeliefert und gemeinsam aktiviert. Betrachten Sie alles Folgende daher als bevorstehend und nicht als etwas, worauf Sie bereits aufbauen sollten: Fragen Sie nach, bevor Sie sich auf eine der beiden verlassen.Die ERSTE ist der Bucket, in den `POST /customers/storage` Ihren Upload signiert. Bis das Rollout Ihre Umgebung erreicht, wird eine Upload-URL von diesem Endpunkt hier abgelehnt, obwohl der Bucket Comfy gehört und es derselbe Host ist. Daher funktioniert „zu Comfy hochladen und dann die URL übergeben“ noch NICHT, und die Form, die funktioniert, ist die signierte URL, auf die `/api/assets/{id}/content` weiterleitet.Die ZWEITE wird PRO KONTO aktiviert und nicht für alle gleichzeitig, weil der Bucket hinter diesen Hosts Ihnen gehört und nicht uns: Selbst wenn der obige Schalter aktiviert ist, wird ein Konto, für das keine eingehenden Medien von Drittanbietern aktiviert wurden, abgelehnt, und ihm wird genau das gesagt, statt dass ihm gesagt wird, der Host werde nicht unterstützt. Bitten Sie Ihren Comfy-Ansprechpartner, sie für Ihr Konto zu aktivieren. Sie lässt zusätzlich diese Objektspeicher-Hosts von Drittanbietern zu, bei denen der Bucket Ihnen gehört und Router keine Eigentümerschaft darauf erhebt: Cloudflare R2 (`<account>.r2.cloudflarestorage.com`, `pub-<hash>.r2.dev`), Amazon S3 (`s3.amazonaws.com` und `s3.<region>.amazonaws.com`, entweder in der Path-Style-Form oder in der Form mit vorangestelltem `<bucket>.`), Azure Blob Storage (`<account>.blob.core.windows.net`) und Alibaba Cloud OSS (`<bucket>.oss-<region>.aliyuncs.com`, einschließlich des `oss-accelerate`-Endpunkts). Dabei handelt es sich speziell um Objektspeicher-Endpunkte: Ein Allzweck-Endpunkt auf derselben Anbieterdomäne, etwa ein Alibaba Function Compute Trigger, steht nicht auf der Liste und wird abgelehnt.ABGEGLICHEN WIRD DIE HOSTNAMEN-FORM, NICHT DER ANBIETER: Die Nennung eines Anbieters oben bedeutet daher NICHT, dass jede URL, die dieser Anbieter ausstellen kann, akzeptiert wird, und drei knapp danebenliegende Fälle sollten ausdrücklich genannt werden, weil ein Aufrufer mit jedem davon ganz vernünftig ankommen kann. Eine R2-BENUTZERDEFINIERTE DOMÄNE (`cdn.example.com`) wird NICHT akzeptiert: Cloudflare dokumentiert `pub-<hash>.r2.dev` als rate-limitierten Debug-Hostnamen und verweist Produktionsverkehr stattdessen auf eine benutzerdefinierte Domäne. Eine benutzerdefinierte Domäne enthält jedoch nichts in ihrem Hostnamen, das sie als R2 identifiziert, sodass Router sie nicht von einem anderen Host unterscheiden kann und sie ablehnt. Erstellen Sie eine Vorab-Signatur für den Endpunkt `<account>.r2.cloudflarestorage.com` oder verwenden Sie die Form `pub-<hash>.r2.dev`. Der IPv6-Dualstack-Endpunkt von S3 (`s3.dualstack.<region>.amazonaws.com`) wird ebenfalls nicht akzeptiert; verwenden Sie den einfachen regionalen Endpunkt. Ebenso wird die alternative DNS-Zone von Azure Blob (`<account>.z<N>.blob.storage.azure.net`) nicht akzeptiert; verwenden Sie `<account>.blob.core.windows.net`. Die Ablehnung, die Sie zurückbekommen, nennt genau diese Formen, sodass Sie nicht hierherkommen müssen, um sie zu lesen.Die obigen Platzhalter `<account>` und `pub-<hash>` zeigen die Form, mit der Sie normalerweise ankommen; sie sind keine Tiefenbeschränkung. Abgeglichen wird anhand des Domänensuffixes des Objektspeichers, daher wird auch ein tieferer Name unter demselben Namespace (`a.b.pub-<hash>.r2.dev`) akzeptiert. Was dadurch NICHT erweitert wird, ist der Namespace selbst: Der Suffix muss weiterhin einer der aufgeführten sein.Das folgende Beispiel zeigt nur die Form: Ein echter Wert enthält zusätzlich die Signatur-Query-Parameter, die hier absichtlich weggelassen werden, weil ein veröffentlichtes Beispiel für immer in der Spezifikation bleibt und eine echte Signatur sowohl ein preisgegebenes Zugangsdatum als auch ein Link ist, der aufhört zu funktionieren.Jedes Bild ist auf 25 MiB begrenzt und die Bilder einer Anfrage insgesamt auf 64 MiB. Es gibt zwei Ausnahmen. Bei ideogram/ideogram-4-5 Precise Edit (einem Aufruf, der `image` sendet), bei dem `context_window` verfügbar ist, darf jedes Bild bis zu 50 MB (50,000,000 Bytes) und 67,108,864 Pixel groß sein, und die Bilder einer Anfrage insgesamt bis zu 128 MiB. Bei einem OpenAI gpt-image Edit dürfen jedes Bild, jede Maskierung oder jedes Markup bis zu 50 MB (50,000,000 Bytes) groß sein, und die Bilder einer Anfrage insgesamt bis zu 170 MiB; dieses Gesamtlimit hängt vom Speicherbudget der Bereitstellung ab, und die Ablehnung nennt die Grenze, die angewendet wurde.

prompt

string

Optionale Beschreibung dessen, was getrennt werden soll, bis zu 2.048 Zeichen. Lassen Sie sie weg, um die Auswahl automatisch treffen zu lassen.

resolution_tier

string

Ausgabeauflösung. Der Standardwert ist auto. Der Preis ist bei 1K und 2K gleich.Mögliche Werte: `1k`, `2k`, `auto`

Generiert aus dem Schema, das Router unter `GET /v2/models/ideogram/ideogram-4-6-layerize/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created

string

data

object[]

Das Ergebnis mit Ebenen.

data[].asset_identifier

object

Eine Ideogram-Asset-Referenz.

data[].asset_identifier.asset_id

string

Die Kennung des Assets.

data[].asset_identifier.asset_type

string

Die Art des Assets, zum Beispiel UPLOAD oder RESPONSE.

data[].document

object

Das Dokument mit Ebenen. Zeichnen Sie die Ebenen in der Reihenfolge des Arrays, vom Hintergrund zum Vordergrund. Die erste Ebene ist der Hintergrund.

data[].document.canvas

object

Die Größe des Dokuments mit Ebenen, in Pixeln.

data[].document.canvas.height

integer

data[].document.canvas.width

integer

data[].document.layers

object[]

Eine Ebene des Dokuments mit Ebenen.

data[].document.layers[].box

object

Die Position und Größe einer Ebene auf dem Canvas, in Pixeln.

data[].document.layers[].box.height

number

data[].document.layers[].box.width

number

data[].document.layers[].box.x

number

data[].document.layers[].box.y

number

data[].document.layers[].id

string

Die Kennung der Ebene, zum Beispiel image-0.

data[].document.layers[].image

object

Das PNG für eine Ebene.

data[].document.layers[].image.asset_identifier

object

Eine Ideogram-Asset-Referenz.

data[].document.layers[].image.url

string

Temporäre URL zum PNG der Ebene. Laden Sie es herunter, bevor der Link abläuft.

data[].document.layers[].rotation

number

Die Drehung der Ebene in Grad.

data[].document.layers[].type

string

Die Art der Ebene, zum Beispiel image.

data[].document.schema_version

integer

data[].is_image_safe

boolean

Gibt an, ob das Ergebnis als sicher gilt.

data[].layered_asset_id

string

data[].layerize_id

string

data[].object_type

string

data[].seed

integer

failure_reason

string

Der Grund, warum die Generierung fehlgeschlagen ist, wenn der Status failed ist.

generation_id

string

Die Kennung der Generierung.

response_type

string

status

string

Der Status der Generierung, zum Beispiel completed oder failed.

usage_cost_usd_micros

integer

Der Listenpreis von Ideogram für diesen Aufruf, in Millionstel US-Dollar.Format: `int64`

## Beispiele

### Eingaben
    
    
    {
      "image": "https://example.invalid/ideogram/ideogram-4-6-layerize/poster.png",
      "prompt": "Separate the headline, the product and the background"
    }
    

### Ausgaben
    
    
    {
      "data": [
        {
          "document": {
            "canvas": {
              "height": 2048,
              "width": 2048
            },
            "layers": [
              {
                "box": {
                  "height": 2048,
                  "width": 2048,
                  "x": 0,
                  "y": 0
                },
                "id": "image-0",
                "image": {
                  "url": "https://example.invalid/ideogram/ideogram-4-6-layerize/background.png"
                },
                "rotation": 0,
                "type": "image"
              },
              {
                "box": {
                  "height": 1536,
                  "width": 1024,
                  "x": 512,
                  "y": 256
                },
                "id": "image-1",
                "image": {
                  "url": "https://example.invalid/ideogram/ideogram-4-6-layerize/subject.png"
                },
                "rotation": 0,
                "type": "image"
              }
            ],
            "schema_version": 1
          },
          "is_image_safe": true,
          "object_type": "layerized_design.generation",
          "seed": 42
        }
      ],
      "generation_id": "gen_0123456789",
      "status": "completed",
      "usage_cost_usd_micros": 70000
    }
    

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 22. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/ideogram/ideogram-4-6-layerize/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/ideogram/ideogram-4-6-layerize/code)

[Ideogram 4.5](https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-4-5/code)[Ideogram 4.6](https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-4-6/code)
