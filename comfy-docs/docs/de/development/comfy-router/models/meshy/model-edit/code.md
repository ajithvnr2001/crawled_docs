---
url: https://docs.comfy.org/de/development/comfy-router/models/meshy/model-edit/code/
title: Model Edit mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:30.566018+00:00
---

# Model Edit mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meshy/model-edit/code/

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

# Model Edit mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie meshy/model-edit über Comfy Router auf: Endpunkt, Form der Anfrage und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `meshy/model-edit`, bereitgestellt von Comfy Router von Meshy. **Eingabe:** Text, Bild, 3D · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `meshy/model-edit` **Endpunkt:** `POST https://api.comfy.org/v2/models/meshy/model-edit`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "meshy/model-edit",
            {
                "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
                "prompt": "Make the cube taller.",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("meshy/model-edit", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      prompt: "Make the cube taller.",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/model-edit \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\", \"prompt\": \"Make the cube taller.\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meshy/model-edit/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Auslieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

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
                "meshy/model-edit",
                {
                    "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
                    "prompt": "Make the cube taller.",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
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
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("meshy/model-edit", {
      input_task_id: "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      prompt: "Make the cube taller.",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meshy/model-edit/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input_task_id\": \"019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07\", \"prompt\": \"Make the cube taller.\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/model-edit/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/meshy/model-edit/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input_task_id

string

Die ID einer erfolgreich abgeschlossenen, untexturierten Meshy-Aufgabe, etwa einer Text to 3D-Vorschauaufgabe, einer Image to 3D-Aufgabe mit should_texture false, einer Remesh-Aufgabe oder einer früheren Model Edit-Aufgabe. Erforderlich, wenn model_url nicht angegeben ist.

model_url

string

Eine öffentliche URL, deren Pfad auf .glb endet (höchstens 400 MB), oder eine Data-URI einer GLB-Datei (höchstens 100 MB). Das Modell muss untexturiert und wasserdicht sein, ohne Draco-Komprimierung. Erforderlich, wenn input_task_id nicht angegeben ist.

prompt

string

erforderlich

Ein Satz, der die Änderung beschreibt, höchstens 600 Zeichen.

reference_image_urls

string[]

Bis zu 5 Referenzbilder, jeweils eine öffentliche URL oder eine Data-URI eines PNG-, JPEG- oder WebP-Bildes mit höchstens 20 MB.

selection_face_indices

integer[]

Die Indizes der zu bearbeitenden Flächen. Lassen Sie es weg, um das gesamte Modell zu bearbeiten.

Generiert aus dem Schema, das Router unter `GET /v2/models/meshy/model-edit/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

consumed_credits

integer

Die Credits, die der Task verbraucht hat. 0 bei einem fehlgeschlagenen Task. Null, wenn Meshy die Abbuchung noch nicht lesen konnte.

created_at

integer

Zeitstempel des Zeitpunkts, an dem der Task erstellt wurde, in Millisekunden.Format: `int64`

expires_at

integer

Zeitstempel des Zeitpunkts, an dem das Task-Ergebnis abläuft, in Millisekunden. Null, wenn der Task nicht abgeschlossen ist.Format: `int64`

finished_at

integer

Zeitstempel des Zeitpunkts, an dem der Task abgeschlossen wurde, in Millisekunden. Null, wenn der Task nicht abgeschlossen ist.Format: `int64`

id

string

erforderlich

Eindeutige Kennung des Tasks.

input

object

Die Task-Eingabe, wie Meshy sie zurückspiegelt.

output

object

Das Task-Ergebnis. Null, bis der Task erfolgreich ist. Welche Felder gesetzt sind, hängt vom Task-Typ ab. Ein Feld, das der Task nicht erzeugt hat, ist null.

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

Herunterladbare URL zum Tiefenkarten-Bild. Nur Relief.

output.duration_ms

integer

Die Länge des Eingabevideos in Millisekunden, wie Meshy sie beim Erstellen des Tasks gemessen hat. Nur Video to Motion.

output.low_poly

object

Das gebackene Low-Poly-Modell, das ein Task zurückgibt, wenn die Anfrage add_low_poly true setzt. Senden Sie seine id als input_task_id an Retexture, um Farbe hinzuzufügen.

output.low_poly.id

string

Task-ID des Low-Poly-Modells. Null, wenn status FAILED ist.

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

SUCCEEDED oder FAILED. Bei FAILED ist der übergeordnete Task trotzdem erfolgreich und Meshy erstattet die Low-Poly-Credits.

output.low_poly.task_error

object

Fehlerobjekt, das die Fehlermeldung enthält, wenn der Task fehlgeschlagen ist.

output.low_poly.task_error.message

string

Ausführliche Fehlermeldung.

output.low_poly.thumbnail_url

string

Herunterladbare URL zur untexturierten Bildvorschau des Low-Poly-Modells.

output.model_urls

object

Herunterladbare URLs zu den Modelldateien, eine pro Format, das der Task erstellt hat. Model Edit liefert eine untexturierte GLB. Relief kann ein leeres Objekt liefern, wenn es nur eine Tiefenkarte erstellt hat.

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

URL zum Herunterladen der GLB-Bewegungssequenz mit 30 Bildern pro Sekunde. Nur Video to Motion.

output.processed_animation_fps_fbx_url

string

URL zum Herunterladen der FBX-Datei des change_fps-Nachverarbeitungsschritts. Nur Animation.

output.processed_armature_fbx_url

string

URL zum Herunterladen der Armature-FBX-Datei des extract_armature-Nachverarbeitungsschritts. Nur Animation.

output.processed_usdz_url

string

URL zum Herunterladen der USDZ-Datei des fbx2usdz-Nachverarbeitungsschritts. Nur Animation.

output.rigged_character_fbx_url

string

URL zum Herunterladen des geriggten Charakters im FBX-Format. Nur Rigging.

output.rigged_character_glb_url

string

URL zum Herunterladen des geriggten Charakters im GLB-Format. Nur Rigging.

output.target_polycount

integer

Die Polygonanzahl eines Smart Topology-Modells.

output.texture_urls

object[]

Die Texturmaps des Modells. Leer, wenn die Aufgabe keine Texturen erstellt hat.

output.texture_urls[].base_color

string

URL zum Herunterladen der Basisfarben-Map.

output.texture_urls[].emission

string

URL zum Herunterladen der Emissions-Map.

output.texture_urls[].metallic

string

URL zum Herunterladen der Metallic-Map.

output.texture_urls[].metallic_roughness

string

URL zum Herunterladen der kombinierten Metallic- und Rauheits-Map.

output.texture_urls[].normal

string

URL zum Herunterladen der Normal-Map.

output.texture_urls[].roughness

string

URL zum Herunterladen der Rauheits-Map.

output.thumbnail_url

string

URL zum Herunterladen der Bildvorschau.

output.thumbnail_urls

object

Bildvorschauen aus vier Richtungen, wenn multi_view_thumbnails wahr war.

output.thumbnail_urls.back

string

URL zum Herunterladen der Bildvorschau von hinten.

output.thumbnail_urls.front

string

URL zum Herunterladen der Bildvorschau von vorne.

output.thumbnail_urls.left

string

URL zum Herunterladen der Bildvorschau von links.

output.thumbnail_urls.right

string

URL zum Herunterladen der Bildvorschau von rechts.

preceding_tasks

integer

Die Anzahl der vorhergehenden Aufgaben. Nur aussagekräftig, wenn der Status PENDING ist.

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

Ein Hyperlink zur Dokumentation für den Fehler.

task_error.message

string

Ausführliche Fehlermeldung.

task_error.type

string

Der Fehlertyp.

type

string

Typ der Aufgabe, wie etwa model-edit.

## Beispiele

### Eingaben
    
    
    {
      "input_task_id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      "prompt": "Make the cube taller."
    }
    

### Ausgaben
    
    
    {
      "consumed_credits": 20,
      "created_at": 1796421600000,
      "expires_at": 1796680872000,
      "finished_at": 1796421672000,
      "id": "019ad9e2-5b7c-7a41-9c3e-2f8d6b1a4e07",
      "output": {
        "model_urls": {
          "glb": "https://example.invalid/meshy/model-edit/model.glb"
        },
        "thumbnail_url": "https://example.invalid/meshy/model-edit/preview.png"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "model-edit"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meshy/model-edit/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meshy/model-edit/code)

[Meshy T3 Preview](https://docs.comfy.org/de/development/comfy-router/models/meshy/meshy-t3-preview/code)[Relief](https://docs.comfy.org/de/development/comfy-router/models/meshy/relief/code)
