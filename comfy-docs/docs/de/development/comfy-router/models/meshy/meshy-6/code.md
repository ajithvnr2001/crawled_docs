---
url: https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-6/code/
title: Meshy 6 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:10.807947+00:00
---

# Meshy 6 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-6/code/

## Auf dieser Seite

Nach oben

  * Schnellstart
  * Schema
    * Eingaben
    * preview-Variante
    * refine-Variante
    * Ausgaben
  * Beispiele
    * Eingaben
    * Ausgaben
  * Bevor Sie live gehen



Meshy

# Meshy 6 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie meshy/meshy-6 über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `meshy/meshy-6`, bereitgestellt von Comfy Router durch Meshy. **Eingabe:** Text · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `meshy/meshy-6` **Endpunkt:** `POST https://api.comfy.org/v2/models/meshy/meshy-6`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "meshy/meshy-6",
            {
                "art_style": "realistic",
                "mode": "preview",
                "prompt": "a red cube",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("meshy/meshy-6", {
      art_style: "realistic",
      mode: "preview",
      prompt: "a red cube",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-6 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"art_style\": \"realistic\", \"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meshy/meshy-6/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "meshy/meshy-6",
                {
                    "art_style": "realistic",
                    "mode": "preview",
                    "prompt": "a red cube",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist; dabei wird das vom Server genannte Retry-After abgewartet.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage wirft hier den typisierten Router-Fehler.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("meshy/meshy-6", {
      art_style: "realistic",
      mode: "preview",
      prompt: "a red cube",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist; dabei wird das vom Server genannte Retry-After abgewartet.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-6/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"art_style\": \"realistic\", \"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist; dabei werden die in jeder Antwort genannten Retry-After-Sekunden abgewartet.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-6/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/meshy/meshy-6/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

#### `preview`-Variante

ai_model

string

Das auszuführende Meshy-Modell. Auf der Route von Comfy Router wird dies durch den Pfad (`/v2/models/meshy/{model}`) bereitgestellt und kann weggelassen oder als null gesendet werden. Router schreibt nach der Validierung das Modell des Pfads hier hinein. Auf der v1-/proxy-Route siehe MeshyTextTo3DPreviewRequest, das es auf MeshyAiModel beschränkt.

art_style

string

Standard:"\"realistic\""

Beschreiben Sie den gewünschten Kunststil des Objekts.Mögliche Werte: `realistic`, `sculpture`

geometry_resolution

string

Standard:"\"standard\""

Geometrieauflösung des generierten Meshes. 2k und 4k führen den Ultra-Pass für feinere Oberflächendetails aus. 2k und 4k erfordern ai_model meshy-7.1 oder latest.Mögliche Werte: `standard`, `2k`, `4k`

is_a_t_pose

boolean

Standard:"false"

Veraltet. Verwenden Sie stattdessen pose_mode. Ob das Modell in einer A/T-Pose generiert werden soll.

mode

string

erforderlich

Dieses Feld sollte beim Erstellen eines Vorschau-Tasks auf „preview“ gesetzt werden.Mögliche Werte: `preview`

moderation

boolean

Standard:"false"

Wenn true, wird der eingegebene Inhalt auf potenziell schädliche Inhalte geprüft.

pose_mode

string

Geben Sie den Pose-Modus für das generierte Modell an.Mögliche Werte: `a-pose`, `t-pose`, “

prompt

string

erforderlich

Beschreiben Sie, um welche Art von Objekt es sich bei dem 3D-Modell handelt. Maximal 800 Zeichen.

should_remesh

boolean

Standard:"false"

Steuert, ob die Remesh-Phase aktiviert wird. Bei false wird ein Dreiecks-Mesh mit höchster Präzision zurückgegeben. Standardmäßig true für Meshy 5 und false für Meshy 6 und 7.

symmetry_mode

string

Standard:"\"auto\""

Steuert das Symmetrieverhalten während der Modellgenerierung.Mögliche Werte: `off`, `auto`, `on`

target_polycount

integer

Standard:"30000"

Geben Sie die Zielanzahl der Polygone im generierten Modell an. Der gültige Bereich liegt zwischen 100 und 300.000.Bereich: `100` bis `300000`

topology

string

Standard:"\"triangle\""

Geben Sie die Topologie des generierten Modells an.Mögliche Werte: `quad`, `triangle`

ultra_mode

boolean

Standard:"false"

Veraltet. Verwenden Sie stattdessen geometry_resolution; true entspricht geometry_resolution 2k. Wird nur unterstützt, wenn ai_model meshy-7, meshy-7.1 oder latest ist. Die Ausnahme ist meshy-7: geometry_resolution 2k erfordert meshy-7.1 oder latest, daher ist auf meshy-7 ultra_mode true die Möglichkeit, den Ultra-Pass anzufordern.

#### `refine`-Variante

ai_model

string

Das auszuführende Meshy-Modell. Auf der Route von Comfy Router wird dies durch den Pfad (`/v2/models/meshy/{model}`) bereitgestellt und kann weggelassen oder als null gesendet werden. Router schreibt nach der Validierung das Modell des Pfads hier hinein. Auf der v1-/proxy-Route siehe MeshyTextTo3DRefineRequest, das es auf MeshyAiModel beschränkt.

enable_pbr

boolean

Standard:"false"

Generieren Sie zusätzlich zur Grundfarbe PBR-Maps (metallic, roughness, normal). Beachten Sie, dass enable_pbr bei Verwendung des Sculpture-Stils auf false gesetzt werden sollte.

mode

string

erforderlich

Dieses Feld sollte beim Erstellen eines Refine-Tasks auf „refine“ gesetzt werden.Mögliche Werte: `refine`

moderation

boolean

Standard:"false"

Wenn true, wird der eingegebene Inhalt auf potenziell schädliche Inhalte geprüft.

preview_task_id

string

erforderlich

Die ID des zugehörigen Vorschau-Tasks. Der Status des angegebenen Vorschau-Tasks muss SUCCEEDED sein.

texture_image_url

string

Stellen Sie ein 2D-Bild bereit, um den Texturierungsprozess zu leiten. Unterstützt die Formate .jpg, .jpeg, .png oder eine base64-kodierte Daten-URI.

texture_prompt

string

Stellen Sie einen zusätzlichen Text-Prompt bereit, um den Texturierungsprozess zu leiten. Maximal 800 Zeichen.

texture_resolution

string

Standard:"\"2k\""

Texturauflösung der generierten Texturen. Eine der Auflösungen 2k, 4k oder 8k. 4k und 8k erfordern ai_model meshy-6, meshy-7, meshy-7.1 oder latest.Mögliche Werte: `2k`, `4k`, `8k`

Generiert aus dem Schema, das Router unter `GET /v2/models/meshy/meshy-6/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

art_style

string

Der unveränderte art_style, der zum Erstellen der Vorschauaufgabe verwendet wurde.

created_at

integer

Zeitstempel, wann die Aufgabe erstellt wurde, in Millisekunden.Format: `int64`

finished_at

integer

Zeitstempel, wann die Aufgabe abgeschlossen wurde, in Millisekunden. 0, wenn sie nicht abgeschlossen wurde.Format: `int64`

id

string

erforderlich

Eindeutige Kennung für die Aufgabe.

model_urls

object

Herunterladbare URLs zu den texturierten 3D-Modell-Dateien, die von Meshy generiert wurden.

model_urls.fbx

string

Herunterladbare URL zur FBX-Datei.

model_urls.glb

string

Herunterladbare URL zur GLB-Datei.

model_urls.mtl

string

Herunterladbare URL zur MTL-Datei.

model_urls.obj

string

Herunterladbare URL zur OBJ-Datei.

model_urls.usdz

string

Herunterladbare URL zur USDZ-Datei.

negative_prompt

string

Veraltetes Feld, das aus Gründen der Abwärtskompatibilität beibehalten wird.

preceding_tasks

integer

Die Anzahl der vorangehenden Aufgaben. Nur aussagekräftig, wenn status PENDING ist.

progress

integer

Fortschritt der Aufgabe. 0, wenn nicht gestartet, 100 bei Erfolg.Bereich: `0` bis `100`

prompt

string

Der unveränderte Prompt, der zum Erstellen der Aufgabe verwendet wurde.

started_at

integer

Zeitstempel, wann die Aufgabe gestartet wurde, in Millisekunden. 0, wenn sie nicht gestartet wurde.Format: `int64`

status

string

erforderlich

Mögliche Werte: `SUCCEEDED`

task_error

object

Fehlerobjekt, das die Fehlermeldung enthält, wenn die Aufgabe fehlgeschlagen ist.

task_error.message

string

Ausführliche Fehlermeldung.

texture_image_url

string

Herunterladbare URL zum Texturbild, das zur Steuerung des Texturierungsprozesses verwendet wurde.

texture_prompt

string

Zusätzlicher Text-Prompt, der bereitgestellt wird, um den Texturierungsprozess in der Verfeinerungsphase zu steuern.

texture_richness

string

Veraltetes Feld, das aus Gründen der Abwärtskompatibilität beibehalten wird.

texture_urls

object[]

Ein Array von Textur-URL-Objekten, die aus der Aufgabe generiert werden.

texture_urls[].base_color

string

Herunterladbare URL zum Bild der Grundfarbkarte.

texture_urls[].metallic

string

Herunterladbare URL zum Bild der Metallic-Map.

texture_urls[].normal

string

Herunterladbare URL zum Bild der Normal-Map.

texture_urls[].roughness

string

Herunterladbare URL zum Bild der Rauheits-Map.

thumbnail_url

string

Herunterladbare URL zum Vorschaubild der Modelldatei.

type

string

Typ der Text-to-3D-Aufgabe.Mögliche Werte: `text-to-3d-preview`, `text-to-3d-refine`

video_url

string

Veraltetes Feld, das die herunterladbare URL zum Vorschauvideo zurückgibt.

## Beispiele

### Eingaben
    
    
    {
      "art_style": "realistic",
      "mode": "preview",
      "prompt": "a red cube"
    }
    

### Ausgaben
    
    
    {
      "art_style": "realistic",
      "created_at": 1767225600000,
      "finished_at": 1767225719000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "model_urls": {
        "fbx": "https://example.invalid/meshy/text-to-3d/model.fbx",
        "glb": "https://example.invalid/meshy/text-to-3d/model.glb",
        "mtl": "https://example.invalid/meshy/text-to-3d/model.mtl",
        "obj": "https://example.invalid/meshy/text-to-3d/model.obj",
        "usdz": "https://example.invalid/meshy/text-to-3d/model.usdz"
      },
      "progress": 100,
      "prompt": "a red cube",
      "started_at": 1767225601000,
      "status": "SUCCEEDED",
      "thumbnail_url": "https://example.invalid/meshy/text-to-3d/thumbnail.png",
      "type": "text-to-3d-preview"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meshy/meshy-6/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meshy/meshy-6/code)

[Animationen](https://docs.comfy.org/de/development/comfy-router/models/meshy/animations/code)[Meshy 7.1](https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-7-1/code)
