---
url: https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-generate-001/code/
title: Veo 3.1 Generate 001 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:23.537971+00:00
---

# Veo 3.1 Generate 001 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-generate-001/code/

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

# Veo 3.1 Generate 001 mit Comfy Router verwenden

Seite kopierenSeite kopieren

veo/veo-3.1-generate-001 über Comfy Router aufrufen: Endpoint, Anfrageformat und die zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `veo/veo-3.1-generate-001`, bereitgestellt von Comfy Router aus Veo. **Eingabe:** Text, Bild, Video · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `veo/veo-3.1-generate-001` **Endpunkt:** `POST https://api.comfy.org/v2/models/veo/veo-3.1-generate-001`

  * Auf das Ergebnis warten

  * In Warteschlange einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "veo/veo-3.1-generate-001",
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
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("veo/veo-3.1-generate-001", {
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
    
    
    
    curl https://api.comfy.org/v2/models/veo/veo-3.1-generate-001 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"instances\": [{\"prompt\":\"a single red maple leaf falling onto still water, slow motion\"}], \"parameters\": {\"durationSeconds\":4,\"generateAudio\":false,\"sampleCount\":1}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/veo/veo-3.1-generate-001/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, von diesem Prozess oder von einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung.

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
                "veo/veo-3.1-generate-001",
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
            print("request_id:", handle.request_id)  # Zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt.
    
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("veo/veo-3.1-generate-001", {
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
    console.log("requestId:", handle.requestId); // Zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt.
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/veo/veo-3.1-generate-001/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"instances\": [{\"prompt\":\"a single red maple leaf falling onto still water, slow motion\"}], \"parameters\": {\"durationSeconds\":4,\"generateAudio\":false,\"sampleCount\":1}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/veo/veo-3.1-generate-001/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/veo/veo-3.1-generate-001/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

instances

object[]

instances[].cameraControl

string

Kamerabewegungstyp. Erfordert, dass ein Bild bereitgestellt wird.Mögliche Werte: `fixed`, `pan_left`, `pan_right`, `tilt_up`, `tilt_down`, `truck_left`, `truck_right`, `pedestal_up`, `pedestal_down`, `push_in`, `pull_out`

instances[].image

object

Optionales Bild des ersten Frames zur Steuerung der Videogenerierung

instances[].image.bytesBase64Encoded

string (byte)

Base64-kodierte BilddatenFormat: `byte`

instances[].image.gcsUri

string

Cloud-Storage-URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird eine `gs://`-URI (oder deren Form `https://storage.googleapis.com`), die einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen Präfix `POST /customers/storage` oder ist ein Video, das eine vorherige Veo-Generierung für Sie geschrieben hat.

instances[].image.mimeType

string

MIME-Typ des Bildes (image/jpeg oder image/png)Mögliche Werte: `image/jpeg`, `image/png`

instances[].lastFrame

object

Optionales Bild des letzten Frames. Wird zusammen mit image verwendet, um ein Video zwischen erstem und letztem Frame zu generieren. Unterstützt von Veo 3.0+-Modellen.

instances[].lastFrame.bytesBase64Encoded

string (byte)

Base64-kodierte BilddatenFormat: `byte`

instances[].lastFrame.gcsUri

string

Cloud-Storage-URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird eine `gs://`-URI (oder deren Form `https://storage.googleapis.com`), die einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen Präfix `POST /customers/storage` oder ist ein Video, das eine vorherige Veo-Generierung für Sie geschrieben hat.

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

Cloud-Storage-URI der Maskierungsdatei. Bei einer Nicht-BYOK-Anfrage wird eine `gs://`-URI (oder deren Form `https://storage.googleapis.com`), die einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen Präfix `POST /customers/storage` oder ist ein Video, das eine vorherige Veo-Generierung für Sie geschrieben hat.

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

Optionale Referenzbilder zur Steuerung der Videogenerierung. Unterstützt bis zu 3 Asset-Bilder oder 1 Style-Bild. Unterstützt von Veo 3.1-Modellen (Vorschau).

instances[].referenceImages[].image

object

erforderlich

instances[].referenceImages[].image.bytesBase64Encoded

string (byte)

Base64-kodierte BilddatenFormat: `byte`

instances[].referenceImages[].image.gcsUri

string

Cloud-Storage-URI des Bildes. Bei einer Nicht-BYOK-Anfrage wird eine `gs://`-URI (oder deren Form `https://storage.googleapis.com`), die einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen Präfix `POST /customers/storage` oder ist ein Video, das eine vorherige Veo-Generierung für Sie geschrieben hat.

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

Cloud-Storage-URI des Eingabevideos. Bei einer Nicht-BYOK-Anfrage wird eine `gs://`-URI (oder deren Form `https://storage.googleapis.com`), die einen Comfy-eigenen Bucket benennt, mit 400 abgelehnt, es sei denn, das Objekt liegt unter Ihrem eigenen Präfix `POST /customers/storage` oder ist ein Video, das eine vorherige Veo-Generierung für Sie geschrieben hat.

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

Videokomprimierungsqualität. Standard: optimizedMögliche Werte: `optimized`, `lossless`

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

Ob zusammen mit dem Video auch Audio generiert wird. Standardwert ist true. Wird von Veo 3.0+-Modellen unterstützt.

parameters.negativePrompt

string

Text, der beschreibt, was im generierten Video vermieden werden soll

parameters.personGeneration

string

Steuert Personen in generierten Videos. Standard: allow_adult. `ALLOW` und `BLOCK` werden ebenfalls akzeptiert, aus demselben Kompatibilitätsgrund, aus dem das personGeneration-Enum von Veo2GenVidRequest sie enthält (siehe den Hinweis bei dieser Komponente): Der Veo-3-Partner-Node von ComfyUI (comfy_api_nodes/nodes_veo2.py) sendet immer eine dieser beiden Schreibweisen, nie die von Vertex selbst, an `/proxy/veo/{model}/generate` für veo-3.1-generate-001, veo-3.1-fast-generate-001 und veo-3.1-lite-generate-001. Diese drei IDs sind genau die Modelle, für die diese Komponente das Router-Eingabeschema ist. Bei einem Router-Dispatch (`model_provider=veo`) für eine dieser IDs, synchron oder in der Warteschlange (`/v2/models/veo/{model}/requests`), wird `ALLOW` auf `allow_adult` und `BLOCK` auf `dont_allow` abgebildet, bevor die Anfrage Vertex erreicht (routerVeoMapPersonGeneration, server/middleware/router_veo_person_generation.go), weil Vertex selbst keine der beiden Schreibweisen akzeptiert. Ein direkter v1-Aufrufer von `/proxy/veo/:modelId/generate` ist so oder so nicht betroffen: comfy-api installiert keinen Request-Validator auf `/proxy/*`, sodass dieses Enum dort bereits unerzwungene Dokumentation war, und die Router-spezifische Zuordnung läuft für ihn nicht.Mögliche Werte: `dont_allow`, `allow_adult`, `allowAll`, `ALLOW`, `BLOCK`

parameters.pubsubTopic

string

Cloud Pub/Sub-Topic für Fortschrittsaktualisierungen (projects/{project}/topics/{topic}). Wird bei Anfragen mit Comfy-Anmeldedaten (nicht BYOK) nicht akzeptiert: Die Generate-Route antwortet mit 400, wenn er vorhanden ist, weil der Vorgang im Projekt von Comfy läuft und Vertex als Service-Agent von Comfy veröffentlichen würde. Nur bei Bring-your-own-key-Anfragen akzeptiert, wo Vertex die Topic-Grant-Berechtigung in Ihrem eigenen Projekt prüft.

parameters.resizeMode

string

Vorgehen beim Ändern der Größe des Eingabebilds. Standard: padMögliche Werte: `pad`, `crop`

parameters.resolution

string

Auflösung des Ausgabevideos. Wird von Veo 3.0+-Modellen unterstützt. Standard: 720pMögliche Werte: `720p`, `1080p`, `4k`

parameters.sampleCount

integer

Anzahl der zu generierenden Videos. Wenn nicht angegeben, wird 1 Video generiert.Bereich: `1` bis `4`

parameters.seed

integer

Zufälliger Seed für deterministische Ausgabe. Bei sampleCount > 1 werden unterschiedliche Seeds pro Video verwendet.Format: `uint32`

parameters.storageUri

string

Optionales Cloud Storage-Ziel für die generierten Videos, als `gs://`-URI. ES MUSS EIN BUCKET VON IHNEN SEIN. Außerhalb von Bring-your-own-key läuft diese Route unter den eigenen Google-Cloud-Anmeldedaten von Comfy und nicht unter Ihren; ein Ziel in einem Bucket von Comfy wäre daher ein Schreibvorgang, der vom Servicekonto von Comfy in ein gemeinsames Layout ausgeführt und Comfys Projekt in Rechnung gestellt wird. Eine Anfrage, die ein solches Ziel nennt, wird mit einem 400 abgelehnt und es wird nichts generiert. Eine Ausnahme gibt es bei einem synchronen Comfy Router-Aufruf (`POST /v2/models/{provider}/{model}`), wenn Plattform-Speicher aktiviert ist: Ein Wert, der den eigenen Veo- oder Gemini-Asset-Bucket von Router nennt, wird durch ein Ziel ersetzt, das Router für diesen Aufruf unter Ihrem eigenen Plattform-Präfix erzeugt (siehe die Router-Veo-Route), und nur genau dieses von Router erzeugte Ziel wird durchgelassen. Ein in die Warteschlange gestellter Router-Submit (`POST /v2/models/{provider}/{model}/requests`) nimmt keine solche Ersetzung vor und lehnt diesen Wert daher mit einem 400 ab, wie jeden anderen Bucket von Comfy. Jedes andere Ziel wird unverändert an Vertex weitergeleitet, und es liegt bei Ihnen, den Zugriff darauf zu gewähren. Ein Bring-your-own-key-Aufruf läuft in Ihrem eigenen Projekt und wird unverändert weitergeleitet.

parameters.task

string

Vorgangstyp für die VideogenerierungsanfrageMögliche Werte: `textToVideo`, `imageToVideo`, `referenceToVideo`, `edit`, `extend`, `upscale`

Generiert aus dem Schema, das Router unter `GET /v2/models/veo/veo-3.1-generate-001/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

done

boolean

Gibt an, ob die Operation abgeschlossen wurde

error

object

Fehlerdetails, vorhanden, wenn die Operation fehlgeschlagen ist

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

Anzahl der Videos, die durch die Richtlinien für verantwortungsvolle KI gefiltert wurden

response.raiMediaFilteredReasons

string[]

Gründe, warum Videos durch die Richtlinien für verantwortungsvolle KI gefiltert wurden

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/veo/veo-3-1-generate-001/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/veo/veo-3-1-generate-001/code)

[Veo 3.1 Fast Generate 001](https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-fast-generate-001/code)[Veo 3.1 Lite Generate 001](https://docs.comfy.org/de/development/comfy-router/models/veo/veo-3-1-lite-generate-001/code)
