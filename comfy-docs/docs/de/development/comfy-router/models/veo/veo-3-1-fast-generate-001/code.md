---
url: https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code/
title: Veo 3.1 Fast Generate 001 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:23.781700+00:00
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

veo/veo-3.1-fast-generate-001 über Comfy Router aufrufen: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `veo/veo-3.1-fast-generate-001`, bereitgestellt von Comfy Router von Veo. **Eingabe:** Text, Bild, Video · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `veo/veo-3.1-fast-generate-001` **Endpunkt:** `POST https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001`

  * Auf das Ergebnis warten

  * In Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebungsvariable.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche wieder.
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
    
    // Liest COMFY_API_KEY aus der Umgebungsvariable.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche wieder.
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
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Die Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebungsvariable.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche wieder.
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
            print("request_id:", handle.request_id)  # zusammen mit der Model ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebungsvariable.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche wieder.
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
    console.log("requestId:", handle.requestId); // zusammen mit der Model ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"instances\": [{\"prompt\":\"a single red maple leaf falling onto still water, slow motion\"}], \"parameters\": {\"durationSeconds\":4,\"generateAudio\":false,\"sampleCount\":1}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/veo/veo-3.1-fast-generate-001/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

instances

object[]

instances[].cameraControl

string

Art der Kamerabewegung. Erfordert die Angabe eines Bildes.Mögliche Werte: `fixed`, `pan_left`, `pan_right`, `tilt_up`, `tilt_down`, `truck_left`, `truck_right`, `pedestal_up`, `pedestal_down`, `push_in`, `pull_out`

instances[].image

object

Optionales Startbild zur Steuerung der Videogenerierung

instances[].image.bytesBase64Encoded

string (byte)

Base64-codierte BilddatenFormat: `byte`

instances[].image.gcsUri

string

Cloud-Storage-URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird ein `gs://`-URI (oder seine Form `https://storage.googleapis.com`), der auf einen Comfy-eigenen Bucket verweist, mit 400 abgelehnt, es sei denn, das Objekt befindet sich unter Ihrem eigenen Präfix `POST /customers/storage` oder ist ein Video, das eine vorherige Veo-Generierung für Sie erstellt hat.

instances[].image.mimeType

string

MIME-Typ des Bildes (image/jpeg oder image/png)Mögliche Werte: `image/jpeg`, `image/png`

instances[].lastFrame

object

Optionales Endbild. Wird zusammen mit dem Bild verwendet, um ein Video zwischen dem ersten und letzten Frame zu generieren. Wird von Veo 3.0+-Modellen unterstützt.

instances[].lastFrame.bytesBase64Encoded

string (byte)

Base64-codierte BilddatenFormat: `byte`

instances[].lastFrame.gcsUri

string

Cloud-Storage-URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird ein `gs://`-URI (oder seine Form `https://storage.googleapis.com`), der auf einen Comfy-eigenen Bucket verweist, mit 400 abgelehnt, es sei denn, das Objekt befindet sich unter Ihrem eigenen Präfix `POST /customers/storage` oder ist ein Video, das eine vorherige Veo-Generierung für Sie erstellt hat.

instances[].lastFrame.mimeType

string

MIME-Typ des Bildes (image/jpeg oder image/png)Mögliche Werte: `image/jpeg`, `image/png`

instances[].mask

object

Optionale Maskierung für die Videobearbeitung. Wird auf das Eingabevideo angewendet.

instances[].mask.bytesBase64Encoded

string (byte)

Base64-codierte MaskierungsbytesFormat: `byte`

instances[].mask.gcsUri

string

Cloud-Storage-URI zur Maskierungsdatei. Bei einer Nicht-BYOK-Anfrage wird ein `gs://`-URI (oder seine Form `https://storage.googleapis.com`), der auf einen Comfy-eigenen Bucket verweist, mit 400 abgelehnt, es sei denn, das Objekt befindet sich unter Ihrem eigenen Präfix `POST /customers/storage` oder ist ein Video, das eine vorherige Veo-Generierung für Sie erstellt hat.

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

