---
url: https://docs.comfy.org/de/development/comfy-router/models/fal/recast-pro/code/
title: Recast Pro mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:29.089458+00:00
---

# Recast Pro mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/fal/recast-pro/code/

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



fal

# Recast Pro mit Comfy Router verwenden

Seite kopierenSeite kopieren

fal/recast-pro über Comfy Router aufrufen: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `fal/recast-pro`, bereitgestellt von Comfy Router über fal. **Eingabe:** Video, Bild, Text · **Ausgabe:** Video + Audio

Dieses Modell kann nur über die Warteschlange verwendet werden. Senden Sie die Anfrage an `POST https://api.comfy.org/v2/models/fal/recast-pro/requests` und fragen Sie das Ergebnis ab, wie die Snippets unten es tun. Die synchrone Route (`POST /v2/models/fal/recast-pro`) antwortet mit `403` / `not_enabled`. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und das Abrufen der Ergebnisse.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `fal/recast-pro` **Endpunkt:** `POST https://api.comfy.org/v2/models/fal/recast-pro/requests` Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder einem anderen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "fal/recast-pro",
                {
                    "prompt": "Replace the person with @Image1.",
                    "reference_image_urls": ["https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"],
                    "resolution": "480p",
                    "video_url": "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4",
                },
            )
            print("request_id:", handle.request_id)  # Zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Nutzlast des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const handle = await comfy.models.submit("fal/recast-pro", {
      prompt: "Replace the person with @Image1.",
      reference_image_urls: ["https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"],
      resolution: "480p",
      video_url: "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4",
    });
    console.log("requestId:", handle.requestId); // Zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/fal/recast-pro/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Replace the person with @Image1.\", \"reference_image_urls\": [\"https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg\"], \"resolution\": \"480p\", \"video_url\": \"https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/fal/recast-pro/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/fal/recast-pro/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

enable_safety_checker

boolean

Standard:"true"

Schaltet den Safety Checker von fal ein oder aus.

keep_original_outfit

boolean

Standard:"false"

Ein: Die neuen Personen tragen immer die Kleidung der Personen, die sie ersetzen, und nur Gesicht und Haare stammen aus den Fotos. Aus: Der Prompt entscheidet.

prompt

string

Optional. Wer zu wem wird und was sie tragen, zum Beispiel „Replace the dog with @Image1.“ Ein Prompt, der ein Foto nennt, muss alle nennen. Ohne Prompt zeigt jedes Foto dieselbe neue Person oder dasselbe neue Tier, das die Hauptfigur im Video ersetzt.

reference_image_urls

string[]

erforderlich

URLs von einem bis 10 Fotos der neuen Person oder des neuen Tiers oder der beiden neuen. Der Prompt benennt sie in dieser Reihenfolge als @Image1, @Image2 und so weiter.

resolution

string

Standard:"\"720p\""

Auflösung der Ausgabe: 480p, 720p oder 1080p. Der Preis pro Ausgabesekunde verdoppelt sich bei jeder Stufe.

video_url

string

erforderlich

URL des Quellvideos (MP4, MOV, WebM, M4V oder GIF). fal akzeptiert Videos mit einer Länge von 5 bis 45 Sekunden. Die Ausgabe ist so lang wie die Quelle, und fal rechnet pro Ausgabesekunde ab.

Generiert aus dem Schema, das der Router unter `GET /v2/models/fal/recast-pro/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

video

object

erforderlich

Die Recast-Videodatei mit dem Ton des Quellvideos.

video.content_type

string

MIME-Typ der Videodatei.

video.file_name

string

Name der Videodatei.

video.file_size

integer

Größe der Videodatei in Bytes.

video.url

string

erforderlich

URL des Recast-Videos.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "Replace the person with @Image1.",
      "reference_image_urls": [
        "https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"
      ],
      "resolution": "480p",
      "video_url": "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4"
    }
    

### Ausgaben
    
    
    {
      "video": {
        "content_type": "video/mp4",
        "file_name": "recast.mp4",
        "file_size": 2206219,
        "url": "https://example.invalid/fal/recast-pro/recast.mp4"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/fal/recast-pro/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/fal/recast-pro/code)

[Patina](https://docs.comfy.org/de/development/comfy-router/models/fal/patina/code)[S2.1 Pro](https://docs.comfy.org/de/development/comfy-router/models/fishaudio/s2-1-pro/code)
