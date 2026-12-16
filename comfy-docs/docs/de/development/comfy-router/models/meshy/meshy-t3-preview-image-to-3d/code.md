---
url: https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code/
title: Meshy T3 Preview Image To 3D mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:30.238682+00:00
---

# Meshy T3 Preview Image To 3D mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code/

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

# Meshy T3 Preview Image To 3D mit Comfy Router verwenden

Seite kopierenSeite kopieren

meshy/meshy-t3-preview-image-to-3d über Comfy Router aufrufen: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `meshy/meshy-t3-preview-image-to-3d`, bereitgestellt von Comfy Router von Meshy. **Eingabe:** Bild · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen API-Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `meshy/meshy-t3-preview-image-to-3d` **Endpunkt:** `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn für automatische Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "meshy/meshy-t3-preview-image-to-3d",
            {
                "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
                "should_texture": False,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn für automatische Wiederholungen erneut.
    const { data } = await comfy.models.run("meshy/meshy-t3-preview-image-to-3d", {
      image_url: "https://example.invalid/meshy/image-to-3d/input.png",
      should_texture: false,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/image-to-3d/input.png\", \"should_texture\": false}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Auslieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erklärt Status, Abbruch und Abruf.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "meshy/meshy-t3-preview-image-to-3d",
                {
                    "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
                    "should_texture": False,
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Nutzlast des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const handle = await comfy.models.submit("meshy/meshy-t3-preview-image-to-3d", {
      image_url: "https://example.invalid/meshy/image-to-3d/input.png",
      should_texture: false,
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201, request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"image_url\": \"https://example.invalid/meshy/image-to-3d/input.png\", \"should_texture\": false}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die Retry-After-Sekunden abwarten, die jede Antwort nennt.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/meshy/meshy-t3-preview-image-to-3d/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

add_low_poly

boolean

Standard:"false"

Gibt zusätzlich ein gebackenes Low-Poly-Modell in output.low_poly aus. Erfordert ai_model meshy-7.5 oder latest.

ai_model

string

Das Meshy-Modell. Auf der Comfy-Router-Route liefert der Pfad (`/v2/models/meshy/{model}`) es, daher kann es weggelassen oder als null gesendet werden. Der Router schreibt das Modell, das der Pfad benennt, nach der Validierung hier ein.

auto_polycount

boolean

Lässt Meshy die Flächenanzahl anhand des Eingabebilds wählen. Gilt nur für meshy-t2.5 und meshy-t3-preview. Bei jedem anderen ai_model oder zusammen mit target_polycount lehnt Meshy die Anfrage mit einem 400 ab.

auto_size

boolean

Standard:"false"

Schätzt die reale Höhe des Objekts und skaliert das Modell darauf.

decimation_mode

integer

Stufe der Flächenreduzierung. 1 ist ultra, 2 ist high, 3 ist medium, 4 ist low.Mögliche Werte: `1`, `2`, `3`, `4`

enable_pbr

boolean

Standard:"false"

Erstellt zusätzlich zur Grundfarbe Metallic-, Roughness- und Normal-Maps.

geometry_resolution

string

Standard:"\"standard\""

Geometrieauflösung des Meshes. 2k und 4k führen den Ultra-Pass aus und erfordern ai_model meshy-7.5, meshy-7.1 oder latest.Mögliche Werte: `standard`, `2k`, `4k`

image_enhancement

boolean

Standard:"true"

Lässt Meshy das Eingabebild zuerst verbessern.

image_url

string

Eine öffentliche URL oder Daten-URI eines Bilds im Format jpg, jpeg oder png. Erforderlich, wenn input_task_id nicht angegeben ist.

input_task_id

string

Die ID einer erfolgreichen Meshy-Aufgabe, deren Bild Meshy verwendet. Erforderlich, wenn image_url nicht angegeben ist.

low_poly_detail

string

Standard:"\"low\""

Flächenanzahl des Low-Poly-Modells. Erfordert add_low_poly true.Mögliche Werte: `high`, `low`

low_poly_target_formats

`glb`, `fbx`, `usdz`[]

Formate des Low-Poly-Modells. glb ist immer enthalten. Erfordert add_low_poly true.

moderation

boolean

Prüft die Eingabe auf schädliche Inhalte.

multi_view_thumbnails

boolean

Gibt zusätzlich Bildvorschauen aus vier Richtungen in output.thumbnail_urls aus.

origin_at

string

Position des Ursprungs.Mögliche Werte: `bottom`, `center`

pose_mode

string

Generiert das Modell in einer A-Pose oder T-Pose.Mögliche Werte: `a-pose`, `t-pose`

remove_lighting

boolean

Meshy v2 ignoriert diesen Parameter.

save_pre_remeshed_model

boolean

Behält zusätzlich eine GLB-Datei aus der Zeit vor dem Remesh-Schritt.

should_remesh

boolean

Führt den Remesh-Schritt aus.

should_texture

boolean

Standard:"true"

Wenn false, liefert Meshy ein Mesh ohne Texturen und ignoriert die Texturparameter.

target_formats

`glb`, `obj`, `fbx`, `stl`, `usdz`, `3mf`[]

Die zu erstellenden Modellformate. Image to 3D, Multi-Image to 3D, Retexture und Relief liefern nur glb, wenn dies weggelassen wird.

target_polycount

integer

Die Ziel-Polygonanzahl des Meshes.

texture_image_url

string

Ein Bild, das die Textur leitet. Senden Sie es nicht zusammen mit texture_prompt.

texture_model

string

Das Texturmodell, meshy-7 oder meshy-n1. Erforderlich, sofern should_texture nicht false ist.

texture_prompt

string

Ein Text-Prompt, der die Textur leitet. Senden Sie ihn nicht zusammen mit texture_image_url.

texture_resolution

string

Standard:"\"2k\""

Texturauflösung. 4k und 8k erfordern texture_model meshy-7.Mögliche Werte: `2k`, `4k`, `8k`

thumbnail_resolution

integer

Standard:"512"

Die Größe der Bildvorschau in Pixeln.Mögliche Werte: `512`, `1024`

topology

string

Standard:"\"triangle\""

Gibt die Topologie des generierten Modells an.Mögliche Werte: `quad`, `triangle`

Generiert aus dem Schema, das der Router unter `GET /v2/models/meshy/meshy-t3-preview-image-to-3d/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

