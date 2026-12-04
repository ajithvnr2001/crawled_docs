---
url: https://docs.comfy.org/de/development/comfy-router/models/xai/grok-imagine-image-quality/code/
title: Grok Imagine Image Quality mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:26.688313+00:00
---

# Grok Imagine Image Quality mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/xai/grok-imagine-image-quality/code/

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



xAI

# Grok Imagine Image Quality mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie xai/grok-imagine-image-quality über Comfy Router auf: Endpoint, Anfrageform und die zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `xai/grok-imagine-image-quality`, bereitgestellt von Comfy Router aus xAI. **Eingabe:** Bild, Text · **Ausgabe:** Bild

xAI hat `grok-imagine-image-quality` am 2. November 2026 eingestellt. Anfragen werden jetzt von `grok-imagine-image-2.0` mit niedriger Qualität bedient. Siehe [Migrationshinweis von xAI](https://docs.x.ai/developers/migration/imagine-image-quality-nov-2).

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `xai/grok-imagine-image-quality` **Endpunkt:** `POST https://api.comfy.org/v2/models/xai/grok-imagine-image-quality`

  * Auf das Ergebnis warten

  * Einreihen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "xai/grok-imagine-image-quality",
            {
                "n": 1,
                "prompt": "A single red maple leaf on a plain white background.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("xai/grok-imagine-image-quality", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/xai/grok-imagine-image-quality \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/xai/grok-imagine-image-quality/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) führt durch Status, Abbruch und Abruf.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "xai/grok-imagine-image-quality",
                {
                    "n": 1,
                    "prompt": "A single red maple leaf on a plain white background.",
                },
            )
            print("request_id:", handle.request_id)  # mit der Model ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("xai/grok-imagine-image-quality", {
      n: 1,
      prompt: "A single red maple leaf on a plain white background.",
    });
    console.log("requestId:", handle.requestId); // mit der Model ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/xai/grok-imagine-image-quality/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A single red maple leaf on a plain white background.\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/xai/grok-imagine-image-quality/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/xai/grok-imagine-image-quality/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"auto\""

Seitenverhältnis des generierten Bildes. Standardmäßig auto, um automatisch das beste Verhältnis für den Prompt auszuwählen.Mögliche Werte: `1:1`, `3:4`, `4:3`, `9:16`, `16:9`, `2:3`, `3:2`, `9:19.5`, `19.5:9`, `9:20`, `20:9`, `1:2`, `2:1`, `auto`

model

string

Standard:"\"grok-imagine-image\""

Zu verwendendes Modell. Unterstützt: grok-imagine-image (Standard), grok-imagine-image-pro, grok-imagine-image-quality, grok-imagine-image-2.0. Veraltete -beta-IDs werden als Alias auf ihr GA-Modell abgebildet.

n

integer

Standard:"1"

Anzahl der zu generierenden BilderBereich: `1` bis `10`

prompt

string

erforderlich

Prompt für die Bilderzeugung

quality

string

Qualität des Ausgabebildes. Bei grok-imagine-image-2.0 wählt dies die Preisstufe: low, medium oder auto (xAIs Standard, wenn das Feld weggelassen wird; auto liefert low für die Generierung und medium für Bearbeitungen). Andere Modelle ignorieren dies.Mögliche Werte: `low`, `medium`, `high`, `auto`

resolution

string

Standard:"\"1k\""

Auflösung des generierten Bildes. Standardmäßig 1k.Mögliche Werte: `1k`, `2k`

response_format

string

Standard:"\"url\""

