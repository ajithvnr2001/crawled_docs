---
url: https://docs.comfy.org/de/development/comfy-router/models/meshy/video-to-motion/code/
title: Video To Motion mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:53.970011+00:00
---

# Video To Motion mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/meshy/video-to-motion/code/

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

# Video To Motion mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie meshy/video-to-motion über Comfy Router auf: Endpunkt, Anfrageform und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `meshy/video-to-motion`, bereitgestellt von Comfy Router von Meshy. **Eingabe:** Video · **Ausgabe:** 3D

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `meshy/video-to-motion` **Endpunkt:** `POST https://api.comfy.org/v2/models/meshy/video-to-motion`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    with Comfy() as client:
        result = client.models.run(
            "meshy/video-to-motion",
            {
                "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const { data } = await comfy.models.run("meshy/video-to-motion", {
      video_url: "https://example.invalid/meshy/video-to-motion/dance.mp4",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meshy/video-to-motion \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"video_url\": \"https://example.invalid/meshy/video-to-motion/dance.mp4\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/meshy/video-to-motion/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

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
                "meshy/video-to-motion",
                {
                    "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Pollen, bis die Anfrage abgeschlossen ist, und dabei jeweils die vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    const handle = await comfy.models.submit("meshy/video-to-motion", {
      video_url: "https://example.invalid/meshy/video-to-motion/dance.mp4",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Pollen, bis die Anfrage abgeschlossen ist, und dabei jeweils die vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/meshy/video-to-motion/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"video_url\": \"https://example.invalid/meshy/video-to-motion/dance.mp4\"}"
    
    # 2. Pollen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meshy/video-to-motion/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/meshy/video-to-motion/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

video_url

string

erforderlich

Eine öffentliche http- oder https-URL des Videos oder eine Daten-URI davon. Meshy berechnet 5 Credits pro Videosekunde, gerundet auf die nächste Credit.

Generiert aus dem Schema, das Router unter `GET /v2/models/meshy/video-to-motion/openapi.json` bereitstellt: dasselbe Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

consumed_credits

integer

Meshy-Credits, die die Aufgabe verbraucht hat. 0 bei einer fehlgeschlagenen Aufgabe. Null, wenn Meshy die Abbuchung noch nicht auslesen konnte.

created_at

integer

Zeitstempel, wann die Aufgabe erstellt wurde, in Millisekunden.Format: `int64`

expires_at

integer

Zeitstempel, wann das Aufgabenergebnis abläuft, in Millisekunden. Null, wenn die Aufgabe nicht abgeschlossen ist.Format: `int64`

finished_at

integer

Zeitstempel, wann die Aufgabe abgeschlossen wurde, in Millisekunden. Null, wenn die Aufgabe nicht abgeschlossen ist.Format: `int64`

id

string

erforderlich

Eindeutige Kennung der Aufgabe.

input

object

Die Eingabe der Aufgabe, so wie Meshy sie zurückspiegelt.

output

object

Das Ergebnis der Aufgabe. Null, bis die Aufgabe erfolgreich ist. Welche Felder gesetzt sind, hängt vom Aufgabentyp ab. Ein Feld, das die Aufgabe nicht erzeugt hat, ist null.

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

Herunterladbare URL zum Tiefenkartenbild. Nur Relief.

output.duration_ms

integer

Die Länge des Eingabevideos in Millisekunden, so wie Meshy sie beim Erstellen der Aufgabe gemessen hat. Nur Video to Motion.

output.low_poly

object

Das gebackene Low-Poly-Modell, das eine Aufgabe zurückgibt, wenn die Anfrage add_low_poly true gesetzt hat. Senden Sie dessen id als input_task_id an Retexture, um Farbe hinzuzufügen.

output.low_poly.id

string

Task-ID des Low-Poly-Modells. Null, wenn der Status FAILED ist.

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

Herunterladbare URL zur untexturierten Bildvorschau des Low-Poly-Modells.

output.model_urls

object

Herunterladbare URLs zu den Modelldateien, eine pro Format, das die Aufgabe erzeugt hat. Model Edit liefert eine untexturierte GLB. Relief kann ein leeres Objekt liefern, wenn es nur eine Tiefenkarte erzeugt hat.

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

Herunterladbare URL zum GLB-Bewegungsclip mit 30 Bildern pro Sekunde. Nur bei Video to Motion.

output.processed_animation_fps_fbx_url

string

Herunterladbare URL zur FBX-Datei der Nachbearbeitung change_fps. Nur bei Animation.

output.processed_armature_fbx_url

string

Herunterladbare URL zur FBX-Datei der Armatur aus der Nachbearbeitung extract_armature. Nur bei Animation.

output.processed_usdz_url

string

Herunterladbare URL zur USDZ-Datei der Nachbearbeitung fbx2usdz. Nur bei Animation.

output.rigged_character_fbx_url

string

Herunterladbare URL zum geriggten Charakter im FBX-Format. Nur bei Rigging.

output.rigged_character_glb_url

string

Herunterladbare URL zum geriggten Charakter im GLB-Format. Nur bei Rigging.

output.target_polycount

integer

Die Polygonanzahl eines Modells mit Smart Topology.

output.texture_urls

object[]

Die Texturmaps des Modells. Leer, wenn die Aufgabe keine Texturen erzeugt hat.

output.texture_urls[].base_color

string

Herunterladbare URL zur Grundfarbkarte.

output.texture_urls[].emission

string

Herunterladbare URL zur Emissionskarte.

output.texture_urls[].metallic

string

Herunterladbare URL zur Metallic-Karte.

output.texture_urls[].metallic_roughness

string

Herunterladbare URL zur kombinierten Metallic- und Rauheitskarte.

output.texture_urls[].normal

string

Herunterladbare URL zur Normal-Map.

output.texture_urls[].roughness

string

Herunterladbare URL zur Rauheitskarte.

output.thumbnail_url

string

Herunterladbare URL zur Bildvorschau.

output.thumbnail_urls

object

Vorschaubilder von vier Seiten, wenn multi_view_thumbnails wahr war.

output.thumbnail_urls.back

string

Herunterladbare URL zur hinteren Bildvorschau.

output.thumbnail_urls.front

string

Herunterladbare URL zur vorderen Bildvorschau.

output.thumbnail_urls.left

string

Herunterladbare URL zur linken Bildvorschau.

output.thumbnail_urls.right

string

Herunterladbare URL zur rechten Bildvorschau.

preceding_tasks

integer

Die Anzahl der vorangehenden Aufgaben. Nur aussagekräftig, wenn status PENDING ist.

progress

integer

Fortschritt der Aufgabe. 0, wenn nicht gestartet, 100 bei Erfolg.

started_at

integer

Zeitstempel des Aufgabenstarts in Millisekunden. Null, wenn nicht gestartet.Format: `int64`

status

string

erforderlich

Mögliche Werte: `SUCCEEDED`

task_error

object

Der Grund, warum eine Aufgabe fehlgeschlagen ist. Null, außer status ist FAILED.

task_error.code

string

Der Fehlercode.

task_error.doc_url

string

Eine Verknüpfung zur Dokumentation des Fehlers.

task_error.message

string

Ausführliche Fehlermeldung.

task_error.type

string

Der Fehlertyp.

type

string

Typ der Aufgabe, zum Beispiel model-edit.

## Beispiele

### Eingaben
    
    
    {
      "video_url": "https://example.invalid/meshy/video-to-motion/dance.mp4"
    }
    

### Ausgaben
    
    
    {
      "consumed_credits": 21,
      "created_at": 1796421600000,
      "expires_at": 1796680890000,
      "finished_at": 1796421690000,
      "id": "019ae4c1-7d2a-7b10-8c4e-5a9f3d2b6e18",
      "output": {
        "duration_ms": 4200,
        "motion_format": "glb",
        "motion_url": "https://example.invalid/meshy/video-to-motion/motion.glb"
      },
      "preceding_tasks": 0,
      "progress": 100,
      "started_at": 1796421605000,
      "status": "SUCCEEDED",
      "task_error": null,
      "type": "video-to-motion"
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/meshy/video-to-motion/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/meshy/video-to-motion/code)

[Rigging](https://docs.comfy.org/de/development/comfy-router/models/meshy/rigging/code)[MiniMax H3 Image Highspeed](https://docs.comfy.org/de/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)
