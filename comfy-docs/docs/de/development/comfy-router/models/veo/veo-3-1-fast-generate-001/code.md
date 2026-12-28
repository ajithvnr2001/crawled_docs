---
url: https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code/
title: Veo 3.1 Fast Generate 001 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-28T17:34:49.026767+00:00
---

# Veo 3.1 Fast Generate 001 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code/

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

# Veo 3.1 Fast Generate 001 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie veo/veo-3.1-fast-generate-001 über Comfy Router auf: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `veo/veo-3.1-fast-generate-001`, bereitgestellt über Comfy Router von Veo. **Eingabe:** Text, Bild, Video · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `veo/veo-3.1-fast-generate-001` **Endpunkt:** `POST https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "veo/veo-3.1-fast-generate-001",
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
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("veo/veo-3.1-fast-generate-001", {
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
    
    
    
    curl https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"instances\": [{\"prompt\":\"a single red maple leaf falling onto still water, slow motion\"}], \"parameters\": {\"durationSeconds\":4,\"generateAudio\":false,\"sampleCount\":1}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "veo/veo-3.1-fast-generate-001",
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
    
            # Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("veo/veo-3.1-fast-generate-001", {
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
    
    // Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Der Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"instances\": [{\"prompt\":\"a single red maple leaf falling onto still water, slow motion\"}], \"parameters\": {\"durationSeconds\":4,\"generateAudio\":false,\"sampleCount\":1}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

instances

object[]

instances[].cameraControl

string

Kamerabewegungstyp. Erfordert die Angabe eines Bildes.Mögliche Werte: `fixed`, `pan_left`, `pan_right`, `tilt_up`, `tilt_down`, `truck_left`, `truck_right`, `pedestal_up`, `pedestal_down`, `push_in`, `pull_out`

instances[].image

object

Optionales Bild für das erste Frame zur Steuerung der Videogenerierung

instances[].image.bytesBase64Encoded

string (byte)

Base64-kodierte BilddatenFormat: `byte`

instances[].image.gcsUri

string

Cloud Storage URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird eine `gs://`-URI (oder ihre Form `https://storage.googleapis.com`), die einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen `POST /customers/storage`-Präfix oder es handelt sich um ein Video, das ein vorheriges Veo-Generieren für Sie geschrieben hat.

instances[].image.mimeType

string

MIME-Typ des Bildes (image/jpeg oder image/png)Mögliche Werte: `image/jpeg`, `image/png`

instances[].lastFrame

object

Optionales Bild für das letzte Frame. Wird zusammen mit einem Bild verwendet, um ein Video zwischen erstem und letztem Frame zu generieren. Unterstützt von Veo 3.0+ Modellen.

instances[].lastFrame.bytesBase64Encoded

string (byte)

Base64-kodierte BilddatenFormat: `byte`

instances[].lastFrame.gcsUri

string

Cloud Storage URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird eine `gs://`-URI (oder ihre Form `https://storage.googleapis.com`), die einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen `POST /customers/storage`-Präfix oder es handelt sich um ein Video, das ein vorheriges Veo-Generieren für Sie geschrieben hat.

instances[].lastFrame.mimeType

string

MIME-Typ des Bildes (image/jpeg oder image/png)Mögliche Werte: `image/jpeg`, `image/png`

instances[].mask

object

Optionale Maskierung für die Videobearbeitung. Gilt für das Eingabevideo.

instances[].mask.bytesBase64Encoded

string (byte)

Base64-kodierte MaskierungsbytesFormat: `byte`

instances[].mask.gcsUri

string

Cloud Storage URI für die Maskierungsdatei. Bei einer Nicht-BYOK-Anfrage wird ein `gs://`-URI (oder seine `https://storage.googleapis.com`-Form), der einen Comfy-eigenen Bucket angibt, mit 400 abgelehnt, es sei denn, das Objekt befindet sich unter Ihrem eigenen `POST /customers/storage`-Präfix oder es handelt sich um ein Video, das eine vorherige Veo-Generierung für Sie geschrieben hat.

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

Optionale Referenzbilder zur Steuerung der Videogenerierung. Unterstützt bis zu 3 Assetbilder oder 1 Stilbild. Unterstützt von veo-3.1-generate-001 und veo-3.1-fast-generate-001; nicht verfügbar für veo-3.1-lite-generate-001.

instances[].referenceImages[].image

object

erforderlich

instances[].referenceImages[].image.bytesBase64Encoded

string (byte)

Base64-kodierte BilddatenFormat: `byte`

instances[].referenceImages[].image.gcsUri

string

Cloud Storage URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird eine `gs://`-URI (oder ihre Form `https://storage.googleapis.com`), die einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen `POST /customers/storage`-Präfix oder es handelt sich um ein Video, das ein vorheriges Veo-Generieren für Sie geschrieben hat.

instances[].referenceImages[].image.mimeType

string

MIME-Typ des Bildes (image/jpeg oder image/png)Mögliche Werte: `image/jpeg`, `image/png`

instances[].referenceImages[].referenceId

string

Optionale Kennung für das Referenzbild

instances[].referenceImages[].referenceType

string

erforderlich

Typ des ReferenzbildsMögliche Werte: `asset`, `style`

instances[].video

object

Optionales Eingabe-Video für die Erweiterung oder Bearbeitung von Videos. Nicht kompatibel mit image und referenceImages.

instances[].video.bytesBase64Encoded

string (byte)

Base64-kodierte Video-BytesFormat: `byte`

instances[].video.gcsUri

string

Cloud Storage URI des Eingabevideos. Bei einer Anfrage ohne BYOK wird eine `gs://`-URI (oder ihre `https://storage.googleapis.com`-Form), die auf einen Comfy-eigenen Bucket verweist, mit 400 abgelehnt, sofern das Objekt nicht unter Ihrem eigenen Präfix `POST /customers/storage` liegt oder ein Video ist, das ein vorheriger Veo-Generierungslauf für Sie geschrieben hat.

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

Video-Kompressionsqualität. Standard: optimizedMögliche Werte: `optimized`, `lossless`

parameters.durationSeconds

number

Standard:"8"

Zieldauer des generierten Videos in Sekunden: 4, 6 oder 8. Standard: 8; dieser Wert wird weitergeleitet, wenn das Feld weggelassen wird.Mögliche Werte: `4`, `6`, `8`

parameters.enhancePrompt

boolean

Verbessert den Prompt automatisch für höhere Qualität. Standardwert ist wahr.

parameters.fps

integer

Bildrate generierter Videos in Bildern pro Sekunde

parameters.generateAudio

boolean

Legt fest, ob Audio zusammen mit dem Video generiert wird. Standardmäßig wahr. Wird von Veo 3.0+-Modellen unterstützt.

parameters.negativePrompt

string

Text, der beschreibt, was im generierten Video vermieden werden soll

parameters.personGeneration

string

Steuert Personen in generierten Videos. Standard: allow_adult. `ALLOW` und `BLOCK` werden ebenfalls akzeptiert, aus demselben Kompatibilitätsgrund, aus dem das Enum personGeneration von Veo2GenVidRequest sie enthält (siehe Hinweis bei dieser Komponente): Der Veo 3 Partner-Node von ComfyUI (comfy_api_nodes/nodes_veo2.py) sendet immer eine dieser beiden Schreibweisen, nie die von Vertex selbst, an `/proxy/veo/{model}/generate` für veo-3.1-generate-001, veo-3.1-fast-generate-001 und veo-3.1-lite-generate-001: die drei IDs, die der Router mit dieser Struktur bereitstellt. Bei einem Router-Dispatch (`model_provider=veo`) für eine dieser IDs, synchron oder in der Warteschlange (`/v2/models/veo/{model}/requests`), wird `ALLOW` vor dem Erreichen von Vertex zu `allow_adult` und `BLOCK` zu `dont_allow` zugeordnet (routerVeoMapPersonGeneration, server/middleware/router_veo_person_generation.go), da Vertex selbst keine der beiden Schreibweisen akzeptiert. Ein direkter v1-Aufrufer von `/proxy/veo/:modelId/generate` ist in beiden Fällen nicht betroffen: comfy-api installiert keinen Request-Validator auf `/proxy/*`, daher war dieses Enum dort bereits Dokumentation ohne Durchsetzung, und die nur im Router geltende Zuordnung wird dafür nicht ausgeführt.Mögliche Werte: `dont_allow`, `allow_adult`, `allowAll`, `ALLOW`, `BLOCK`

parameters.pubsubTopic

string

Cloud Pub/Sub-Topic für Fortschrittsaktualisierungen (projects/{project}/topics/{topic}). Bei Anfragen mit Comfy-Zugangsdaten (kein BYOK) wird es nicht akzeptiert: Die Generieren-Route antwortet mit 400, wenn es vorhanden ist, da der Vorgang im Projekt von Comfy ausgeführt wird und Vertex als Dienstagent von Comfy veröffentlichen würde. Akzeptiert wird es nur bei Bring-your-own-key-Anfragen, bei denen Vertex die Topic-Berechtigung in Ihrem eigenen Projekt prüft.

parameters.resizeMode

string

Vorgehensweise beim Ändern der Größe für das Eingabebild. Standard: padMögliche Werte: `pad`, `crop`

parameters.resolution

string

Auflösung des Ausgabevideos. Unterstützt von Veo 3.0+-Modellen; 4k ist für veo-3.1-lite-generate-001 nicht verfügbar. Standard: 720pMögliche Werte: `720p`, `1080p`, `4k`

parameters.sampleCount

integer

Anzahl der Videos, die generiert werden sollen. Wenn nichts angegeben ist, wird 1 Video generiert.Bereich: `1` bis `4`

parameters.seed

integer

Zufälliger Seed für deterministische Ausgabe. Bei sampleCount > 1 wird pro Video ein anderer Seed verwendet.Format: `uint32`

parameters.storageUri

string

Optionales Ziel in Cloud Storage für die generierten Videos, angegeben als `gs://`-URI. Der Wert MUSS einen Bucket bezeichnen, der Ihnen gehört. Außerhalb von Bring-your-own-key läuft diese Route unter Comfys eigenen Google Cloud-Anmeldedaten und nicht unter Ihren; ein Ziel in einem Bucket von Comfy wäre daher ein Schreibvorgang, der von Comfys Dienstkonto in eine gemeinsam genutzte Struktur ausgeführt und Comfys Projekt in Rechnung gestellt würde. Eine Anfrage, die einen solchen nennt, wird mit einem 400 abgelehnt, und es wird nichts generiert. Es gibt eine Ausnahme bei einem synchronen Comfy Router-Aufruf (`POST /v2/models/{provider}/{model}`), wenn Plattformspeicher aktiviert ist: Ein Wert, der einen Veo- oder Gemini-Asset-Bucket von Router selbst nennt, wird durch ein Ziel ersetzt, das Router für diesen Aufruf unter Ihrem eigenen Plattformpräfix erzeugt (siehe die Router-Veo-Route), und nur genau dieses von Router erzeugte Ziel wird zugelassen. Ein in die Warteschlange gestelltes Router-Absenden (`POST /v2/models/{provider}/{model}/requests`) nimmt keine solche Ersetzung vor; daher lehnt es diesen Wert mit einem 400 ab, wie jeden anderen Bucket von Comfy. Jedes andere Ziel wird unverändert an Vertex weitergeleitet, und es liegt bei Ihnen, den Zugriff darauf zu gewähren. Ein Bring-your-own-key-Aufruf läuft in Ihrem eigenen Projekt und wird so weitergeleitet, wie er gesendet wurde.

parameters.task

string

Wird von Veo 3.1 nicht unterstützt: weglassen. Der Vorgang wird aus image, video oder referenceImages abgeleitet.Mögliche Werte: `textToVideo`, `imageToVideo`, `referenceToVideo`, `edit`, `extend`, `upscale`

Generiert aus dem Schema, das Router unter `GET /v2/models/veo/veo-3.1-fast-generate-001/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

done

boolean

Ob der Vorgang abgeschlossen wurde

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

Ressourcenname der Operation

response

object

Die Vorhersageantwort, vorhanden, wenn done wahr ist

response.@type

string

response.raiMediaFilteredCount

integer

Anzahl der Videos, die durch Richtlinien zur verantwortungsvollen KI gefiltert wurden

response.raiMediaFilteredReasons

string[]

Gründe, warum Videos durch Responsible-AI-Richtlinien gefiltert wurden

response.videos

object[]

response.videos[].bytesBase64Encoded

string

Base64-kodierter Videoinhalt

response.videos[].gcsUri

string

Cloud Storage URI des generierten Videos

response.videos[].mimeType

string

Video-MIME-Typ (video/mp4)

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

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 27. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code)

[Video Background Removal](https://docs.comfy.org/de/development/comfy-router/models/veed/video-background-removal/code)[Veo 3.1 Generate 001](https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-generate-001/code)
