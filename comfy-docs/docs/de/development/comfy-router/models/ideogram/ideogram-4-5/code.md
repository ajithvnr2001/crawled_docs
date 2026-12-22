---
url: https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-4-5/code/
title: Ideogram 4.5 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:52:02.121262+00:00
---

# Ideogram 4.5 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-4-5/code/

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

# Ideogram 4.5 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie ideogram/ideogram-4-5 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `ideogram/ideogram-4-5`, bereitgestellt über Comfy Router von Ideogram. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `ideogram/ideogram-4-5` **Endpunkt:** `POST https://api.comfy.org/v2/models/ideogram/ideogram-4-5`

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
            "ideogram/ideogram-4-5",
            {
                "prompt": "A poster for a jazz festival, bold typography, warm colours",
                "quality": "low",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("ideogram/ideogram-4-5", {
      prompt: "A poster for a jazz festival, bold typography, warm colours",
      quality: "low",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/ideogram/ideogram-4-5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A poster for a jazz festival, bold typography, warm colours\", \"quality\": \"low\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/ideogram/ideogram-4-5/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "ideogram/ideogram-4-5",
                {
                    "prompt": "A poster for a jazz festival, bold typography, warm colours",
                    "quality": "low",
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
    const handle = await comfy.models.submit("ideogram/ideogram-4-5", {
      prompt: "A poster for a jazz festival, bold typography, warm colours",
      quality: "low",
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
    curl https://api.comfy.org/v2/models/ideogram/ideogram-4-5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A poster for a jazz festival, bold typography, warm colours\", \"quality\": \"low\"}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/ideogram/ideogram-4-5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/ideogram/ideogram-4-5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

context_window

string

Nur Precise Edit; erfordert `image`. Der Bereich des Quellbilds, auf den die Bearbeitung wirkt, sodass ein sehr großes Bild an einer Stelle bearbeitet und in voller Größe zurückgegeben werden kann, während der Rest unverändert bleibt. `none` (der Standardwert) bearbeitet das gesamte Bild. `auto` passt einen Bereich um die `mask` herum an und setzt eine voraus. Andernfalls senden Sie `y_min,x_min,y_max,x_max` als vier nichtnegative ganzzahlige Pixelkanten, wobei `y_max` größer als `y_min` und `x_max` größer als `x_min` sein muss, mit mindestens 256 Pixeln pro Seite, einem Seitenverhältnis zwischen 1:6 und 6:1 und höchstens 4,194,304 Pixeln Fläche. Ein anderer Wert als `none` bei einer Anfrage ohne `image` wird abgelehnt. `context_window` wird nur dort akzeptiert, wo das Kontextfenster-Gate aktiviert ist; andernfalls wird jeder andere Wert als `none` mit 422 abgelehnt.

enable_copyright_detection

boolean

Urheberrechtserkennung nach der Generierung aktivieren.

image

string

Ein Bild, entweder als https-URL, die Router im Auftrag des Aufrufers abruft, oder als `data:image/<format>;base64,<payload>`-URI, der die Bytes inline trägt. Akzeptierte Bildtypen sind png, webp und jpeg, und dieser Satz wird beim Auflösen ERZWUNGEN und nicht dem Anbieter überlassen: Eine svg-, gif-, avif- oder tiff-Datei wird hier abgelehnt, wobei das von Ihnen gesendete Bild benannt wird, statt zu einem Partnerfehler zwei Stationen von der Ursache entfernt zu werden.Die URL-Form ist zu bevorzugen. Ein Base64-Payload wächst auf etwa das 4/3-Fache, und der gesamte Request-Body ist auf 100 MiB begrenzt. Die Inline-Form stößt daher bei etwa einem 75-MB-Quellbild an ihre Grenze; eine URL umgeht das vollständig. Die am Ende dieser Beschreibung genannten Medienobergrenzen pro Bild und pro Anfrage liegen unter der Body-Grenze, sodass Sie bei einem Bild realistischer Größe zuerst diese erreichen.DIE URL MUSS OHNE IHRE ZUGANGSDATEN AUFLÖSBAR SEIN. Router ruft sie serverseitig ab und sendet keine Zugangsdaten des Aufrufers mit der Anfrage, daher ist eine vorab signierte URL (also eine, deren Signatur in der Query-Zeichenfolge steht) die unterstützte Form. Ein authentifizierter Endpunkt wie `/api/assets/{id}/content` antwortet Router mit 401 statt mit dem Bild; fragen Sie diese URL selbst an und übergeben Sie die signierte URL, auf die weitergeleitet wird.DER ABRUF IST AUF EINE BENANNTE MENGE VON HOSTS BESCHRÄNKT und nicht auf das offene Internet, und dieselbe Liste wird sowohl auf jeden Weiterleitungsschritt als auch auf die von Ihnen gesendete URL erneut angewendet. Eine URL auf einem beliebigen anderen Host oder eine, die von der Liste weg weiterleitet, wird daher abgelehnt, bevor ein Anbieter kontaktiert wird. Heute umfasst diese Liste nur die eigene Asset-Bereitstellung von Comfy: eine signierte `storage.googleapis.com`-URL unter einem Comfy-Asset-Bucket, also die Form, auf die `/api/assets/{id}/content` Sie weiterleitet. Ein Partner-CDN oder ein einfacher https-Host steht NICHT auf der Liste.ZWEI ERWEITERUNGEN WERDEN AUSGERROLLT UND SIND HEUTE BEIDE STANDARDMÄSSIG DEAKTIVIERT. Sie werden hinter EINEM Schalter ausgeliefert und gemeinsam aktiviert. Betrachten Sie alles Folgende daher als bevorstehend und nicht als etwas, worauf Sie bereits aufbauen sollten: Fragen Sie nach, bevor Sie sich auf eine der beiden verlassen.Die ERSTE ist der Bucket, in den `POST /customers/storage` Ihren Upload signiert. Bis das Rollout Ihre Umgebung erreicht, wird eine Upload-URL von diesem Endpunkt hier abgelehnt, obwohl der Bucket Comfy gehört und es derselbe Host ist. Daher funktioniert „zu Comfy hochladen und dann die URL übergeben“ noch NICHT, und die Form, die funktioniert, ist die signierte URL, auf die `/api/assets/{id}/content` weiterleitet.Die ZWEITE wird PRO KONTO aktiviert und nicht für alle gleichzeitig, weil der Bucket hinter diesen Hosts Ihnen gehört und nicht uns: Selbst wenn der obige Schalter aktiviert ist, wird ein Konto, für das keine eingehenden Medien von Drittanbietern aktiviert wurden, abgelehnt, und ihm wird genau das gesagt, statt dass ihm gesagt wird, der Host werde nicht unterstützt. Bitten Sie Ihren Comfy-Ansprechpartner, sie für Ihr Konto zu aktivieren. Sie lässt zusätzlich diese Objektspeicher-Hosts von Drittanbietern zu, bei denen der Bucket Ihnen gehört und Router keine Eigentümerschaft darauf erhebt: Cloudflare R2 (`<account>.r2.cloudflarestorage.com`, `pub-<hash>.r2.dev`), Amazon S3 (`s3.amazonaws.com` und `s3.<region>.amazonaws.com`, entweder in der Path-Style-Form oder in der Form mit vorangestelltem `<bucket>.`), Azure Blob Storage (`<account>.blob.core.windows.net`) und Alibaba Cloud OSS (`<bucket>.oss-<region>.aliyuncs.com`, einschließlich des `oss-accelerate`-Endpunkts). Dabei handelt es sich speziell um Objektspeicher-Endpunkte: Ein Allzweck-Endpunkt auf derselben Anbieterdomäne, etwa ein Alibaba Function Compute Trigger, steht nicht auf der Liste und wird abgelehnt.ABGEGLICHEN WIRD DIE HOSTNAMEN-FORM, NICHT DER ANBIETER: Die Nennung eines Anbieters oben bedeutet daher NICHT, dass jede URL, die dieser Anbieter ausstellen kann, akzeptiert wird, und drei knapp danebenliegende Fälle sollten ausdrücklich genannt werden, weil ein Aufrufer mit jedem davon ganz vernünftig ankommen kann. Eine R2-BENUTZERDEFINIERTE DOMÄNE (`cdn.example.com`) wird NICHT akzeptiert: Cloudflare dokumentiert `pub-<hash>.r2.dev` als rate-limitierten Debug-Hostnamen und verweist Produktionsverkehr stattdessen auf eine benutzerdefinierte Domäne. Eine benutzerdefinierte Domäne enthält jedoch nichts in ihrem Hostnamen, das sie als R2 identifiziert, sodass Router sie nicht von einem anderen Host unterscheiden kann und sie ablehnt. Erstellen Sie eine Vorab-Signatur für den Endpunkt `<account>.r2.cloudflarestorage.com` oder verwenden Sie die Form `pub-<hash>.r2.dev`. Der IPv6-Dualstack-Endpunkt von S3 (`s3.dualstack.<region>.amazonaws.com`) wird ebenfalls nicht akzeptiert; verwenden Sie den einfachen regionalen Endpunkt. Ebenso wird die alternative DNS-Zone von Azure Blob (`<account>.z<N>.blob.storage.azure.net`) nicht akzeptiert; verwenden Sie `<account>.blob.core.windows.net`. Die Ablehnung, die Sie zurückbekommen, nennt genau diese Formen, sodass Sie nicht hierherkommen müssen, um sie zu lesen.Die obigen Platzhalter `<account>` und `pub-<hash>` zeigen die Form, mit der Sie normalerweise ankommen; sie sind keine Tiefenbeschränkung. Abgeglichen wird anhand des Domänensuffixes des Objektspeichers, daher wird auch ein tieferer Name unter demselben Namespace (`a.b.pub-<hash>.r2.dev`) akzeptiert. Was dadurch NICHT erweitert wird, ist der Namespace selbst: Der Suffix muss weiterhin einer der aufgeführten sein.Das folgende Beispiel zeigt nur die Form: Ein echter Wert enthält zusätzlich die Signatur-Query-Parameter, die hier absichtlich weggelassen werden, weil ein veröffentlichtes Beispiel für immer in der Spezifikation bleibt und eine echte Signatur sowohl ein preisgegebenes Zugangsdatum als auch ein Link ist, der aufhört zu funktionieren.Jedes Bild ist auf 25 MiB begrenzt und die Bilder einer Anfrage insgesamt auf 64 MiB. Es gibt zwei Ausnahmen. Bei ideogram/ideogram-4-5 Precise Edit (einem Aufruf, der `image` sendet), bei dem `context_window` verfügbar ist, darf jedes Bild bis zu 50 MB (50,000,000 Bytes) und 67,108,864 Pixel groß sein, und die Bilder einer Anfrage insgesamt bis zu 128 MiB. Bei einem OpenAI gpt-image Edit dürfen jedes Bild, jede Maskierung oder jedes Markup bis zu 50 MB (50,000,000 Bytes) groß sein, und die Bilder einer Anfrage insgesamt bis zu 170 MiB; dieses Gesamtlimit hängt vom Speicherbudget der Bereitstellung ab, und die Ablehnung nennt die Grenze, die angewendet wurde.

images

string[]

Optionale Quellbilder für den Generieren-Vorgang. Das erste ist die primäre Quelle, die übrigen sind Referenzen. Bis zu fünf, oder vier mit einer Maskierung.

magic_prompt

string

Nur generieren. Prompt-Umschreibung für Text zu Bild. Unterstützte Werte sind auto, on und off. Standardwert ist auto.

mask

string

Ein Bild, entweder als https-URL, die Router im Auftrag des Aufrufers abruft, oder als `data:image/<format>;base64,<payload>`-URI, der die Bytes inline trägt. Akzeptierte Bildtypen sind png, webp und jpeg, und dieser Satz wird beim Auflösen ERZWUNGEN und nicht dem Anbieter überlassen: Eine svg-, gif-, avif- oder tiff-Datei wird hier abgelehnt, wobei das von Ihnen gesendete Bild benannt wird, statt zu einem Partnerfehler zwei Stationen von der Ursache entfernt zu werden.Die URL-Form ist zu bevorzugen. Ein Base64-Payload wächst auf etwa das 4/3-Fache, und der gesamte Request-Body ist auf 100 MiB begrenzt. Die Inline-Form stößt daher bei etwa einem 75-MB-Quellbild an ihre Grenze; eine URL umgeht das vollständig. Die am Ende dieser Beschreibung genannten Medienobergrenzen pro Bild und pro Anfrage liegen unter der Body-Grenze, sodass Sie bei einem Bild realistischer Größe zuerst diese erreichen.DIE URL MUSS OHNE IHRE ZUGANGSDATEN AUFLÖSBAR SEIN. Router ruft sie serverseitig ab und sendet keine Zugangsdaten des Aufrufers mit der Anfrage, daher ist eine vorab signierte URL (also eine, deren Signatur in der Query-Zeichenfolge steht) die unterstützte Form. Ein authentifizierter Endpunkt wie `/api/assets/{id}/content` antwortet Router mit 401 statt mit dem Bild; fragen Sie diese URL selbst an und übergeben Sie die signierte URL, auf die weitergeleitet wird.DER ABRUF IST AUF EINE BENANNTE MENGE VON HOSTS BESCHRÄNKT und nicht auf das offene Internet, und dieselbe Liste wird sowohl auf jeden Weiterleitungsschritt als auch auf die von Ihnen gesendete URL erneut angewendet. Eine URL auf einem beliebigen anderen Host oder eine, die von der Liste weg weiterleitet, wird daher abgelehnt, bevor ein Anbieter kontaktiert wird. Heute umfasst diese Liste nur die eigene Asset-Bereitstellung von Comfy: eine signierte `storage.googleapis.com`-URL unter einem Comfy-Asset-Bucket, also die Form, auf die `/api/assets/{id}/content` Sie weiterleitet. Ein Partner-CDN oder ein einfacher https-Host steht NICHT auf der Liste.ZWEI ERWEITERUNGEN WERDEN AUSGERROLLT UND SIND HEUTE BEIDE STANDARDMÄSSIG DEAKTIVIERT. Sie werden hinter EINEM Schalter ausgeliefert und gemeinsam aktiviert. Betrachten Sie alles Folgende daher als bevorstehend und nicht als etwas, worauf Sie bereits aufbauen sollten: Fragen Sie nach, bevor Sie sich auf eine der beiden verlassen.Die ERSTE ist der Bucket, in den `POST /customers/storage` Ihren Upload signiert. Bis das Rollout Ihre Umgebung erreicht, wird eine Upload-URL von diesem Endpunkt hier abgelehnt, obwohl der Bucket Comfy gehört und es derselbe Host ist. Daher funktioniert „zu Comfy hochladen und dann die URL übergeben“ noch NICHT, und die Form, die funktioniert, ist die signierte URL, auf die `/api/assets/{id}/content` weiterleitet.Die ZWEITE wird PRO KONTO aktiviert und nicht für alle gleichzeitig, weil der Bucket hinter diesen Hosts Ihnen gehört und nicht uns: Selbst wenn der obige Schalter aktiviert ist, wird ein Konto, für das keine eingehenden Medien von Drittanbietern aktiviert wurden, abgelehnt, und ihm wird genau das gesagt, statt dass ihm gesagt wird, der Host werde nicht unterstützt. Bitten Sie Ihren Comfy-Ansprechpartner, sie für Ihr Konto zu aktivieren. Sie lässt zusätzlich diese Objektspeicher-Hosts von Drittanbietern zu, bei denen der Bucket Ihnen gehört und Router keine Eigentümerschaft darauf erhebt: Cloudflare R2 (`<account>.r2.cloudflarestorage.com`, `pub-<hash>.r2.dev`), Amazon S3 (`s3.amazonaws.com` und `s3.<region>.amazonaws.com`, entweder in der Path-Style-Form oder in der Form mit vorangestelltem `<bucket>.`), Azure Blob Storage (`<account>.blob.core.windows.net`) und Alibaba Cloud OSS (`<bucket>.oss-<region>.aliyuncs.com`, einschließlich des `oss-accelerate`-Endpunkts). Dabei handelt es sich speziell um Objektspeicher-Endpunkte: Ein Allzweck-Endpunkt auf derselben Anbieterdomäne, etwa ein Alibaba Function Compute Trigger, steht nicht auf der Liste und wird abgelehnt.ABGEGLICHEN WIRD DIE HOSTNAMEN-FORM, NICHT DER ANBIETER: Die Nennung eines Anbieters oben bedeutet daher NICHT, dass jede URL, die dieser Anbieter ausstellen kann, akzeptiert wird, und drei knapp danebenliegende Fälle sollten ausdrücklich genannt werden, weil ein Aufrufer mit jedem davon ganz vernünftig ankommen kann. Eine R2-BENUTZERDEFINIERTE DOMÄNE (`cdn.example.com`) wird NICHT akzeptiert: Cloudflare dokumentiert `pub-<hash>.r2.dev` als rate-limitierten Debug-Hostnamen und verweist Produktionsverkehr stattdessen auf eine benutzerdefinierte Domäne. Eine benutzerdefinierte Domäne enthält jedoch nichts in ihrem Hostnamen, das sie als R2 identifiziert, sodass Router sie nicht von einem anderen Host unterscheiden kann und sie ablehnt. Erstellen Sie eine Vorab-Signatur für den Endpunkt `<account>.r2.cloudflarestorage.com` oder verwenden Sie die Form `pub-<hash>.r2.dev`. Der IPv6-Dualstack-Endpunkt von S3 (`s3.dualstack.<region>.amazonaws.com`) wird ebenfalls nicht akzeptiert; verwenden Sie den einfachen regionalen Endpunkt. Ebenso wird die alternative DNS-Zone von Azure Blob (`<account>.z<N>.blob.storage.azure.net`) nicht akzeptiert; verwenden Sie `<account>.blob.core.windows.net`. Die Ablehnung, die Sie zurückbekommen, nennt genau diese Formen, sodass Sie nicht hierherkommen müssen, um sie zu lesen.Die obigen Platzhalter `<account>` und `pub-<hash>` zeigen die Form, mit der Sie normalerweise ankommen; sie sind keine Tiefenbeschränkung. Abgeglichen wird anhand des Domänensuffixes des Objektspeichers, daher wird auch ein tieferer Name unter demselben Namespace (`a.b.pub-<hash>.r2.dev`) akzeptiert. Was dadurch NICHT erweitert wird, ist der Namespace selbst: Der Suffix muss weiterhin einer der aufgeführten sein.Das folgende Beispiel zeigt nur die Form: Ein echter Wert enthält zusätzlich die Signatur-Query-Parameter, die hier absichtlich weggelassen werden, weil ein veröffentlichtes Beispiel für immer in der Spezifikation bleibt und eine echte Signatur sowohl ein preisgegebenes Zugangsdatum als auch ein Link ist, der aufhört zu funktionieren.Jedes Bild ist auf 25 MiB begrenzt und die Bilder einer Anfrage insgesamt auf 64 MiB. Es gibt zwei Ausnahmen. Bei ideogram/ideogram-4-5 Precise Edit (einem Aufruf, der `image` sendet), bei dem `context_window` verfügbar ist, darf jedes Bild bis zu 50 MB (50,000,000 Bytes) und 67,108,864 Pixel groß sein, und die Bilder einer Anfrage insgesamt bis zu 128 MiB. Bei einem OpenAI gpt-image Edit dürfen jedes Bild, jede Maskierung oder jedes Markup bis zu 50 MB (50,000,000 Bytes) groß sein, und die Bilder einer Anfrage insgesamt bis zu 170 MiB; dieses Gesamtlimit hängt vom Speicherbudget der Bereitstellung ab, und die Ablehnung nennt die Grenze, die angewendet wurde.

num_images

integer

Standard:"1"

Anzahl der zurückzugebenden Bilder. Jedes Bild wird abgerechnet.Bereich: `1` bis `8`

prompt

string

erforderlich

Die Anweisung oder Beschreibung für das Bild, 1 bis 10,000 Zeichen.

quality

string

Qualitätsstufe, die den Abrechnungstarif festlegt. Mit Quellbildern: very_low, low, medium oder high (Standard: medium). Ohne Quellbilder: low, medium oder high (Standard: high); very_low wird bei einer Text-zu-Bild-Anfrage abgelehnt. Bei high wird eine Anfrage mit Quellbildern zum höheren Bearbeitungspreis abgerechnet.Mögliche Werte: `very_low`, `low`, `medium`, `high`

reference_images

string[]

Optionale Referenzbilder für Precise Edit; erfordert `image`. Bis zu vier oder drei mit einer Maskierung.

seed

integer

Seed für reproduzierbare Ergebnisse.Bereich: `0` bis `2147483647`

size

string

Nur generieren. Ausgabegröße. `auto` (Standard), `source` (erfordert Bilder) oder `WIDTHxHEIGHT`. Lassen Sie es weg, wenn Sie eine Maskierung senden; eine Anfrage, die beides festlegt, wird abgelehnt.

Generiert aus dem Schema, das Router unter `GET /v2/models/ideogram/ideogram-4-5/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

data

object[]

Die generierten Bilder.

data[].is_image_safe

boolean

Gibt an, ob das Bild als sicher eingestuft wird. Verwenden Sie nur Bilder, bei denen dieser Wert wahr ist.

data[].prompt

string

Der Prompt, der zum Generieren dieses Bildes verwendet wurde.

data[].resolution

string

Die Auflösung des generierten Bildes.

data[].seed

integer

Der Seed, der für dieses Bild verwendet wurde.

data[].url

string

URL zum generierten Bild.

generation_id

string

Die Kennung der Generierung.

seed

integer

Der für die Generierung verwendete Seed.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "A poster for a jazz festival, bold typography, warm colours",
      "quality": "low"
    }
    

### Ausgaben
    
    
    {
      "data": [
        {
          "is_image_safe": true,
          "prompt": "A poster for a jazz festival, bold typography, warm colours",
          "resolution": "2048x2048",
          "seed": 918273645,
          "url": "https://example.invalid/ideogram/ideogram-4-5/generated.png"
        }
      ],
      "generation_id": "gen_0123456789",
      "seed": 918273645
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/ideogram/ideogram-4-5/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/ideogram/ideogram-4-5/code)

[Higgsfield Kling 3 Pro](https://docs.comfy.org/de/development/comfy-router/models/higgsfield/higgsfield-kling-3-pro/code)[Ideogram 4.6](https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-4-6/code)