Optionale Referenzbilder zur Steuerung der Videogenerierung. Unterstützt bis zu 3 Asset-Bilder oder 1 Stilbild. Wird von Veo 3.1-Modellen (Vorschau) unterstützt.

instances[].referenceImages[].image

object

erforderlich

instances[].referenceImages[].image.bytesBase64Encoded

string (byte)

Base64-codierte BilddatenFormat: `byte`

instances[].referenceImages[].image.gcsUri

string

Cloud-Storage-URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird ein `gs://`-URI (oder seine Form `https://storage.googleapis.com`), der auf einen Comfy-eigenen Bucket verweist, mit 400 abgelehnt, es sei denn, das Objekt befindet sich unter Ihrem eigenen Präfix `POST /customers/storage` oder ist ein Video, das eine vorherige Veo-Generierung für Sie erstellt hat.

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

Optionales Eingabevideo für Videoerweiterung oder -bearbeitung. Nicht kompatibel mit image und referenceImages.

instances[].video.bytesBase64Encoded

string (byte)

Base64-codierte VideobytesFormat: `byte`

instances[].video.gcsUri

string

Cloud-Storage-URI des Eingabevideos. Bei einer Nicht-BYOK-Anfrage wird ein `gs://`-URI (oder seine Form `https://storage.googleapis.com`), der auf einen Comfy-eigenen Bucket verweist, mit 400 abgelehnt, es sei denn, das Objekt befindet sich unter Ihrem eigenen Präfix `POST /customers/storage` oder ist ein Video, das eine vorherige Veo-Generierung für Sie erstellt hat.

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

Videokompressionsqualität. Standard: optimizedMögliche Werte: `optimized`, `lossless`

parameters.durationSeconds

number

Zieldauer des generierten Videos in Sekunden. Veo 2: 5-8. Veo 3/3.1: 4, 6 oder 8. Standard: 8

parameters.enhancePrompt

boolean

Verbessert den Prompt automatisch für höhere Qualität. Standardwert ist true.

parameters.fps

integer

Bildrate der generierten Videos in Frames pro Sekunde

parameters.generateAudio

boolean

Ob zusammen mit dem Video auch Audio generiert wird. Standardwert ist true. Unterstützt von Veo 3.0+-Modellen.

parameters.negativePrompt

string

Text, der beschreibt, was im generierten Video vermieden werden soll

parameters.personGeneration

string

Steuert Personen in generierten Videos. Standard: allow_adult. `ALLOW` und `BLOCK` werden ebenfalls akzeptiert, aus demselben Kompatibilitätsgrund, aus dem das personGeneration-Enum von Veo2GenVidRequest sie führt (siehe den Hinweis bei dieser Komponente): Der Veo-3-Partner-Node von ComfyUI (comfy_api_nodes/nodes_veo2.py) sendet immer eine dieser beiden Schreibweisen, nie die von Vertex selbst, an `/proxy/veo/{model}/generate` für veo-3.1-generate-001, veo-3.1-fast-generate-001 und veo-3.1-lite-generate-001. Das sind genau die drei IDs, für die diese Komponente das Router-Eingabeschema ist. Bei einem Router-Dispatch (`model_provider=veo`) für eine dieser IDs, synchron oder in der Warteschlange (`/v2/models/veo/{model}/requests`), wird `ALLOW` auf `allow_adult` und `BLOCK` auf `dont_allow` abgebildet, bevor die Anfrage Vertex erreicht (routerVeoMapPersonGeneration, server/middleware/router_veo_person_generation.go), weil Vertex selbst keine der beiden Schreibweisen akzeptiert. Ein direkter Aufrufer von v1 `/proxy/veo/:modelId/generate` ist in beiden Fällen nicht betroffen: comfy-api installiert keinen Request-Validator auf `/proxy/*`, daher war dieses Enum dort schon immer unverbindliche Dokumentation, und das Mapping, das nur im Router läuft, wird für ihn nicht ausgeführt.Mögliche Werte: `dont_allow`, `allow_adult`, `allowAll`, `ALLOW`, `BLOCK`

