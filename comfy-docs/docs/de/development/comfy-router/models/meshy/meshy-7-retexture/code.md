---
url: https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-7-retexture/code/
title: Meshy 7 Retexture mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:51.984191+00:00
---

# Meshy 7 Retexture mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-7-retexture/code/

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

# Meshy 7 Retexture mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie meshy/meshy-7-retexture über Comfy Router auf: Endpunkt, Aufbau der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `meshy/meshy-7-retexture`, bereitgestellt von Comfy Router von Meshy. **Eingabe:** Text, Bild, 3D · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über unverarbeitetes HTTP. **Modell-ID:** `meshy/meshy-7-retexture` **Endpunkt:** `POST https://api.comfy.org/v2/models/meshy/meshy-7-retexture`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "meshy/meshy-7-retexture",
            {
                "model_url": "https://cdn.meshy.ai/model/example_model_2.glb",
                "texture_prompt": "red brick",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("meshy/meshy-7-retexture", {
      model_url: "https://cdn.meshy.ai/model/example_model_2.glb",
      texture_prompt: "red brick",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-7-retexture \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"model_url\": \"https://cdn.meshy.ai/model/example_model_2.glb\", \"texture_prompt\": \"red brick\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meshy/meshy-7-retexture/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder aus einem anderen abgeholt. [Queued delivery](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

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
                "meshy/meshy-7-retexture",
                {
                    "model_url": "https://cdn.meshy.ai/model/example_model_2.glb",
                    "texture_prompt": "red brick",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("meshy/meshy-7-retexture", {
      model_url: "https://cdn.meshy.ai/model/example_model_2.glb",
      texture_prompt: "red brick",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-7-retexture/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"model_url\": \"https://cdn.meshy.ai/model/example_model_2.glb\", \"texture_prompt\": \"red brick\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-7-retexture/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/meshy/meshy-7-retexture/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

enable_pbr

boolean

Standard:"false"

Erstellt zusätzlich zur Basisfarbe Metallic-, Rauheits- und Normal-Maps.

input_task_id

string

Die ID einer erfolgreich abgeschlossenen Meshy-Aufgabe, die neu texturiert werden soll. Erforderlich, wenn model_url nicht angegeben ist.

model_url

string

Eine öffentliche URL oder ein Data-URI eines glb-, gltf-, obj-, fbx- oder stl-Modells. Erforderlich, wenn input_task_id nicht angegeben ist.

multiview_image_urls

string[]

1 bis 4 Bilder des Objekts aus verschiedenen Ansichten, die die neue Textur steuern.

remove_lighting

boolean

Meshy v2 ignoriert diesen Parameter.

target_formats

`glb`, `obj`, `fbx`, `stl`, `usdz`, `3mf`[]

Die zu erstellenden Modellformate. Image to 3D, Multi-Image to 3D, Retexture und Relief liefern nur glb, wenn dieses Feld ausgelassen wird.

texture_image_url

string

Ein Bild, das die neue Textur steuert.

texture_model

string

Das Meshy-Texturmodell. Auf der Comfy-Router-Route wird es über den Pfad (`/v2/models/meshy/{model}`) bereitgestellt, daher kann es weggelassen oder als null gesendet werden. Der Router schreibt nach der Validierung meshy-7 hier ein.

texture_prompt

string

Ein Text-Prompt, der die neue Textur beschreibt.

texture_resolution

string

Standard:"\"2k\""

Texturauflösung.Mögliche Werte: `2k`, `4k`, `8k`

thumbnail_resolution

integer

Standard:"512"

Die Größe der Bildvorschau in Pixeln.Mögliche Werte: `512`, `1024`

uv_mode

string

Standard:"\"auto\""

auto behält nutzbare UVs bei und erstellt andernfalls neue. preserve behält die ursprünglichen UVs bei. regenerate erstellt neue UVs.Mögliche Werte: `auto`, `preserve`, `regenerate`

Generiert aus dem Schema, das der Router unter `GET /v2/models/meshy/meshy-7-retexture/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

consumed_credits

integer

Meshy-Credits, die die Aufgabe verbraucht hat. 0 bei einer fehlgeschlagenen Aufgabe. Null, wenn Meshy die Abbuchung noch nicht auslesen konnte.

created_at

integer

Zeitstempel der Erstellung der Aufgabe in Millisekunden.Format: `int64`

expires_at

integer

Zeitstempel des Ablaufs des Aufgabenergebnisses in Millisekunden. Null, wenn die Aufgabe nicht abgeschlossen ist.Format: `int64`

finished_at

integer

Zeitstempel des Abschlusses der Aufgabe in Millisekunden. Null, wenn die Aufgabe nicht abgeschlossen ist.Format: `int64`

id

string

erforderlich

Eindeutige Kennung der Aufgabe.

input

object

Die Eingabe der Aufgabe, so wie Meshy sie zurückgibt.

output

object

Das Ergebnis der Aufgabe. Null, bis die Aufgabe erfolgreich abgeschlossen ist. Welche Felder gesetzt sind, hängt vom Aufgabentyp ab. Ein Feld, das die Aufgabe nicht erzeugt hat, ist null.

output.alpha_thumbnail_url

string

Herunterladbare URL zum Bildvorschau-Bild mit transparentem Hintergrund. Nur Text to 3D.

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

Herunterladbare URL zur Lauf-Armatur im GLB-Format.

output.basic_animations.running_fbx_url

string

Herunterladbare URL zur Laufanimation im FBX-Format.

output.basic_animations.running_glb_url

string

Herunterladbare URL zur Laufanimation im GLB-Format.

output.basic_animations.walking_armature_glb_url

string

Herunterladbare URL zur Geh-Armatur im GLB-Format.

output.basic_animations.walking_fbx_url

string

Herunterladbare URL zur Gehanimation im FBX-Format.

output.basic_animations.walking_glb_url

string

Herunterladbare URL zur Gehanimation im GLB-Format.

output.depth_map_url

string

Herunterladbare URL zum Tiefenkarten-Bild. Nur Relief.

output.duration_ms

integer

Die Länge des Eingabevideos in Millisekunden, gemessen von Meshy beim Erstellen der Aufgabe. Nur Video to Motion.

output.low_poly

object

Das gebackene Low-Poly-Modell, das eine Aufgabe zurückgibt, wenn die Anfrage add_low_poly auf true gesetzt hat. Senden Sie seine id als input_task_id an Retexture, um Farbe hinzuzufügen.

output.low_poly.id

string

Aufgaben-ID des Low-Poly-Modells. Null, wenn status FAILED ist.

output.low_poly.model_urls

object

Herunterladbare URLs zu den Dateien des Low-Poly-Modells. glb ist immer vorhanden; fbx und usdz erscheinen, wenn low_poly_target_formats sie angefordert hat.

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

SUCCEEDED oder FAILED. Bei FAILED ist die übergeordnete Aufgabe trotzdem erfolgreich und Meshy erstattet die Low-Poly-Credits.

output.low_poly.task_error

object

Fehlerobjekt, das die Fehlermeldung enthält, wenn die Aufgabe fehlgeschlagen ist.

output.low_poly.task_error.message

string

Ausführliche Fehlermeldung.

output.low_poly.thumbnail_url

string

Herunterladbare URL zum untexturierten Bildvorschau-Bild des Low-Poly-Modells.

output.model_urls

object

Herunterladbare URLs zu den Modelldateien, eine pro Format, das die Aufgabe erzeugt hat. Model Edit liefert ein untexturiertes GLB. Relief kann ein leeres Objekt liefern, wenn nur eine Tiefenkarte erzeugt wurde.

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

Herunterladbare URL zur GLB-Datei von vor dem Remesh-Schritt, wenn save_pre_remeshed_model auf true gesetzt war.

output.model_urls.stl

string

Herunterladbare URL zur STL-Datei.

output.model_urls.usdz

string

Herunterladbare URL zur USDZ-Datei.

output.motion_format

string

Das Format des Motion-Clips, immer glb. Nur Video to Motion.

output.motion_url

string

Herunterladbare URL zum GLB-Motion-Clip mit 30 Bildern pro Sekunde. Nur für Video to Motion.

output.processed_animation_fps_fbx_url

string

Herunterladbare URL zur FBX-Datei des change_fps-Post-Process. Nur für Animation.

output.processed_armature_fbx_url

string

Herunterladbare URL zur Armature-FBX-Datei des extract_armature-Post-Process. Nur für Animation.

output.processed_usdz_url

string

Herunterladbare URL zur USDZ-Datei des fbx2usdz-Post-Process. Nur für Animation.

output.rigged_character_fbx_url

string

Herunterladbare URL zum geriggten Charakter im FBX-Format. Nur für Rigging.

output.rigged_character_glb_url

string

Herunterladbare URL zum geriggten Charakter im GLB-Format. Nur für Rigging.

output.target_polycount

integer

Die Polygonanzahl eines Smart-Topology-Modells.

output.texture_urls

object[]

Die Textur-Maps des Modells. Leer, wenn die Aufgabe keine Texturen erstellt hat.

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

Herunterladbare URL zur kombinierten Metallic- und Roughness-Map.

output.texture_urls[].normal

string

Herunterladbare URL zur Normal-Map.

output.texture_urls[].roughness

string

Herunterladbare URL zur Roughness-Map.

output.thumbnail_url

string

Herunterladbare URL zum Vorschaubild.

output.thumbnail_urls

object

Vorschaubilder aus vier Richtungen, wenn multi_view_thumbnails true war.

output.thumbnail_urls.back

string

Herunterladbare URL zum hinteren Vorschaubild.

output.thumbnail_urls.front

string

Herunterladbare URL zum vorderen Vorschaubild.

output.thumbnail_urls.left

string

Herunterladbare URL zum linken Vorschaubild.

output.thumbnail_urls.right

string

Herunterladbare URL zum rechten Vorschaubild.

preceding_tasks

integer

Die Anzahl der vorausgehenden Aufgaben. Nur aussagekräftig, wenn status PENDING ist.

progress

integer

Fortschritt der Aufgabe. 0, wenn sie nicht gestartet wurde, 100, wenn sie erfolgreich war.

started_at

integer

Zeitstempel, wann die Aufgabe gestartet wurde, in Millisekunden. Null, wenn nicht gestartet.Format: `int64`

status

string

erforderlich

Mögliche Werte: `SUCCEEDED`

task_error

object

Der Grund, warum eine Aufgabe fehlgeschlagen ist. Null, sofern status nicht FAILED ist.

task_error.code

string

Der Fehlercode.

task_error.doc_url

string

Eine Verknüpfung zur Dokumentation des Fehlers.

task_error.message

string

Detaillierte Fehlermeldung.

task_error.type

string

Der Fehlertyp.

type

string

Typ der Aufgabe, etwa model-edit.

## Beispiele

### Eingaben
    
    
    {
      "model_url": "https://cdn.meshy.ai/model/example_model_2.glb",
      "texture_prompt": "red brick"
    }
    

### Ausgaben
    
    
    {
      "consumed_credits": 10,
      "created_at": 1796421600000,
      "expires_at": null,
      "finished_at": 1796421621000,
      "id": "018f2c7a-4b1e-7c3d-9a05-6e2f8b41d0c9",
      "output": {
        "model_urls": {
          "glb": "https://example.invalid/meshy/retexture/model.glb"
        },
        "texture_urls": [
          {
            "base_color": "https://example.invalid/meshy/retexture/texture_0.png",
            "metallic": null,
            "normal": null,
            "roughness": null
          }
        ],
        "thumbnail_url": "https://example.invalid/meshy/retexture/preview.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "retexture"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meshy/meshy-7-retexture/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meshy/meshy-7-retexture/code)

[Meshy 7.5](https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-7-5/code)[Meshy 7](https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-7/code)