Antwortformat, in dem das Bild zurückgegeben wird. Kann url oder b64_json sein. Comfy biegt dies bei der ausgehenden Anfrage auf `url` um, und zwar sowohl beim Comfy-Router-Dispatch (`POST /v2/models/xai/{model}`) als auch auf dieser `/proxy/`-Route, weil Bildresultate in beiden Fällen als re-gehostete URLs ausgeliefert werden. Ein Wert INNERHALB des Enums wird daher akzeptiert und ignoriert: Senden Sie `url` oder `b64_json` oder lassen Sie das Feld weg, und die Antwort ist dieselbe. Ein Wert AUSSERHALB des Enums, ausgenommen die UNSET-Schreibweisen, die die jeweilige Oberfläche erkennt (siehe unten), wird auf BEIDEN Oberflächen ABGELEHNT statt umgebogen, und nur die Form der Ablehnung unterscheidet sich: Diese `/proxy/`-Route antwortet beim Eintritt mit `400`, und der `POST /v2/models/xai/{model}`-Router-Dispatch antwortet mit dem feldbezogenen `422`, das er dem hier veröffentlichten Enum schuldet, bevor irgendein Partner-Aufruf erfolgt. Die beiden Oberflächen unterscheiden sich darin, was als UNSET gilt. Auf dieser `/proxy/`-Route bedeuten ein weggelassenes Feld, ein explizites `null` und `""` alle unset und werden wie jeder akzeptierte Wert umgesetzt. Der Router-Dispatch setzt das Enum exakt wie veröffentlicht durch, daher sind `null` und `""` dort wie jedes andere Nicht-Mitglied: LASSEN Sie das Feld weg, um es auf dieser Oberfläche unset zu lassen.Mögliche Werte: `url`, `b64_json`

size

string

Größe des Bildes (nicht unterstützt)

style

string

Stil des Bildes (nicht unterstützt)

user

string

Eine eindeutige Kennung für Ihren Endbenutzer, die xAI dabei helfen kann, Missbrauch zu überwachen und zu erkennen

image

object

Eingabebild-Objekt für xAI-Endpunkte

image.type

string

Typ der BildeingabeMögliche Werte: `image_url`

image.url

string

erforderlich

URL des Eingabebildes (öffentliche URL oder base64-kodierte Data-URI)

images

object[]

Liste der Eingabebilder für Bearbeitung mit mehreren Referenzen. Schließt sich gegenseitig mit image aus. Wenn mehrere Bilder angegeben werden, referenzieren Sie sie im Prompt als <IMAGE_0>, <IMAGE_1> usw.

images[].type

string

Typ der BildeingabeMögliche Werte: `image_url`

images[].url

string

erforderlich

URL des Eingabebildes (öffentliche URL oder base64-kodierte Data-URI)

mask

object

Eingabebild-Objekt für xAI-Endpunkte

mask.type

string

Typ der BildeingabeMögliche Werte: `image_url`

mask.url

string

erforderlich

URL des Eingabebildes (öffentliche URL oder base64-kodierte Data-URI)

Generiert aus dem Schema, das der Router unter `GET /v2/models/xai/grok-imagine-image-quality/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

block_reason

string

Wenn die Anfrage durch die Eingabemoderation blockiert wurde, enthält dies den Grund der Blockierung

data

object[]

Eine Liste generierter Bildobjekte

data[].b64_json

string

Eine base64-kodierte String-Repräsentation des generierten Bildes in JPEG-Kodierung (wenn response_format b64_json ist)

data[].mime_type

string

Der MIME-Typ des generierten Bildes (z. B. image/png, image/jpeg, image/webp).

data[].url

string

Eine URL zum generierten Bild (wenn response_format url ist)

usage

object

Nutzungsinformationen für die Bilderzeugungsanfrage

usage.cost_in_usd_ticks

integer

Genaue Kosten dieser Anfrage in USD-Ticks (10.000.000.000 Ticks = 1 USD)

## Beispiele

### Eingaben
    
    
    {
      "n": 1,
      "prompt": "A single red maple leaf on a plain white background."
    }
    

### Ausgaben
    
    
    {
      "data": [
        {
          "mime_type": "image/jpeg",
          "url": "https://example.invalid/xai/grok-imagine-image/generated.jpg"
        },
        {
          "mime_type": "image/jpeg",
          "url": "https://example.invalid/xai/grok-imagine-image/generated-2.jpg"
        }
      ],
      "usage": {
        "cost_in_usd_ticks": 200000000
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/xai/grok-imagine-image-quality/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/xai/grok-imagine-image-quality/code)

[Grok Imagine Image Pro](https://docs.comfy.org/de/development/comfy-router/models/xai/grok-imagine-image-pro/code)[Grok Imagine Image](https://docs.comfy.org/de/development/comfy-router/models/xai/grok-imagine-image/code)