parameters.pubsubTopic

string

Cloud Pub/Sub-Topic für Fortschrittsaktualisierungen (projects/{project}/topics/{topic}). Wird bei Anfragen mit Comfy-Anmeldedaten (nicht BYOK) nicht akzeptiert: Die Generate-Route antwortet mit 400, wenn er vorhanden ist, weil der Vorgang im Projekt von Comfy läuft und Vertex als Service-Agent von Comfy veröffentlichen würde. Nur bei Bring-your-own-key-Anfragen akzeptiert, bei denen Vertex die Topic-Berechtigung in Ihrem eigenen Projekt prüft.

parameters.resizeMode

string

Vorgehen beim Ändern der Größe des Eingabebilds. Standard: padMögliche Werte: `pad`, `crop`

parameters.resolution

string

Auflösung des Ausgabevideos. Unterstützt von Veo 3.0+-Modellen. Standard: 720pMögliche Werte: `720p`, `1080p`, `4k`

parameters.sampleCount

integer

Anzahl der zu generierenden Videos. Wenn nicht angegeben, wird 1 Video generiert.Bereich: `1` bis `4`

parameters.seed

integer

Zufälliger Seed für deterministische Ausgabe. Bei sampleCount > 1 wird pro Video ein anderer Seed verwendet.Format: `uint32`

parameters.storageUri

string

Optionales Cloud Storage-Ziel für die generierten Videos als `gs://`-URI. ES MUSS EIN EIGENER BUCKET ANGEGEBEN WERDEN. Außerhalb von Bring-your-own-key läuft diese Route unter den eigenen Google Cloud-Anmeldedaten von Comfy statt unter Ihren, daher wäre ein Ziel in einem Comfy-eigenen Bucket ein Schreibvorgang, der vom Service-Konto von Comfy in ein gemeinsames Layout ausgeführt und dem Projekt von Comfy in Rechnung gestellt wird. Eine Anfrage, die einen solchen nennt, wird mit 400 abgelehnt und es wird nichts generiert. Eine Ausnahme gibt es bei einem synchronen Comfy Router-Aufruf (`POST /v2/models/{provider}/{model}`), wenn Plattform-Speicher aktiviert ist: Ein Wert, der den eigenen Veo- oder Gemini-Asset-Bucket von Router nennt, wird durch ein Ziel ersetzt, das Router unter Ihrem eigenen Plattform-Präfix für diesen Aufruf erzeugt (siehe die Router-Veo-Route), und nur genau dieses von Router erzeugte Ziel wird durchgelassen. Ein in die Warteschlange eingereihter Router-Aufruf (`POST /v2/models/{provider}/{model}/requests`) nimmt keine solche Ersetzung vor, daher lehnt er diesen Wert mit 400 ab, wie jeden anderen Comfy-eigenen Bucket. Jedes andere Ziel wird unverändert an Vertex weitergeleitet, und Sie müssen den Zugriff darauf gewähren. Ein Bring-your-own-key-Aufruf läuft in Ihrem eigenen Projekt und wird unverändert weitergeleitet.

parameters.task

string

Vorgangstyp für die Video-GenerierungsanfrageMögliche Werte: `textToVideo`, `imageToVideo`, `referenceToVideo`, `edit`, `extend`, `upscale`

Generiert aus dem Schema, das Router unter `GET /v2/models/veo/veo-3.1-fast-generate-001/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

done

boolean

Gibt an, ob der Vorgang abgeschlossen ist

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

Cloud Storage URI des generierten Videos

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code)

[Video Background Removal](https://docs.comfy.org/de/development/comfy-router/models/veed/video-background-removal/code)[Veo 3.1 Generate 001](https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-generate-001/code)
