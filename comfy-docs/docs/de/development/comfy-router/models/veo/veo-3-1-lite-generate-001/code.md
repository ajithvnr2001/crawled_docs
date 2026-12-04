---
url: https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-lite-generate-001/code/
title: Veo 3.1 Lite Generate 001 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:23.336180+00:00
---

# Veo 3.1 Lite Generate 001 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-lite-generate-001/code/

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



Veo

# Veo 3.1 Lite Generate 001 mit Comfy Router verwenden

Seite kopierenSeite kopieren

veo/veo-3.1-lite-generate-001 über Comfy Router aufrufen: Endpoint, Anfrageform und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `veo/veo-3.1-lite-generate-001`, bereitgestellt von Comfy Router aus Veo. **Eingabe:** Text, Bild, Video · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `veo/veo-3.1-lite-generate-001` **Endpunkt:** `POST https://api.comfy.org/v2/models/veo/veo-3.1-lite-generate-001`

  * Auf das Ergebnis warten

  * In die Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "veo/veo-3.1-lite-generate-001",
            {
                "instances": [
                    {
                        "prompt": "a single red maple leaf falling onto still water, slow motion",
                    },
                ],
                "parameters": {
                    "durationSeconds": 4,
                    "generateAudio": False,
                    "sampleCount": 1,
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("veo/veo-3.1-lite-generate-001", {
      instances: [
        {
          prompt: "a single red maple leaf falling onto still water, slow motion",
        },
      ],
      parameters: {
        durationSeconds: 4,
        generateAudio: false,
        sampleCount: 1,
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/veo/veo-3.1-lite-generate-001 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"instances\": [{\"prompt\":\"a single red maple leaf falling onto still water, slow motion\"}], \"parameters\": {\"durationSeconds\":4,\"generateAudio\":false,\"sampleCount\":1}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/veo/veo-3.1-lite-generate-001/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wird, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "veo/veo-3.1-lite-generate-001",
                {
                    "instances": [
                        {
                            "prompt": "a single red maple leaf falling onto still water, slow motion",
                        },
                    ],
                    "parameters": {
                        "durationSeconds": 4,
                        "generateAudio": False,
                        "sampleCount": 1,
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("veo/veo-3.1-lite-generate-001", {
      instances: [
        {
          prompt: "a single red maple leaf falling onto still water, slow motion",
        },
      ],
      parameters: {
        durationSeconds: 4,
        generateAudio: false,
        sampleCount: 1,
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, dabei das von der jeweiligen Antwort genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/veo/veo-3.1-lite-generate-001/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"instances\": [{\"prompt\":\"a single red maple leaf falling onto still water, slow motion\"}], \"parameters\": {\"durationSeconds\":4,\"generateAudio\":false,\"sampleCount\":1}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, dabei die Retry-After-Sekunden jeder Antwort abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veo/veo-3.1-lite-generate-001/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange der Lauf noch läuft.
    curl https://api.comfy.org/v2/models/veo/veo-3.1-lite-generate-001/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

instances

object[]

instances[].cameraControl

string

Typ der Kamerabewegung. Erfordert, dass ein Bild bereitgestellt wird.Mögliche Werte: `fixed`, `pan_left`, `pan_right`, `tilt_up`, `tilt_down`, `truck_left`, `truck_right`, `pedestal_up`, `pedestal_down`, `push_in`, `pull_out`

instances[].image

object

Optionales Bild für das erste Frame, das die Videogenerierung steuert

instances[].image.bytesBase64Encoded

string (byte)

Base64-kodierte BilddatenFormat: `byte`

instances[].image.gcsUri

string

Cloud Storage URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird ein `gs://`-URI (oder dessen Form `https://storage.googleapis.com`), der einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen `POST /customers/storage`-Präfix oder ist ein Video, das eine frühere Veo-Generierung für Sie geschrieben hat.

instances[].image.mimeType

string

MIME-Typ des Bildes (image/jpeg oder image/png)Mögliche Werte: `image/jpeg`, `image/png`

instances[].lastFrame

object

Optionales Bild für das letzte Frame. Wird zusammen mit image verwendet, um ein Video zwischen erstem und letztem Frame zu generieren. Wird von Veo 3.0+-Modellen unterstützt.

instances[].lastFrame.bytesBase64Encoded

string (byte)

Base64-kodierte BilddatenFormat: `byte`

instances[].lastFrame.gcsUri

string

Cloud Storage URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird ein `gs://`-URI (oder dessen Form `https://storage.googleapis.com`), der einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen `POST /customers/storage`-Präfix oder ist ein Video, das eine frühere Veo-Generierung für Sie geschrieben hat.

instances[].lastFrame.mimeType

string

MIME-Typ des Bildes (image/jpeg oder image/png)Mögliche Werte: `image/jpeg`, `image/png`

instances[].mask

object

Optionale Maskierung für die Videobearbeitung. Wird auf das Eingabevideo angewendet.

instances[].mask.bytesBase64Encoded

string (byte)

Base64-kodierte MaskierungsbytesFormat: `byte`

instances[].mask.gcsUri

string

Cloud Storage URI der Maskierungsdatei. Bei einer Nicht-BYOK-Anfrage wird ein `gs://`-URI (oder dessen Form `https://storage.googleapis.com`), der einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen `POST /customers/storage`-Präfix oder ist ein Video, das eine frühere Veo-Generierung für Sie geschrieben hat.

instances[].mask.maskMode

string

Wie die Maskierung angewendet wirdMögliche Werte: `insert`, `remove`, `remove_static`, `outpaint`

instances[].mask.mimeType

string

MIME-Typ der Maskierung (image/png, image/jpeg, image/webp oder Videoformate)

instances[].prompt

string

erforderlich

Textbeschreibung des zu generierenden Videos

instances[].referenceImages

object[]

Optionale Referenzbilder, die die Videogenerierung steuern. Unterstützt bis zu 3 Asset-Bilder oder 1 Stilbild. Wird von Veo 3.1-Modellen (Vorschau) unterstützt.

instances[].referenceImages[].image

object

erforderlich

instances[].referenceImages[].image.bytesBase64Encoded

string (byte)

Base64-kodierte BilddatenFormat: `byte`

instances[].referenceImages[].image.gcsUri

string

Cloud Storage URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird ein `gs://`-URI (oder dessen Form `https://storage.googleapis.com`), der einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen `POST /customers/storage`-Präfix oder ist ein Video, das eine frühere Veo-Generierung für Sie geschrieben hat.

instances[].referenceImages[].image.mimeType

string

MIME-Typ des Bildes (image/jpeg oder image/png)Mögliche Werte: `image/jpeg`, `image/png`

instances[].referenceImages[].referenceId

string

Optionale Kennung für das Referenzbild

instances[].referenceImages[].referenceType

string

erforderlich

Typ des ReferenzbildesMögliche Werte: `asset`, `style`

instances[].video

object

Optionales Eingabevideo für Videoerweiterung oder Videobearbeitung. Nicht kompatibel mit image und referenceImages.

instances[].video.bytesBase64Encoded

string (byte)

Base64-kodierte VideobytesFormat: `byte`

instances[].video.gcsUri

string

Cloud Storage URI des Eingabevideos. Bei einer Nicht-BYOK-Anfrage wird ein `gs://`-URI (oder dessen Form `https://storage.googleapis.com`), der einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen `POST /customers/storage`-Präfix oder ist ein Video, das eine frühere Veo-Generierung für Sie geschrieben hat.

instances[].video.mimeType

string

MIME-Typ des VideosMögliche Werte: `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/x-flv`

parameters

object

parameters.aspectRatio

string

Seitenverhältnis des generierten Videos. Standard: 16:9Mögliche Werte: `16:9`, `9:16`

parameters.compressionQuality

string

Qualität der Videokompression. Standard: optimizedMögliche Werte: `optimized`, `lossless`

parameters.durationSeconds

number

Zieldauer des generierten Videos in Sekunden. Veo 2: 5-8. Veo 3/3.1: 4, 6 oder 8. Standard: 8

parameters.enhancePrompt

boolean

Verbessert den Prompt automatisch für höhere Qualität. Standardwert: true.

parameters.fps

integer

Bildrate der generierten Videos in Bildern pro Sekunde

parameters.generateAudio

boolean

Ob Audio zusammen mit dem Video generiert werden soll. Standardwert: true. Wird von Veo 3.0+ Modellen unterstützt.

parameters.negativePrompt

string

Text, der beschreibt, was im generierten Video vermieden werden soll

parameters.personGeneration

string

Steuert Personen in generierten Videos. Standard: allow_adult. `ALLOW` und `BLOCK` werden ebenfalls akzeptiert, aus demselben Kompatibilitätsgrund, aus dem das personGeneration-Enum von Veo2GenVidRequest sie enthält (siehe die Anmerkung bei dieser Komponente): Der Veo 3 Partner-Node von ComfyUI (comfy_api_nodes/nodes_veo2.py) sendet immer eine dieser beiden Schreibweisen, nie die von Vertex selbst, an `/proxy/veo/{model}/generate` für veo-3.1-generate-001, veo-3.1-fast-generate-001 und veo-3.1-lite-generate-001 — die drei IDs, für die diese Komponente das Eingabeschema des Routers ist. Bei einem Router-Dispatch (`model_provider=veo`) für eine dieser IDs, synchron oder in der Warteschlange (`/v2/models/veo/{model}/requests`), wird `ALLOW` auf `allow_adult` und `BLOCK` auf `dont_allow` abgebildet, bevor die Anfrage Vertex erreicht (routerVeoMapPersonGeneration, server/middleware/router_veo_person_generation.go), weil Vertex selbst keine der beiden Schreibweisen akzeptiert. Ein direkter v1-Aufrufer von `/proxy/veo/:modelId/generate` ist davon in keinem Fall betroffen: comfy-api installiert keinen Anfrage-Validator für `/proxy/*`, daher war dieses Enum dort ohnehin nur unerzwungene Dokumentation, und das Router-only-Mapping wird für ihn nicht ausgeführt.Mögliche Werte: `dont_allow`, `allow_adult`, `allowAll`, `ALLOW`, `BLOCK`

parameters.pubsubTopic

string

Cloud Pub/Sub-Topic für Fortschrittsaktualisierungen (projects/{project}/topics/{topic}). Wird bei Anfragen mit Comfy-Anmeldedaten (nicht BYOK) nicht akzeptiert: Die Generate-Route antwortet mit 400, wenn er vorhanden ist, weil der Vorgang im Projekt von Comfy läuft und Vertex als Service-Agent von Comfy veröffentlichen würde. Akzeptiert nur bei Bring-your-own-key-Anfragen, bei denen Vertex die Berechtigung für das Topic in Ihrem eigenen Projekt prüft.

parameters.resizeMode

string

Ansatz zum Ändern der Größe des Eingabebilds. Standard: padMögliche Werte: `pad`, `crop`

parameters.resolution

string

Auflösung des Ausgabevideos. Wird von Veo 3.0+ Modellen unterstützt. Standard: 720pMögliche Werte: `720p`, `1080p`, `4k`

parameters.sampleCount

integer

Anzahl der zu generierenden Videos. Wenn nicht angegeben, wird 1 Video generiert.Bereich: `1` bis `4`

parameters.seed

integer

Zufälliger Seed für eine deterministische Ausgabe. Bei sampleCount > 1 werden pro Video unterschiedliche Seeds verwendet.Format: `uint32`

parameters.storageUri

string

Optionales Cloud Storage-Ziel für die generierten Videos als `gs://`-URI. ES MUSS EIN BUCKET SEIN, DAS IHNEN GEHÖRT. Außerhalb von Bring-your-own-key läuft diese Route unter den eigenen Google Cloud-Anmeldedaten von Comfy statt unter Ihren, daher wäre ein Ziel in einem Comfy-eigenen Bucket ein Schreibvorgang, der vom Servicekonto von Comfy in ein gemeinsam genutztes Layout ausgeführt und Comfys Projekt in Rechnung gestellt würde. Eine Anfrage, die ein solches Ziel nennt, wird mit 400 abgelehnt und es wird nichts generiert: mit einer Ausnahme bei einem synchronen Aufruf des Comfy Routers (`POST /v2/models/{provider}/{model}`), wenn der Plattform-Speicher aktiviert ist: Ein Wert, der einen der eigenen Veo- oder Gemini-Asset-Buckets des Routers nennt, wird durch ein Ziel ersetzt, das der Router für diesen Aufruf unter Ihrem eigenen Plattform-Präfix erzeugt (siehe die Veo-Route des Routers), und nur genau dieses vom Router erzeugte Ziel wird durchgelassen. Ein in die Warteschlange gestellter Submit des Routers (`POST /v2/models/{provider}/{model}/requests`) nimmt keine solche Ersetzung vor und lehnt diesen Wert daher mit 400 ab wie jeden anderen Comfy-eigenen Bucket. Jedes andere Ziel wird unverändert an Vertex weitergeleitet und es liegt bei Ihnen, den Zugriff zu gewähren. Ein Bring-your-own-key-Aufruf läuft in Ihrem eigenen Projekt und wird so weitergeleitet, wie er gesendet wurde.

parameters.task

string

Vorgangstyp für die Video-GenerierungsanfrageMögliche Werte: `textToVideo`, `imageToVideo`, `referenceToVideo`, `edit`, `extend`, `upscale`

Generiert aus dem Schema, das der Router unter `GET /v2/models/veo/veo-3.1-lite-generate-001/openapi.json` ausliefert, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

done

boolean

Gibt an, ob der Vorgang abgeschlossen wurde

error

object

Fehlerdetails, vorhanden, wenn der Vorgang fehlgeschlagen ist

error.code

integer

gRPC-Fehlercode

error.message

string

Fehlermeldung

name

string

Ressourcenname des Vorgangs

response

object

Die Vorhersageantwort, vorhanden, wenn done wahr ist

response.@type

string

response.raiMediaFilteredCount

integer

Anzahl der Videos, die durch Richtlinien für verantwortungsvolle KI gefiltert wurden

response.raiMediaFilteredReasons

string[]

Gründe, warum Videos durch Richtlinien für verantwortungsvolle KI gefiltert wurden

response.videos

object[]

response.videos[].bytesBase64Encoded

string

Base64-kodierter Videoinhalt

response.videos[].gcsUri

string

Cloud Storage-URI des generierten Videos

response.videos[].mimeType

string

MIME-Typ des Videos (video/mp4)

## Beispiele

### Eingaben
    
    
    {
      "instances": [
        {
          "prompt": "a single red maple leaf falling onto still water, slow motion"
        }
      ],
      "parameters": {
        "durationSeconds": 4,
        "generateAudio": false,
        "sampleCount": 1
      }
    }
    

### Ausgaben
    
    
    {
      "done": true,
      "name": "projects/example-project/locations/us-central1/publishers/google/models/veo-3.1-fast-generate-001/operations/1a2b3c4d",
      "response": {
        "@type": "type.googleapis.com/cloud.ai.large_models.vision.GenerateVideoResponse",
        "raiMediaFilteredCount": 0,
        "videos": [
          {
            "gcsUri": "https://storage.googleapis.com/EXAMPLE_BUCKET/veo/USER_ID/REQUEST_ID/sample_0.mp4",
            "mimeType": "video/mp4"
          }
        ]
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/veo/veo-3-1-lite-generate-001/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/veo/veo-3-1-lite-generate-001/code)

[Veo 3.1 Generate 001](https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-generate-001/code)[Jst 2 Scene View](https://docs.comfy.org/de/development/comfy-router/models/viggle/jst-2-scene-view/code)
