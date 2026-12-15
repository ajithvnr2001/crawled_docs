---
url: https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-t2-5/code/
title: Meshy T2.5 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:53.087489+00:00
---

# Meshy T2.5 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-t2-5/code/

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



Meshy

# Meshy T2.5 mit Comfy Router verwenden

Seite kopierenSeite kopieren

meshy/meshy-t2.5 über Comfy Router aufrufen: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `meshy/meshy-t2.5`, bereitgestellt von Comfy Router von Meshy. **Eingabe:** Text · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `meshy/meshy-t2.5` **Endpunkt:** `POST https://api.comfy.org/v2/models/meshy/meshy-t2.5`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "meshy/meshy-t2.5",
            {
                "mode": "preview",
                "prompt": "a red cube",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("meshy/meshy-t2.5", {
      mode: "preview",
      prompt: "a red cube",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-t2.5 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meshy/meshy-t2.5/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgerufen. Die Seite [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abruf.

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
                "meshy/meshy-t2.5",
                {
                    "mode": "preview",
                    "prompt": "a red cube",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("meshy/meshy-t2.5", {
      mode: "preview",
      prompt: "a red cube",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage führt hier zu einer Ablehnung.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-t2.5/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"mode\": \"preview\", \"prompt\": \"a red cube\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-t2.5/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Anfrage noch läuft.
    curl https://api.comfy.org/v2/models/meshy/meshy-t2.5/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

add_low_poly

boolean

Standard:"false"

Wird auf meshy-t2.5 nicht unterstützt, das nur `false` akzeptiert. Das Low-Poly-Modell erfordert ai_model meshy-7.5 oder die neueste Version.Mögliche Werte: `false`

geometry_resolution

string

Standard:"\"standard\""

Geometrieauflösung des generierten Mesh. meshy-t2.5 unterstützt nur `standard`.Mögliche Werte: `standard`

mode

string

meshy-t2.5 akzeptiert nur `preview`. Lassen Sie `mode` weg, um den Body für den Einzelaufruf zu senden.Mögliche Werte: `preview`

ultra_mode

boolean

Standard:"false"

Wird auf meshy-t2.5 nicht unterstützt, das nur `false` akzeptiert.Mögliche Werte: `false`

Generiert aus dem Schema, das Router unter `GET /v2/models/meshy/meshy-t2.5/openapi.json` bereitstellt: dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

consumed_credits

integer

Die Credits, die der Task verbraucht hat. 0 bei einem fehlgeschlagenen Task. Null, wenn Meshy die Abbuchung noch nicht auslesen konnte.

created_at

integer

Zeitstempel, wann der Task erstellt wurde, in Millisekunden.Format: `int64`

expires_at

integer

Zeitstempel, wann das Ergebnis des Tasks abläuft, in Millisekunden. Null, wenn der Task nicht abgeschlossen ist.Format: `int64`

finished_at

integer

Zeitstempel, wann der Task abgeschlossen wurde, in Millisekunden. Null, wenn der Task nicht abgeschlossen ist.Format: `int64`

id

string

erforderlich

Eindeutige Kennung des Tasks.

input

object

Die Eingabe des Tasks, so wie Meshy sie zurückspiegelt.

output

object

Das Ergebnis des Tasks. Null, bis der Task erfolgreich ist. Welche Felder gesetzt sind, hängt vom Task-Typ ab. Ein Feld, das der Task nicht erzeugt hat, ist null.

output.alpha_thumbnail_url

string

Herunterladbare URL zur Bildvorschau mit transparentem Hintergrund. Nur Text to 3D.

output.animation_fbx_url

string

Herunterladbare URL zur Animation im FBX-Format. Nur Animation.

output.animation_glb_url

string

Herunterladbare URL zur Animation im GLB-Format. Nur Animation.

output.basic_animations

object

Die Geh- und Laufanimationen, die Meshy einem geriggten Charakter hinzufügt.

output.basic_animations.running_armature_glb_url

string

Herunterladbare URL zur Armatur der Laufanimation im GLB-Format.

output.basic_animations.running_fbx_url

string

Herunterladbare URL zur Laufanimation im FBX-Format.

output.basic_animations.running_glb_url

string

Herunterladbare URL zur Laufanimation im GLB-Format.

output.basic_animations.walking_armature_glb_url

string

Herunterladbare URL zur Armatur der Gehanimation im GLB-Format.

output.basic_animations.walking_fbx_url

string

Herunterladbare URL zur Gehanimation im FBX-Format.

output.basic_animations.walking_glb_url

string

Herunterladbare URL zur Gehanimation im GLB-Format.

output.depth_map_url

string

Herunterladbare URL zum Bild der Tiefenkarte. Nur Relief.

output.duration_ms

integer

Die Länge des Eingabevideos in Millisekunden, so wie Meshy sie beim Erstellen des Tasks gemessen hat. Nur Video to Motion.

output.low_poly

object

Das gebackene Low-Poly-Modell, das ein Task zurückgibt, wenn die Anfrage `add_low_poly` auf `true` gesetzt hat. Senden Sie seine `id` als `input_task_id` an Retexture, um Farbe hinzuzufügen.

output.low_poly.id

string

Task-id des Low-Poly-Modells. Null, wenn `status` `FAILED` ist.

output.low_poly.model_urls

object

Herunterladbare URLs zu den Dateien des Low-Poly-Modells. `glb` ist immer vorhanden; `fbx` und `usdz` erscheinen, wenn `low_poly_target_formats` sie angefordert hat.

output.low_poly.model_urls.fbx

string

Herunterladbare URL zur FBX-Datei.

output.low_poly.model_urls.glb

string

Herunterladbare URL zur GLB-Datei.

output.low_poly.model_urls.usdz

string

Herunterladbare URL zur USDZ-Datei.

output.low_poly.status

string

`SUCCEEDED` oder `FAILED`. Bei `FAILED` ist der übergeordnete Task trotzdem erfolgreich und Meshy erstattet die Low-Poly-Credits.

output.low_poly.task_error

object

Fehlerobjekt, das die Fehlermeldung enthält, wenn der Task fehlgeschlagen ist.

output.low_poly.task_error.message

string

Detaillierte Fehlermeldung.

output.low_poly.thumbnail_url

string

Herunterladbare URL zur untexturierten Bildvorschau des Low-Poly-Modells.

output.model_urls

object

Herunterladbare URLs zu den Modelldateien, eine pro Format, das der Task erzeugt hat. Model Edit liefert ein untexturiertes GLB. Relief kann ein leeres Objekt liefern, wenn nur eine Tiefenkarte erzeugt wurde.

output.model_urls.3mf

string

Herunterladbare URL zur 3MF-Datei.

output.model_urls.blend

string

Herunterladbare URL zur Blender-Datei. Nur Remesh.

output.model_urls.fbx

string

Herunterladbare URL zur FBX-Datei.

output.model_urls.glb

string

Herunterladbare URL zur GLB-Datei.

output.model_urls.mtl

string

Herunterladbare URL zur MTL-Materialdatei eines texturierten OBJ.

output.model_urls.obj

string

Herunterladbare URL zur OBJ-Datei.

output.model_urls.pre_remeshed_glb

string

Herunterladbare URL zur GLB-Datei von vor dem Remesh-Schritt, wenn `save_pre_remeshed_model` `true` war.

output.model_urls.stl

string

Herunterladbare URL zur STL-Datei.

output.model_urls.usdz

string

Herunterladbare URL zur USDZ-Datei.

output.motion_format

string

Das Format des Motion-Clips, immer `glb`. Nur Video to Motion.

output.motion_url

string

Herunterladbare URL zum GLB-Motionsclip mit 30 Bildern pro Sekunde. Nur Video to Motion.

output.processed_animation_fps_fbx_url

string

Herunterladbare URL zur FBX-Datei der Nachbearbeitung change_fps. Nur Animation.

output.processed_armature_fbx_url

string

Herunterladbare URL zur Armature-FBX-Datei der Nachbearbeitung extract_armature. Nur Animation.

output.processed_usdz_url

string

Herunterladbare URL zur USDZ-Datei der Nachbearbeitung fbx2usdz. Nur Animation.

output.rigged_character_fbx_url

string

Herunterladbare URL zur geriggten Figur im FBX-Format. Nur Rigging.

output.rigged_character_glb_url

string

Herunterladbare URL zur geriggten Figur im GLB-Format. Nur Rigging.

output.target_polycount

integer

Die Polygonanzahl eines Modells mit Smart Topology.

output.texture_urls

object[]

Die Textur-Maps des Modells. Leer, wenn die Aufgabe keine Texturen erzeugt hat.

output.texture_urls[].base_color

string

Herunterladbare URL zur Basisfarben-Map.

output.texture_urls[].emission

string

Herunterladbare URL zur Emissions-Map.

output.texture_urls[].metallic

string

Herunterladbare URL zur Metallic-Map.

output.texture_urls[].metallic_roughness

string

Herunterladbare URL zur kombinierten Metallic- und Rauheits-Map.

output.texture_urls[].normal

string

Herunterladbare URL zur Normal-Map.

output.texture_urls[].roughness

string

Herunterladbare URL zur Rauheits-Map.

output.thumbnail_url

string

Herunterladbare URL zur Bildvorschau.

output.thumbnail_urls

object

Bildvorschauen von vier Seiten, wenn multi_view_thumbnails true war.

output.thumbnail_urls.back

string

Herunterladbare URL zur Bildvorschau von hinten.

output.thumbnail_urls.front

string

Herunterladbare URL zur Bildvorschau von vorne.

output.thumbnail_urls.left

string

Herunterladbare URL zur Bildvorschau von links.

output.thumbnail_urls.right

string

Herunterladbare URL zur Bildvorschau von rechts.

preceding_tasks

integer

Die Anzahl der vorangehenden Aufgaben. Nur aussagekräftig, wenn der Status PENDING ist.

progress

integer

Fortschritt der Aufgabe. 0, wenn nicht gestartet, 100 bei Erfolg.

started_at

integer

Zeitstempel, wann die Aufgabe gestartet wurde, in Millisekunden. Null, wenn nicht gestartet.Format: `int64`

status

string

erforderlich

Mögliche Werte: `SUCCEEDED`

task_error

object

Der Grund, warum eine Aufgabe fehlgeschlagen ist. Null, sofern der Status nicht FAILED ist.

task_error.code

string

Der Fehlercode.

task_error.doc_url

string

Ein Link zur Dokumentation des Fehlers.

task_error.message

string

Detaillierte Fehlermeldung.

task_error.type

string

Der Fehlertyp.

type

string

Typ der Aufgabe, zum Beispiel model-edit.

## Beispiele

### Eingaben
    
    
    {
      "mode": "preview",
      "prompt": "a red cube"
    }
    

### Ausgaben
    
    
    {
      "consumed_credits": 20,
      "created_at": 1796421600000,
      "expires_at": null,
      "finished_at": 1796421719000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "output": {
        "low_poly": null,
        "model_urls": {
          "fbx": "https://example.invalid/meshy/text-to-3d/model.fbx",
          "glb": "https://example.invalid/meshy/text-to-3d/model.glb",
          "mtl": "https://example.invalid/meshy/text-to-3d/model.mtl",
          "obj": "https://example.invalid/meshy/text-to-3d/model.obj",
          "stl": "https://example.invalid/meshy/text-to-3d/model.stl",
          "usdz": "https://example.invalid/meshy/text-to-3d/model.usdz"
        },
        "texture_urls": [],
        "thumbnail_url": "https://example.invalid/meshy/text-to-3d/thumbnail.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meshy/meshy-t2-5/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meshy/meshy-t2-5/code)

[Meshy N1](https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-n1/code)[Relief](https://docs.comfy.org/de/development/comfy-router/models/meshy/relief/code)