consumed_credits

integer

Von Meshy abgerechnete Credits für die Aufgabe. 0 für eine fehlgeschlagene Aufgabe. Null, wenn Meshy die Abbuchung noch nicht lesen konnte.

created_at

integer

Zeitstempel der Erstellung der Aufgabe in Millisekunden.Format: `int64`

expires_at

integer

Zeitstempel des Ablaufs des Aufgabenergebnisses in Millisekunden. Null, wenn noch nicht abgeschlossen.Format: `int64`

finished_at

integer

Zeitstempel des Abschlusses der Aufgabe in Millisekunden. Null, wenn noch nicht abgeschlossen.Format: `int64`

id

string

erforderlich

Eindeutige Kennung der Aufgabe.

input

object

Die Aufgabeneingabe, wie Meshy sie zurückgibt.

output

object

Das Aufgabenergebnis. Null, bis die Aufgabe erfolgreich ist. Welche Felder gesetzt sind, hängt vom Aufgabentyp ab. Ein Feld, das die Aufgabe nicht erzeugt hat, ist null.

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

Herunterladbare URL zur laufenden Armatur im GLB-Format.

output.basic_animations.running_fbx_url

string

Herunterladbare URL zur Laufanimation im FBX-Format.

output.basic_animations.running_glb_url

string

Herunterladbare URL zur Laufanimation im GLB-Format.

output.basic_animations.walking_armature_glb_url

string

Herunterladbare URL zur gehenden Armatur im GLB-Format.

output.basic_animations.walking_fbx_url

string

Herunterladbare URL zur Gehanimation im FBX-Format.

output.basic_animations.walking_glb_url

string

Herunterladbare URL zur Gehanimation im GLB-Format.

output.depth_map_url

string

Herunterladbare URL zum Tiefenkartenbild. Nur Relief.

output.duration_ms

integer

