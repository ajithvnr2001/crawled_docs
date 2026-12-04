---
url: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-video/code/
title: FLUX 3 Video mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:58.862740+00:00
---

# FLUX 3 Video mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-video/code/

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



Black Forest Labs

# FLUX 3 Video mit Comfy Router verwenden

Seite kopierenSeite kopieren

Python-, TypeScript- und cURL-Snippets zum Erzeugen von Video mit Audio über Comfy Router, dazu Anfragefelder und Form des Ergebnisses

Seite kopierenSeite kopieren

API-Referenz für FLUX 3 Video. FLUX 3 Video ist das Videogenerierungsmodell von Black Forest Labs, das einen Text-Prompt in einen kurzen Clip mit synchronisiertem Audio umwandelt. **Eingabe:** Text, Bild · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `bfl/flux-3-video` **Endpunkt:** `POST https://api.comfy.org/v2/models/bfl/flux-3-video`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "bfl/flux-3-video",
                {
                    "mode": "t2v",
                    "prompt": "a single red maple leaf falling onto still water, slow motion",
                    "duration": 5,
                    "aspect_ratio": "16:9",
                    "generate_audio": True,
                },
            )
    
        print("video:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    type Result = { result: { sample: string } };
    const result = await comfy.models.run<Result>("bfl/flux-3-video", {
      mode: "t2v",
      prompt: "a single red maple leaf falling onto still water, slow motion",
      duration: 5,
      aspect_ratio: "16:9",
      generate_audio: true,
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.result.sample);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-3-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"mode\": \"t2v\", \"prompt\": \"a single red maple leaf falling onto still water, slow motion\", \"duration\": 5, \"aspect_ratio\": \"16:9\", \"generate_audio\": true}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/bfl/flux-3-video/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "bfl/flux-3-video",
                {
                    "mode": "t2v",
                    "prompt": "a single red maple leaf falling onto still water, slow motion",
                    "duration": 5,
                    "aspect_ratio": "16:9",
                    "generate_audio": True,
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("video:", result["result"]["sample"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    type Result = { result: { sample: string } };
    const handle = await comfy.models.submit<Result>("bfl/flux-3-video", {
      mode: "t2v",
      prompt: "a single red maple leaf falling onto still water, slow motion",
      duration: 5,
      aspect_ratio: "16:9",
      generate_audio: true,
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.result.sample);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/bfl/flux-3-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"mode\": \"t2v\", \"prompt\": \"a single red maple leaf falling onto still water, slow motion\", \"duration\": 5, \"aspect_ratio\": \"16:9\", \"generate_audio\": true}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-3-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/bfl/flux-3-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

aspect_ratio

string

Standard:"\"auto\""

Seitenverhältnis der Ausgabe: auto, 21:9, 2:1, 16:9, 4:3, 1:1, 3:4 oder 9:16. auto lässt BFL anhand des Prompts und etwaiger Referenzen wählen.

draft

boolean

Standard:"false"

Entwurfsmodus: erzeugt eine schnelle Vorschau, deren Ergebnis eine Download-URL für draft_cache enthält. Senden Sie dieses Bundle mit mode draft_enhance zurück, um die Version derselben Generierung in voller Qualität zu rendern.

draft_cache

string

Nur draft_enhance. Verschlüsseltes Draft-Cache-Bundle aus einer vorherigen Entwurfsgenerierung, als base64-kodiertes heruntergeladenes Bundle oder als dessen noch gültige http(s)-URL. Die ursprünglichen Eingaben sind im Bundle eingebettet.

duration

integer | string

Standard:"\"auto\""

Videodauer in Sekunden (jede ganze Sekunde von 5 bis 20) oder auto, um sie dem Inhalt anzupassen.Bereich: `5` bis `20`

generate_audio

boolean

Standard:"true"

Synchronisiertes Audio zusammen mit dem Video generieren.

keyframes

string | number | string[] | string[] | number | string[][]

Nur i2v. Bilder, die zu Frames des Videos werden, jeweils eine http(s)-URL oder base64, insgesamt ein bis zehn. Akzeptiert ein einzelnes Bild, eine Liste von Bildern (eines startet das Video, zwei starten und beenden es, mehr werden gleichmäßig verteilt und benötigen eine feste Dauer) oder mit Zeitstempeln versehene [Sekunden, Bild]-Paare in zeitlicher Reihenfolge, z. B. [[0, ”…”], [3.5, ”…”]]. Ein Paar ist ein Array aus zwei Elementen: zuerst die Anzahl der Sekunden, dann das Bild.

mode

string

erforderlich

Generierungsmodus: t2v (Text zu Video), i2v (Bildfortsetzung), v2v (Videofortsetzung) oder draft_enhance (Rendering eines vorherigen Entwurfs in voller Qualität). Ausgeschriebene Aliase wie text-to-video werden akzeptiert.

prompt

string

Freier Prompt, der das Video beschreibt. Erforderlich für jeden Modus außer draft_enhance.

resolution

string

Auflösungsklasse des Videos: hd (720p) oder fhd (1080p), qhd (2K) oder uhd (4K) für ein höher aufgelöstes Ergebnis, das vom Video-Upsampler fertiggestellt wird. Standard ist hd für t2v, i2v und v2v und fhd für draft_enhance. Die genauen Abmessungen variieren mit dem Seitenverhältnis.Mögliche Werte: `hd`, `fhd`, `qhd`, `uhd`

safety_tolerance

integer

Standard:"2"

Toleranzstufe für die Moderierung schädlicher Eingaben und Ausgaben, 0 ist am strengsten. Sexuelle Inhalte sind unabhängig von der angeforderten Toleranz auf Stufe 3 begrenzt und Hassinhalte auf Stufe 2; Anfragen mit Konditionierungsmedien sind auf Stufe 2 begrenzt.Bereich: `0` bis `4`

start_video

string

Nur v2v. Das Video, das fortgesetzt wird, eine http(s)-URL oder base64-MP4; der generierte Clip setzt ab seinen letzten Frames fort.

version

string

Standard:"\"latest\""

Endpunktversion. latest liefert die aktuelle Veröffentlichung; datierte, festlegbare Release-Tags werden hinzugefügt, sobald sie veröffentlicht werden.

Generiert aus dem Schema, das der Router unter `GET /v2/models/bfl/flux-3-video/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

cost

number

Vom Anbieter gemeldete Kosten in Credits, befüllt, sobald die Aufgabe Ready ist.Format: `float`

id

string

erforderlich

BFL-Task-ID.

progress

number

Optionaler, von BFL gemeldeter Generierungsfortschritt.Bereich: `0` bis `1`Format: `float`

result

object

erforderlich

Die abgeschlossene Generierung. Genau eines der beiden URL-Blätter ist befüllt: `sample` im Standardmodus, `draft_cache` im Modus `draft: true`.

result.cost

number

Vom Anbieter gemeldete Kosten der Aufgabe. Dies ist BFLs Zahl, nicht die Abbuchung von Comfy.Format: `double`

result.draft_cache

string (uri)

Signierte URL, die der Modus `draft: true` ANSTELLE von `sample` zurückgibt, auf dieselbe Weise wie `sample` auf den Comfy-Speicher umgehostet: normalerweise eine von Comfy gehostete URL, die bis zu 24 Stunden gültig ist, und BFLs eigene, etwa zwei Stunden gültige Auslieferungs-URL, wenn das Umhosten nicht durchgeführt werden konnte.Format: `uri`

result.sample

string (uri)

Signierte URL für das generierte MP4. Der Router hostet das Asset auf den Comfy-Speicher um und schreibt dieses Feld um, daher ist es normalerweise eine von Comfy gehostete URL, die bis zu 24 Stunden gültig ist: bei der Ausstellung für 24 Stunden signiert und aus einem 23-Stunden-Memo wiedergegeben, sodass ein späterer Abruf eine zurückgeben kann, bei der nur noch etwa eine Stunde übrig ist; ein Blatt, dessen Umhosten nicht durchgeführt werden konnte, behält stattdessen BFLs eigene, etwa zwei Stunden gültige Auslieferungs-URL. Im Modus `draft: true` nicht vorhanden.Format: `uri`

status

string

erforderlich

Aufgabenstatus: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error oder Task not found. Vergleichen Sie ohne Beachtung der Groß-/Kleinschreibung; Router gibt BFLs Schreibweise unverändert weiter.

## Beispiele

### Eingaben
    
    
    {
      "mode": "t2v",
      "prompt": "a single red maple leaf falling onto still water, slow motion",
      "duration": 5,
      "aspect_ratio": "16:9",
      "generate_audio": true
    }
    

### Ausgaben
    
    
    {
      "id": "0a1b2c3d-...",
      "status": "Ready",
      "result": {
        "sample": "https://.../out.mp4"
      }
    }
    

`result.sample` ist normalerweise eine von Comfy gehostete signierte URL, die ab der Erstellung bis zu 24 Stunden gültig ist. Eine erneute Ausführung kann eine ältere URL zurückgeben, und ein Asset, das nicht erneut gehostet werden konnte, behält die kurzlebige URL des Anbieters. Laden Sie das MP4 zeitnah herunter, statt die URL zu speichern. Lesen Sie bei `draft: true` `result.draft_cache`, statt `result.sample` zu erwarten.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/black-forest-labs/flux-3-video/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/black-forest-labs/flux-3-video/code)

[FLUX 3 Image](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-image/code)[FLUX Pro 1.0 Expand](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-pro-1-0-expand/code)
