---
url: https://docs.comfy.org/de/development/comfy-router/models/wan/happyhorse-1-0-i2v/code/
title: HappyHorse 1.0 I2V mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:24.224215+00:00
---

# HappyHorse 1.0 I2V mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/wan/happyhorse-1-0-i2v/code/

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



Wan

# HappyHorse 1.0 I2V mit Comfy Router verwenden

Seite kopierenSeite kopieren

Python-, TypeScript- und cURL-Snippets für Aufrufe von wan/happyhorse-1.0-i2v über HTTP mit Comfy Router, dazu Anfragefelder und Form des Ergebnisses

Seite kopierenSeite kopieren

API-Referenz für HappyHorse 1.0 I2V. HappyHorse 1.0 Bild zu Video animiert ein stehendes erstes Frame und rendert in einem Durchgang synchrones Audio. **Eingabe:** Bild, Text · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `wan/happyhorse-1.0-i2v` **Endpunkt:** `POST https://api.comfy.org/v2/models/wan/happyhorse-1.0-i2v`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "wan/happyhorse-1.0-i2v",
                {
                    "input": {
                        "prompt": "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
                        "media": [
                            {
                                "type": "first_frame",
                                "url": "https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png",
                            },
                        ],
                    },
                    "parameters": {
                        "resolution": "720P",
                        "duration": 5,
                    },
                },
            )
    
        print("video:", result["output"]["video_url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    type Result = { output: { video_url: string } };
    const result = await comfy.models.run<Result>("wan/happyhorse-1.0-i2v", {
      input: {
        prompt: "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
        media: [
          {
            type: "first_frame",
            url: "https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png",
          },
        ],
      },
      parameters: {
        resolution: "720P",
        duration: 5,
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.output.video_url);
    
    
    
    curl https://api.comfy.org/v2/models/wan/happyhorse-1.0-i2v \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"prompt\":\"the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady\",\"media\":[{\"type\":\"first_frame\",\"url\":\"https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png\"}]}, \"parameters\": {\"resolution\":\"720P\",\"duration\":5}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/wan/happyhorse-1.0-i2v/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird, sobald es bereit ist, aus diesem oder einem anderen Prozess abgeholt. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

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
                "wan/happyhorse-1.0-i2v",
                {
                    "input": {
                        "prompt": "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
                        "media": [
                            {
                                "type": "first_frame",
                                "url": "https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png",
                            },
                        ],
                    },
                    "parameters": {
                        "resolution": "720P",
                        "duration": 5,
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anforderung abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anforderung löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("video:", result["output"]["video_url"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    type Result = { output: { video_url: string } };
    const handle = await comfy.models.submit<Result>("wan/happyhorse-1.0-i2v", {
      input: {
        prompt: "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
        media: [
          {
            type: "first_frame",
            url: "https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png",
          },
        ],
      },
      parameters: {
        resolution: "720P",
        duration: 5,
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anforderung abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anforderung wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("video:", result.data.output.video_url);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/wan/happyhorse-1.0-i2v/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"prompt\":\"the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady\",\"media\":[{\"type\":\"first_frame\",\"url\":\"https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png\"}]}, \"parameters\": {\"resolution\":\"720P\",\"duration\":5}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/wan/happyhorse-1.0-i2v/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/wan/happyhorse-1.0-i2v/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

input

object

erforderlich

Geben Sie grundlegende Informationen ein, etwa Prompt-Wörter usw.

input.audio_url

string

Download-URL der Audiodatei. Unterstützte Formate: mp3 und wav. Kann nicht zusammen mit reference_video_urls verwendet werden.

input.img_url

string

URL des ersten Frames oder Base64-kodierte Daten. Erforderlich für die Modelle wan2.5-i2v-preview und wan2.6-i2v. Die i2v-Schreibweisen von happyhorse-1.x nehmen ihren ersten Frame NICHT hier entgegen: Sie nehmen ihn als Medienelement vom Typ first_frame (siehe media unten), und ein img_url-Body, der bei wan2.6-i2v funktioniert, wird vom Anbieter bei happyhorse-1.0-i2v und happyhorse-1.1-i2v abgelehnt. Auch die Schreibweisen wan2.7/wan3.0 nehmen ihre Referenz-Assets in media entgegen. Bildformate: JPEG, JPG, PNG, BMP, WEBP. Auflösung: 360-2000 Pixel. Dateigröße: max. 10MB.

input.media

object[]

Liste der Medien-Assets. Legt Referenzmaterialien (Bild, Audio, Video) für die Videogenerierung fest. Jedes Element enthält ein Feld type und ein Feld url. Dieses Feld gilt für jedes Modell, das von dieser Komponente bereitgestellt wird, und welche type-Werte ein bestimmtes Modell akzeptiert, und ob es seinen Bild- oder Videoeingang überhaupt hier statt in img_url oder reference_video_urls übergibt, variiert je nach Modell. Unterstützte type-Werte, je Modell:

  * wan2.7-i2v: first_frame, last_frame, driving_audio, first_clip. first_frame und last_frame: JPEG/JPG/PNG/BMP/WEBP, 240-8000 Pixel pro Seite, Seitenverhältnis zwischen 1:8 und 8:1, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,… URL. driving_audio (WAV/MP3, 2-30 Sekunden, höchstens 15MB) und first_clip (MP4/MOV, 2-10 Sekunden, 240-4096 Pixel pro Seite, höchstens 100MB): eine öffentliche HTTP/HTTPS-URL; eine Inline- data:-URL wird nicht akzeptiert.
  * wan2.7-r2v: first_frame (optional, max. 1), reference_image, reference_video. Mindestens eine reference_image oder reference_video ist erforderlich, und Referenzbilder plus Referenzvideos umfassen zusammen höchstens 5. first_frame und reference_image: JPEG/JPG/PNG/BMP/WEBP (kein Alphakanal), 240-8000 Pixel pro Seite, Seitenverhältnis zwischen 1:8 und 8:1, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,… URL. reference_video: eine öffentliche HTTP/HTTPS-URL; eine Inline-data:-URL wird nicht akzeptiert.
  * wan2.7-videoedit: video (genau 1, der zu bearbeitende Clip: MP4/MOV, 2-10 Sekunden, 240-4096 Pixel pro Seite, höchstens 100MB, eine öffentliche HTTP/HTTPS-URL; eine Inline-data:-URL wird nicht akzeptiert) plus optional 0 bis 4 reference_image (JPEG/JPG/PNG/BMP/WEBP, 240-8000 Pixel pro Seite, Seitenverhältnis zwischen 1:8 und 8:1, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,… URL).
  * wan3.0-video, wan3.0-video-prime: first_frame (max. 1), last_frame (max. 1), reference_image (max. 10), reference_video (max. 5 Clips, Gesamtdauer <= 15s), reference_audio (max. 5 Clips, Gesamtdauer <= 15s), file (max. 1, kann nicht mit link verwendet werden), link (max. 1, kann nicht mit file verwendet werden). Die Typen reference_*/file/link und first_frame/last_frame schließen sich innerhalb derselben Anfrage gegenseitig aus. Die Reihenfolge im Array bestimmt die Referenzreihenfolge der Assets im Prompt (Bild 1, Video 1, Audio 1, …). first_frame, last_frame und reference_image: JPEG/JPG/PNG/BMP/WEBP, 240-8000 Pixel pro Seite, Seitenverhältnis höchstens 8:1, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,… URL. reference_video, reference_audio, file und link: eine öffentliche HTTP/HTTPS-URL; eine Inline-data:-URL wird nicht akzeptiert.
  * happyhorse-1.0-i2v, happyhorse-1.1-i2v: nur first_frame, genau 1. Diese Schreibweisen nehmen ihren ersten Frame HIER entgegen und nicht in img_url. Mindestens 300x300 Pixel, Seitenverhältnis zwischen 1:2.5 und 2.5:1, JPEG/JPG/PNG/WEBP, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,… URL.
  * happyhorse-1.0-r2v, happyhorse-1.1-r2v: nur reference_image, 1 bis 9 davon. Dies ist der einzige Referenzeingang des Modells. Kürzeste Seite mindestens 400 Pixel, JPEG/JPG/PNG/WEBP, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,… URL. reference_video ist für diese Operation kein Eingabetyp.
  * happyhorse-1.0-video-edit: video (genau 1, der zu bearbeitende Clip: MP4/MOV, 3-60 Sekunden, längere Seite höchstens 4096 Pixel, kürzere Seite mindestens 360 Pixel, Seitenverhältnis zwischen 1:2.5 und 2.5:1, höchstens 100MB, eine öffentliche HTTP/HTTPS-URL; eine Inline-data:-URL wird nicht akzeptiert) plus optional 0 bis 5 reference_image (JPEG/JPG/PNG/WEBP, mindestens 300x300 Pixel, Seitenverhältnis zwischen 1:2.5 und 2.5:1, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,… URL).
  * happyhorse-1.0-t2v, happyhorse-1.1-t2v, wan2.7-t2v, wan2.6-t2v, wan2.5-t2v-preview: Text-zu-Video-Operationen. Ihre Partnerreferenzen dokumentieren keinen Medieneingang, daher lassen Sie dieses Feld ungesetzt.
  * wan2.5-i2v-preview, wan2.6-i2v, wan2.6-r2v: Diese Komponente führt für diese Schreibweisen kein Medienvokabular auf. wan2.5-i2v-preview und wan2.6-i2v nehmen ihren ersten Frame in img_url entgegen; wan2.6-r2v nimmt seine Referenzclips in reference_video_urls entgegen. Die oben genannten Anzahlen pro Modell sind Vorgaben des Partners, nicht dieses Schemas: Für media ist kein minItems/maxItems deklariert, weil die zulässigen Typen und ihre Obergrenzen je Modell variieren. Die Akzeptanz durch das Schema bedeutet nicht, dass der Anbieter die Anfrage akzeptiert. Und in die andere Richtung: Die oben genannten „höchstens 20MB“-Angaben pro Asset (die Obergrenze für die Bildeingänge, die einzigen Eingänge, die inline gesendet werden dürfen) sind die Obergrenze des Partners für das Asset, das er letztlich erhält, und sie gelten unverändert, wenn das Asset eine öffentliche URL ist, weil diese Bytes nie durch Comfy laufen. Eine Inline-data:{MIME_type};base64,… URL durchläuft dagegen Comfy und unterliegt ebenfalls einer Transport-Obergrenze: Ein Comfy-Router- POST-Body ist insgesamt auf 100 MiB begrenzt und wird darüber mit 413 beantwortet, und base64 vergrößert eine Payload um etwa 4/3, sodass ein einzelnes Inline-Asset über ungefähr 75 MB abgelehnt wird, bevor eine der hier genannten Partnerregeln überhaupt erreicht wird. Bei dieser Größe ein einzelnes Asset am eigenen des PartnersDie Obergrenze von 20 MB lässt sich für Inline-Daten bequem einhalten, daher greift bei einem einzelnen Asset die Partner-Regel. Bei mehreren Assets greift die Transport-Obergrenze, denn die 100-MiB-Grenze des Routers begrenzt die GESAMTE Anfrage und nicht jedes einzelne Element. Senden Sie alles, was nahe an diese Obergrenzen kommt, als öffentliche URL.



input.media[].type

string

erforderlich

Typ des Medien-AssetsMögliche Werte: `first_frame`, `last_frame`, `driving_audio`, `first_clip`, `reference_image`, `reference_video`, `reference_audio`, `video`, `file`, `link`

input.media[].url

string

erforderlich

URL der Mediendatei: eine öffentliche HTTP/HTTPS-URL oder, ausschließlich für die BILD-Eingaben, die die obige Beschreibung von `media` für die einzelnen Modelle auflistet: first_frame und last_frame bei wan2.7-i2v; first_frame und reference_image bei wan2.7-r2v; reference_image bei wan2.7-videoedit; first_frame, last_frame und reference_image bei wan3.0-video und wan3.0-video-prime; first_frame bei happyhorse-1.0-i2v und happyhorse-1.1-i2v; reference_image bei happyhorse-1.0-r2v und happyhorse-1.1-r2v; und reference_image bei happyhorse-1.0-video-edit, eine Inline-URL `data:{MIME_type};base64,...`. Keine Video-, Audio-, Datei- oder Link-Eingabe bei einem dieser Modelle akzeptiert eine Inline-data:-URL. Eine temporäre `oss://dashscope-instant`-URL aus dem eigenen Upload-Service des Partners oder (bei wan2.7-videoedit) eine `asset_id` aus dem Asset Center wird nur gegenüber dem Alibaba-Cloud-Konto aufgelöst, das sie hochgeladen hat; Comfy führt den Modellaufruf mit seinem eigenen Schlüssel aus und stellt keinen Upload-Weg bereit, daher ist eine eigene `oss://`-URL oder `asset_id` des Aufrufers keine unterstützte Eingabe. Dieses Feld validiert das URL-Schema nicht, daher wird ein solcher Wert unverändert an den Partner weitergegeben und hier nicht abgelehnt. Siehe die Beschreibung von `media` für die modellspezifischen Größen- und Pixelgrenzen sowie für die 100-MiB-Obergrenze für den Request-Body des Routers, die eine Inline-Nutzlast in der Summe begrenzt.

input.negative_prompt

string

Negative Prompt-Wörter werden verwendet, um Inhalte zu beschreiben, die Sie nicht im Videobild sehen möchten. Ab 500 Zeichen schneidet ein wan-Modell den Text ab, statt ihn abzulehnen. Er zählt zum selben Eingabe-Budget wie prompt.

input.prompt

string

Text-Prompt-Wörter. Unterstützt Chinesisch und Englisch. Überschreitet der Prompt seine eigene dokumentierte Länge, schneidet ein wan2.x-Modell ihn ab, statt ihn abzulehnen: 1.500 Zeichen bei wan2.5 und wan2.6 und 5.000 bei wan2.7. wan3.0-video und wan3.0-video-prime nehmen höchstens 20.000 Zeichen. Der Anbieter lehnt eine Anfrage ab, deren prompt und negative_prompt zusammen länger als etwa 60.850 Bytes UTF-8-Text sind (etwa 20.000 chinesische Zeichen), und antwortet mit InvalidParameter `Range of input length should be [1, 61440]`. Verwenden Sie bei wan2.6-r2v mit mehreren Referenzvideos ‘character1’, ‘character2’ usw., um Subjekte in der Reihenfolge der Referenzvideos zu benennen. Beispiel: „Character1 singt am Straßenrand, Character2 tanzt daneben“ Verwenden Sie im Referenzmodus von wan3.0-video ‘Image 1’, ‘Video 1’, ‘Audio 1’ usw., um Medien-Assets in der entsprechenden Reihenfolge innerhalb des media-Arrays zu benennen.

input.reference_video_urls

string[]

Referenzvideo-URLs nur für das Modell wan2.6-r2v. Array aus 1-3 Video-URLs. Eingabebeschränkungen:

  * Format: mp4, mov
  * Anzahl: 1-3 Videos
  * Länge eines einzelnen Videos: 2-30 Sekunden
  * Dateigröße einer einzelnen Datei: max. 30MB
  * Nicht zusammen mit audio_url verwendbar Referenzdauer: Ein einzelnes Video max. 5 s, zwei Videos max. 2,5 s jeweils, drei Videos entsprechend weniger. Abrechnung: Basierend auf der tatsächlich verwendeten Referenzdauer.



input.template

string

Name der Videoeffekt-Vorlage. Optional. Derzeit unterstützt: squish, flying, carousel. Bei Verwendung wird der Parameter prompt ignoriert.

model

string

Die ID des aufzurufenden Modells. Auf dieser Komponente NICHT eingeschränkt: Comfy Router füllt sie aus dem Pfadsegment `{model}` von `POST /v2/models/wan/{model}`, daher lässt ein Router-Aufrufer sie weg. Ein direkter v1-Aufruf von `POST /proxy/wan/api/v1/services/aigc/video-generation/video-synthesis` MUSS sie angeben, und die Enum der akzeptierten Schreibweisen befindet sich auf der eigenen Komponente dieser Operation, `WanVideoGenerationRequest`.

parameters

object

Video-Verarbeitungsparameter

parameters.audio

boolean

Standard:"true"

Ob dem Video Audio hinzugefügt wird. Wird nur für wan3.0-video und wan3.0-video-prime unterstützt; für die anderen wan-Modelle dokumentiert der Anbieter keinen solchen Schalter.

parameters.audio_setting

string

Standard:"\"auto\""

Video-Audio-Einstellung für das Modell wan2.7-videoedit.

  * auto (Standard): Das Modell entscheidet intelligent anhand des Prompt-Inhalts
  * origin: Original-Audio aus dem Eingabevideo zwangsweise beibehalten Mögliche Werte: `auto`, `origin`



parameters.duration

integer

Standard:"5"

Die Dauer des generierten Videos in Sekunden:

  * wan2.5-Modelle: 5 oder 10 Sekunden
  * wan2.6-t2v, wan2.6-i2v: 5, 10 oder 15 Sekunden
  * wan2.6-r2v: nur 5 oder 10 Sekunden (keine 15-s-Unterstützung)
  * wan2.7-i2v, wan2.7-t2v: Ganzzahl in [2, 15]
  * wan2.7-r2v, wan2.7-videoedit: Ganzzahl in [2, 10]
  * wan3.0-video: Ganzzahl in [2, 30] ohne Video-Eingabe; mit Video-Eingabe darf die Summe aus Eingabevideo-Dauer und Ausgabevideo-Dauer 30 Sekunden nicht überschreiten; -1 aktiviert den intelligenten Dauer-Modus, in dem das Modell eine passende Dauer wählt Dieser Proxy gibt 400 für eine Dauer außerhalb von [-1, 30] zurück. Bereich: `-1` bis `30`



parameters.prompt_extend

boolean

Standard:"true"

Ist die intelligente Prompt-Umschreibung aktiviert. Standardwert ist true

parameters.ratio

string

Seitenverhältnis des generierten Videos. Nur für wan2.7- und wan3.0-Modelle. Bei wan2.7-Modellen wird der Standardwert anhand der Auflösungsstufe festgelegt, wenn kein Wert angegeben wird. Bei wan3.0-video empfiehlt adaptive (der Standard) automatisch ein passendes Seitenverhältnis basierend auf den Proportionen und der Absicht des Eingabemediums.Mögliche Werte: `adaptive`, `16:9`, `9:16`, `1:1`, `4:3`, `3:4`

parameters.resolution

string

Auflösungsstufe. Die unterstützten Werte variieren je nach Modell:

  * wan2.5-i2v-preview: 480P, 720P, 1080P
  * wan2.6-Modelle (t2v, i2v, r2v): nur 720P, 1080P (kein 480P-Support)
  * wan2.7-Modelle (i2v, t2v, r2v, videoedit): 720P, 1080P (Standard 1080P)
  * wan3.0-video, wan3.0-video-prime: 480P, 720P, 1080P (upstream Standard 1080P)
  * happyhorse-1.0-* (t2v, i2v, r2v, video-edit): 720P, 1080P
  * happyhorse-1.1-* (t2v, i2v, r2v): 480P, 720P, 1080P Dieser Proxy lehnt Video-Generierungsanfragen ab, die weder resolution noch size angeben, weil die Auflösungsstufe den Abrechnungssatz bestimmt. Er wandelt resolution vor der Prüfung in Großbuchstaben um und reicht den in Großbuchstaben umgewandelten Wert weiter, gibt 400 für einen Wert außerhalb dieser Enumeration zurück und gibt 400 für 480P zurück (ob als resolution oder als size mit 480P gesendet) bei den oben aufgeführten Modellen wan2.6, wan2.7 und happyhorse-1.0, für die kein 480P-Support besteht. Mögliche Werte: `480P`, `720P`, `1080P`



parameters.seed

integer

Seed für Zufallszahlen, steuert die Zufälligkeit des vom Modell generierten InhaltsBereich: `0` bis `2147483647`

parameters.shot_type

string

Standard:"\"single\""

Intelligente Multi-Linsen-Steuerung. Nur aktiv, wenn prompt_extend aktiviert ist. Für wan2.6- und wan2.7-r2v-Modelle.

  * single: Video mit einer einzigen Aufnahme (Standard)
  * multi: Video mit mehreren Aufnahmen Mögliche Werte: `multi`, `single`



parameters.size

string

Videoauflösung im Format Breite _Höhe. Die unterstützten Auflösungen variieren je nach Modell: Für wan2.5 T2V: Größen 480P (480_ 832, 832 _480, 624_ 624), 720P, 1080P Für wan2.6 T2V/R2V (kein 480P): 720P: 1280 _720, 720_ 1280, 960 _960, 1088_ 832, 832 _1088 1080P: 1920_ 1080, 1080 _1920, 1440_ 1440, 1632 _1248, 1248_ 1632 Wenn sowohl size als auch resolution gesendet werden, wählt size die abgerechnete Stufe, und resolution muss weiterhin ein Wert sein, den dieser Proxy für das Modell akzeptiert. Eine size mit 480P gibt bei jedem Modell 400 zurück, das die Beschreibung von resolution als Modell ohne 480P aufführt.

parameters.watermark

boolean

Standard:"false"

Ob ein Wasserzeichen-Logo hinzugefügt wird; das Wasserzeichen befindet sich in der unteren rechten Ecke

Generiert aus dem Schema, das der Router unter `GET /v2/models/wan/happyhorse-1.0-i2v/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

output

object

erforderlich

output.actual_prompt

string

Tatsächlicher Prompt nach intelligenter Umschreibung (für Video-Aufgaben)

output.check_audio

string

Audio-URL für I2V-Aufgaben mit Audiogenerierung

output.code

string

Der Fehlercode für die fehlgeschlagene Anfrage (wird nicht zurückgegeben, wenn die Anfrage erfolgreich war)

output.end_time

string

Abschlusszeit der Aufgabe

output.message

string

Detaillierte Informationen zur fehlgeschlagenen Anfrage (wird nicht zurückgegeben, wenn die Anfrage erfolgreich war)

output.orig_prompt

string

Ursprünglicher Eingabe-Prompt (für Video-Aufgaben)

output.results

object[]

Liste der Aufgabenergebnisse für Bildgenerierungsaufgaben

output.results[].actual_prompt

string

Tatsächlicher Prompt nach intelligenter Umschreibung (falls aktiviert)

output.results[].code

string

Fehlercode des Bildes (wird zurückgegeben, wenn einige Aufgaben fehlschlagen)

output.results[].message

string

Fehlerinformationen zum Bild (wird zurückgegeben, wenn einige Aufgaben fehlschlagen)

output.results[].orig_prompt

string

Ursprünglicher Eingabe-Prompt

output.results[].url

string

URL-Adresse des generierten Bildes

output.scheduled_time

string

Ausführungszeit der Aufgabe

output.submit_time

string

Übermittlungszeit der Aufgabe

output.task_id

string

erforderlich

Aufgaben-ID

output.task_metrics

object

Statistik der Aufgabenergebnisse für Bildgenerierungsaufgaben

output.task_metrics.FAILED

integer

Anzahl fehlgeschlagener Aufgaben

output.task_metrics.SUCCEEDED

integer

Anzahl erfolgreicher Aufgaben

output.task_metrics.TOTAL

integer

Gesamtzahl der Aufgaben

output.task_status

string

erforderlich

AufgabenstatusMögliche Werte: `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELED`, `UNKNOWN`

output.video_url

string

Video-URL für abgeschlossene Video-Generierungsaufgaben. Gültigkeitsdauer des Links: 24 Stunden

request_id

string

erforderlich

Eindeutige Kennung der Anfrage

usage

object

Statistik der Ausgabeinformationen. Es werden nur erfolgreiche Ergebnisse gezählt

usage.SR

integer

Auflösungsstufe des Videos (I2V- und wan3.0-video-Aufgaben)

usage.duration

number

Dauer des generierten Videos in Sekunden (I2V- und wan3.0-video-Aufgaben)

usage.fps

integer

Bildrate des generierten Videos (wan3.0-video-Aufgaben)

usage.image_count

integer

Anzahl der generierten Bilder (T2I- und I2I-Aufgaben)

usage.input_video_duration

number

Dauer des Eingabevideos in Sekunden, 0.0 wenn kein Video als Eingabe vorliegt (wan3.0-video-Aufgaben)

usage.output_video_duration

number

Dauer des Ausgabevideos in Sekunden (wan3.0-video-Aufgaben)

usage.ratio

string

Seitenverhältnis des generierten Videos, z. B. 16:9 (wan3.0-video-Aufgaben)

usage.size

string

Bildauflösung (T2I- und I2I-Aufgaben)

usage.video_count

integer

Anzahl der generierten Videos (T2V-Aufgaben)

usage.video_duration

number

Dauer des generierten Videos in Sekunden (T2V-Aufgaben)

usage.video_ratio

string

Auflösungsverhältnis des Videos (T2V-Aufgaben)

code

string

Fehlercode für eine fehlgeschlagene Anfrage, angegeben auf der ROOT-Ebene des Envelope statt unter `output` (wird nicht zurückgegeben, wenn die Anfrage erfolgreich war).

message

string

Detaillierte Informationen zu einer fehlgeschlagenen Anfrage, angegeben auf der ROOT-Ebene des Envelope statt unter `output` (wird nicht zurückgegeben, wenn die Anfrage erfolgreich war). Lesen Sie dies, bevor Sie auf `output.message` zurückgreifen.

## Beispiele

### Eingaben
    
    
    {
      "input": {
        "prompt": "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
        "media": [
          {
            "type": "first_frame",
            "url": "https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png"
          }
        ]
      },
      "parameters": {
        "resolution": "720P",
        "duration": 5
      }
    }
    

### Ausgaben
    
    
    {
      "output": {
        "task_id": "0385dc79-5ff8-4d82-bcb6-7c1a9f2e4d60",
        "task_status": "SUCCEEDED",
        "submit_time": "2027-01-01T00:00:00.000Z",
        "scheduled_time": "2027-01-01T00:00:01.000Z",
        "end_time": "2027-01-01T00:01:04.000Z",
        "orig_prompt": "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady",
        "actual_prompt": "the robot lowers its raised arm and steps toward the camera, the flat orange backdrop holds steady, smooth studio lighting, subtle camera push in",
        "video_url": "https://.../generated.mp4"
      },
      "request_id": "7574ee8f-38a3-4b1e-9280-11c33ab46e51",
      "usage": {
        "SR": 720,
        "duration": 5
      }
    }
    

Die Video-URL ist 24 Stunden lang gültig. Laden Sie das Video rechtzeitig herunter, wenn Sie es behalten möchten.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/wan/happyhorse-1-0-i2v/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/wan/happyhorse-1-0-i2v/code)

[Video Remix](https://docs.comfy.org/de/development/comfy-router/models/viggle/video-remix/code)[HappyHorse 1.0 R2V](https://docs.comfy.org/de/development/comfy-router/models/wan/happyhorse-1-0-r2v/code)