Die Länge des Eingabevideos in Millisekunden, wie Meshy sie beim Erstellen der Aufgabe gemessen hat. Nur Video to Motion.

output.low_poly

object

Das gebackene Low-Poly-Modell, das eine Aufgabe zurückgibt, wenn die Anfrage add_low_poly auf true gesetzt hat. Senden Sie seine id als input_task_id an Retexture, um Farbe hinzuzufügen.

output.low_poly.id

string

Aufgaben-id des Low-Poly-Modells. Null, wenn der Status FAILED ist.

output.low_poly.model_urls

object

Herunterladbare URLs zu den Low-Poly-Modelldateien. glb ist immer vorhanden; fbx und usdz erscheinen, wenn low_poly_target_formats sie angefordert hat.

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

SUCCEEDED oder FAILED. Bei FAILED ist die übergeordnete Aufgabe dennoch erfolgreich, und Meshy erstattet die Low-Poly-Credits.

output.low_poly.task_error

object

Fehlerobjekt, das die Fehlermeldung enthält, wenn die Aufgabe fehlgeschlagen ist.

output.low_poly.task_error.message

string

Ausführliche Fehlermeldung.

output.low_poly.thumbnail_url

string

Herunterladbare URL zur untexturierten Bildvorschau des Low-Poly-Modells.

output.model_urls

object

Herunterladbare URLs zu den Modelldateien, eine pro Format, das die Aufgabe erzeugt hat. Model Edit liefert ein untexturiertes GLB. Relief kann ein leeres Objekt liefern, wenn es nur eine Tiefenkarte erzeugt hat.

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

Herunterladbare URL zur GLB-Datei von vor dem Remesh-Schritt, wenn save_pre_remeshed_model true war.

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

Herunterladbare URL zum GLB-Bewegungsclip mit 30 Bildern pro Sekunde. Nur Video to Motion.

output.processed_animation_fps_fbx_url

string

Herunterladbare URL zur FBX-Datei des change_fps-Post-Process. Nur Animation.

output.processed_armature_fbx_url

string

Herunterladbare URL zur Armature-FBX-Datei des extract_armature-Post-Process. Nur Animation.

output.processed_usdz_url

string

Herunterladbare URL zur USDZ-Datei des fbx2usdz-Post-Process. Nur Animation.

output.rigged_character_fbx_url

string

Herunterladbare URL zum geriggten Charakter im FBX-Format. Nur Rigging.

output.rigged_character_glb_url

string

Herunterladbare URL zum geriggten Charakter im GLB-Format. Nur Rigging.

output.target_polycount

integer

Die Polygonanzahl eines Smart-Topology-Modells.

output.texture_urls

object[]

Die Texturkarten des Modells. Leer, wenn die Aufgabe keine Texturen erstellt hat.

output.texture_urls[].base_color

string

Herunterladbare URL zur Base-Color-Map.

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

Herunterladbare URL zur Bildvorschau.

output.thumbnail_urls

object

Bildvorschauen von vier Seiten, wenn multi_view_thumbnails auf true gesetzt war.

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

Die Anzahl der vorangehenden Aufgaben. Nur aussagekräftig, wenn status PENDING ist.

progress

integer

Fortschritt der Aufgabe. 0, wenn sie nicht gestartet wurde, 100 bei Erfolg.

started_at

integer

Zeitstempel des Starts der Aufgabe, in Millisekunden. Null, wenn nicht gestartet.Format: `int64`

status

string

erforderlich

Mögliche Werte: `SUCCEEDED`

task_error

object

Der Grund, warum eine Aufgabe fehlgeschlagen ist. Null, außer wenn status FAILED ist.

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
      "image_url": "https://example.invalid/meshy/image-to-3d/input.png",
      "should_texture": false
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
          "glb": "https://example.invalid/meshy/image-to-3d/model.glb"
        },
        "texture_urls": [],
        "thumbnail_url": "https://example.invalid/meshy/image-to-3d/thumbnail.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "image-to-3d"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meshy/meshy-t3-preview-image-to-3d/code)

[Meshy T2.5](https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-t2-5/code)[Meshy T3 Preview](https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-t3-preview/code)
