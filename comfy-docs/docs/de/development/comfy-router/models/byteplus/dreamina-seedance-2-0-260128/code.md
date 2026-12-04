---
url: https://docs.comfy.org/de/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code/
title: Dreamina Seedance 2.0 260128 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:00.976251+00:00
---

# Dreamina Seedance 2.0 260128 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code/

## Auf dieser Seite

Nach oben

  * Schnellstart
  * Bereitstellende Anbieter
  * Schema
    * Eingaben
    * Ausgaben
  * Beispiele
    * Eingaben
    * Ausgaben
  * Bevor Sie live gehen



BytePlus

# Dreamina Seedance 2.0 260128 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie byteplus/dreamina-seedance-2-0-260128 über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `byteplus/dreamina-seedance-2-0-260128`, bereitgestellt von Comfy Router von BytePlus. **Eingabe:** Text, Bild, Video, Audio · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `byteplus/dreamina-seedance-2-0-260128` **Endpunkt:** `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128`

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
            "byteplus/dreamina-seedance-2-0-260128",
            {
                "content": [
                    {
                        "text": "A red fox trotting through a snowy pine forest",
                        "type": "text",
                    },
                ],
                "duration": 5,
                "ratio": "16:9",
                "resolution": "720p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("byteplus/dreamina-seedance-2-0-260128", {
      content: [
        {
          text: "A red fox trotting through a snowy pine forest",
          type: "text",
        },
      ],
      duration: 5,
      ratio: "16:9",
      resolution: "720p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128/requests`. Der Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen ist, und das Ergebnis wird abgerufen, sobald es bereit ist, aus diesem Prozess oder einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) führt durch Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "byteplus/dreamina-seedance-2-0-260128",
                {
                    "content": [
                        {
                            "text": "A red fox trotting through a snowy pine forest",
                            "type": "text",
                        },
                    ],
                    "duration": 5,
                    "ratio": "16:9",
                    "resolution": "720p",
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Pollen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Nutzlast des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("byteplus/dreamina-seedance-2-0-260128", {
      content: [
        {
          text: "A red fox trotting through a snowy pine forest",
          type: "text",
        },
      ],
      duration: 5,
      ratio: "16:9",
      resolution: "720p",
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Pollen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    
    # 2. Pollen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Bereitstellende Anbieter

Dieses Modell wird direkt von Comfy Router bereitgestellt, sofern die Anfrage keinen anderen Anbieter nennt. Die folgenden Anbieter stellen es ebenfalls bereit, am selben Endpunkt und mit derselben Modell-ID; Sie wählen sie mit dem Query-Parameter `model_provider` aus.

  * **Comfy** (Standard): `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128`
  * **fal** , als `fal/fal-seedance-2.0`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128?model_provider=fal`
  * **Higgsfield** , als `higgsfield/higgsfield-seedance-2.0`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128?model_provider=higgsfield`
    * Grenzen: 480p, 720p; 4–15 Sekunden (Standard 5)
    * Fallback: Wenn Higgsfield fehlschlägt, wird die Anfrage einmal auf BytePlus (dem Standardanbieter) wiederholt. Senden Sie `fallback_provider=false`, um dies zu deaktivieren. Bei abgelehnten Eingängen und BYOK-Anfragen greift kein Fallback.
  * **Pika** , als `pika/pika-seedance-2.0`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128?model_provider=pika`
    * Grenzen: Seitenverhältnis 16:9, 4:3, 1:1, 3:4, 9:16, 21:9 oder adaptiv
    * Fallback: Wenn Pika fehlschlägt, wird die Anfrage einmal auf BytePlus (dem Standardanbieter) wiederholt. Senden Sie `fallback_provider=false`, um dies zu deaktivieren. Bei abgelehnten Eingängen und BYOK-Anfragen greift kein Fallback.
  * **Runware** , als `runware/runware-seedance-2.0`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128?model_provider=runware`
  * **WaveSpeed** , als `wavespeed/wavespeed-seedance-2.0`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-0-260128?model_provider=wavespeed`
    * Grenzen: 480p; 4–5 Sekunden (Standard 5)
    * Fallback: Wenn WaveSpeed fehlschlägt, wird die Anfrage einmal auf BytePlus (dem Standardanbieter) wiederholt. Senden Sie `fallback_provider=false`, um dies zu deaktivieren. Bei abgelehnten Eingängen und BYOK-Anfragen greift kein Fallback.

`strict_mode` hat standardmäßig den Wert false, daher übersetzt Router den auf dieser Seite dokumentierten nativen Request-Body in das eigene Schema des Anbieters und übersetzt die Antwort zurück. Informationen zu [`model_provider`, `strict_mode` und `fallback_provider`](https://docs.comfy.org/de/development/comfy-router/reference#post-v2modelsprovidermodel) finden Sie in der API-Referenz; unter [Bereitstellende Anbieter](https://docs.comfy.org/de/development/comfy-router/providers) finden Sie jedes Modell, das auf diese Weise weitergeleitet wird.

## Schema

### Eingaben

callback_url

string (uri)

Wird ignoriert. Aus Kompatibilität mit der Anfrageform von BytePlus akzeptiert, aber vor dem Absenden der Aufgabe entfernt, sodass niemals ein Callback gesendet wird; fragen Sie stattdessen die Route für den Aufgabenstatus ab, um das Ergebnis zu erhalten.Format: `uri`

content

object[]

erforderlich

Der Eingabeinhalt, aus dem das Modell ein Video generiert

content[].audio_url

object

Eingabe-Audio-Objekt. Nur Seedance 2.5, 2.0, 2.0 fast und 2.0 mini unterstützen Audio-Eingaben. Seedance 2.0, 2.0 fast und 2.0 mini können Audio nicht allein verwenden: Sie müssen mindestens 1 Bild oder Video enthalten; Seedance 2.5 unterstützt reine Audio-Eingaben.

content[].audio_url.url

string

erforderlich

Audio-URL, Base64-Kodierung oder Asset-ID. Audio-URL: Öffentliche URL des Audios (wav, mp3). Base64: Format data:audio/<format>;base64,<content> Asset-ID: Format asset://<ASSET_ID>

content[].draft_task

object

Nur Seedance 2.5. Die Draft-Aufgabe, die als finales Video gerendert werden soll. Sie muss das einzige Inhaltselement sein. Das finale Video übernimmt Prompt, Eingabe-Assets, Dauer, Seitenverhältnis, Seed, generate_audio und omni_reference_task_type der Draft-Aufgabe; senden Sie diese nicht erneut. Legen Sie die Auflösung in dieser Anfrage für die Ausgabestufe des finalen Videos fest, einschließlich 4k; wenn sie weggelassen wird, hat das finale Video 1080p.

content[].draft_task.id

string

erforderlich

Die Aufgaben-ID, die zurückgegeben wurde, als das Draft-Video mit `draft` auf true erstellt wurde.

content[].image_url

object

content[].image_url.url

string

erforderlich

Bildinhalt für die Bild-zu-Video-Generierung (wenn type “image_url” ist) Bild-URL: Stellen Sie sicher, dass die Bild-URL erreichbar ist. Base64-kodierter Inhalt: Das Format muss data:image/<format>;base64,<content> sein Asset-ID: Format asset://<ASSET_ID>

content[].role

string

Die Rolle/Position des Inhaltselements. Für Bilder: first_frame, last_frame oder reference_image. Für Videos: reference_video (nur Seedance 2.5, 2.0, 2.0 fast & 2.0 mini). Für Audio: reference_audio (nur Seedance 2.5, 2.0, 2.0 fast & 2.0 mini).Mögliche Werte: `first_frame`, `last_frame`, `reference_image`, `reference_video`, `reference_audio`

content[].text

string

Die eingegebenen Textinformationen für das Modell. Enthält den Text-Prompt und optionale Parameter.Text-Prompt (erforderlich): Beschreibung des zu generierenden Videos mit chinesischen und englischen Zeichen.Parameter (optional): Fügen Sie nach dem Text-Prompt —[parameters] hinzu, um die Videospezifikationen zu steuern:

  * —resolution (—rs): 480p, 720p, 1080p (Standard: 720p)
  * —ratio (—rt): 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 9:21, adaptive (Standard: 16:9 oder adaptive)
  * —duration (—dur): 3-12 Sekunden (Standard: 5)
  * —framepersecond (—fps): 24 (Standard: 24)
  * —watermark (—wm): true/false (Standard: false)
  * —seed (—seed): -1 bis 2^32-1 (Standard: -1)
  * —camerafixed (—cf): true/false (Standard: false)

Beispiel: “A beautiful landscape —ratio 16:9 —resolution 720p —duration 5”Schutzgrenze auf Comfy-Seite, keine BytePlus-Einschränkung. BytePlus veröffentlicht kein Limit für die Textlänge und akzeptierte im Test 40.000 Zeichen (2026-09-17). Gezählt werden Zeichen, nicht Bytes, sodass ein Multi-Byte-Prompt bei der Übertragung ein Vielfaches dieser Größe erreichen kann. Die Grenze betrifft nur dieses eine Feld, nicht die Anfrage: `content` ist ein Array, und das Body-Limit pro Anfrage begrenzt das gesamte Dokument. Comfy Router (/v2/models/byteplus/{model}) ist die Oberfläche, die sie durchsetzt; bei einem direkten v1 /proxy-Aufruf antwortet stattdessen der Validator von BytePlus. Der Wert ist weit über dem realen Verkehr angesetzt, sodass er nie über einen echten Prompt entscheidet. Erhöhen Sie ihn, wenn ein Aufrufer mehr benötigt.

content[].type

string

erforderlich

Der Typ des EingabeinhaltsMögliche Werte: `text`, `image_url`, `video_url`, `audio_url`, `draft_task`

content[].video_url

object

Eingabe-Video-Objekt. Nur Seedance 2.5, 2.0, 2.0 fast und 2.0 mini unterstützen Video-Eingaben.

content[].video_url.url

string

erforderlich

Video-URL oder Asset-ID. Video-URL: Öffentliche URL des Videos (mp4, mov). Asset-ID: Format asset://<ASSET_ID>

draft

boolean

Standard:"false"

Nur Seedance 2.5. Generiert ein Draft-Video in 480p; die Auflösung muss 480p sein. Übergeben Sie die zurückgegebene Aufgaben-ID in einem `draft_task`-Inhaltselement, um das finale Video zu rendern. Diese Anfrage legt die Auflösung des finalen Videos fest, einschließlich 4k; wenn die Auflösung weggelassen wird, ist das finale Video 1080p. Die Aufgaben-ID der Draft-Aufgabe bleibt 7 Tage lang gültig.

duration

integer

Videodauer in Sekunden. Seedance 2.0, 2.0 fast und 2.0 mini: [4,15] oder -1 (automatisch).Mögliche Werte: `-1`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`

execution_expires_after

integer

Zeitlimit für die Aufgabe in Sekunden. Standard 172800 (48h). Bereich: [3600, 259200].Bereich: `3600` bis `259200`

generate_audio

boolean

Standard:"true"

Unterstützt von Seedance 2.5, 2.0, 2.0 fast und 2.0 mini. Ob das generierte Video Audio enthält, das mit den Bildern synchronisiert ist. true: Das Modell gibt ein Video mit synchronisiertem Audio aus. false: Das Modell gibt ein stummes Video aus. Auf Modellen, die dies unterstützen, wird die generierte Audiospur vom Anbieter getrennt vom Video einer Inhaltsprüfung unterzogen; eine Ablehnung dort wird als `content_policy_violation` gemeldet und kann, da sich das Audio bei jedem Lauf unterscheidet, für eine Eingabe, die der Anbieter ansonsten akzeptiert, sporadisch auftreten. Senden Sie `false` für ein stummes Video, wenn das passiert; das hilft nur, wenn das Audio die abgelehnte Modalität war, die eine synchrone Router-Antwort als `refusal_subject: output_audio` benennt (eine in der Warteschlange befindliche Anfrage identifiziert dies noch nicht). Ein finales Rendering von Seedance 2.5 übernimmt `generate_audio` von seiner Draft-Aufgabe, also erstellen Sie den Draft stattdessen mit `false` neu.

model

string

Die ID des Modells, das aufgerufen werden soll. Unterstützte Modelle: seedance-1-0-pro-250528, seedance-1-0-pro-fast-251015, dreamina-seedance-2-0-260128, dreamina-seedance-2-0-fast-260128, dreamina-seedance-2-0-mini und dreamina-seedance-2-5-260628. Ein direkter v1-Aufruf an POST /proxy/byteplus/api/v3/contents/generations/tasks MUSS sie angeben: Der Proxy lehnt jeden anderen Wert und auch einen fehlenden Wert mit einem 400 ab. Sie steht NICHT in der `required`-Liste dieses Schemas, weil Comfy Router sie aus dem Pfadsegment `{model}` von /v2/models/byteplus/{model} füllt, sodass ein Router-Aufrufer sie weglässt.

omni_reference_task_type

string

Nur Seedance 2.5. Die Aufgabe, für die die Referenzmedien verwendet werden. Wird das Feld weggelassen, bedeutet das auto: Das Modell leitet die Aufgabe aus dem Prompt und den Referenzmedien ab, und eine Einstellung, die seiner Auslegung widerspricht (etwa `duration` oder `ratio` bei etwas, das es als Bearbeitung liest), wird erst aufgelöst, nachdem die Generierung begonnen hat, was abgerechnet wird. reference: Erzeugt ein neues Video mit der angeforderten `duration`, geleitet durch die Referenzbilder, -videos und -audios. edit: Ändert das verbundene Referenzvideo. Die Ausgabe behält die eigene Länge und das Seitenverhältnis des Quellclips, senden Sie daher `duration: -1` und lassen Sie `ratio` weg (oder senden Sie `adaptive`). extend: Setzt das Referenzvideo fort. Die Ausgabe ist nur das neu generierte Segment der angeforderten `duration`; ihr Seitenverhältnis folgt dem Clip. Ein expliziter Wert wird vom Anbieter beim Absenden validiert (`InvalidParameter.TaskTypeConstraint` / `TaskTypeMismatch`), sodass ein Wert, der nicht zur Anfrage passt, vor dem Start der Generierung fehlschlägt und nicht abgerechnet wird; bei auto gibt es diese Prüfung nicht. Diese Prüfung läuft nur auf dem nativen BytePlus-Zweig: Ein alternativer Anbieter-Zweig (beim Fallback oder über `model_provider` gewählt) hat kein Aufgaben-Typ-Feld, verwirft den Wert, und dieser Anbieter leitet die Aufgabe selbst ab, wie bei auto. Das Verwerfen wird in `X-Comfy-Router-Dropped-Params` offengelegt, in der Antwort der synchronen Run-Route und im `201` des Absendens in die Warteschlange. Die Route mit Warteschlange hat keinen Fallback und erreicht einen alternativen Zweig daher nur über `model_provider`.Mögliche Werte: `reference`, `edit`, `extend`

output_format

string

Standard:"\"mp4\""

Nur Seedance 2.5. Containerformat des Ausgabevideos. mp4: Allzweck-Container (H.264/AAC, yuv420p) mit breiter Kompatibilität und kleinerer Dateigröße. mov: Professioneller Container (H.264 High 4:4:4 Predictive/PCM, yuv444p) mit hoher Farbpräzision, geeignet für die Postproduktion; größere Dateigröße.Mögliche Werte: `mp4`, `mov`

ratio

string

Seitenverhältnis des generierten Videos. Standard für Seedance 2.0, 2.0 fast & 2.0 mini: adaptive. Generierung mit erstem Frame / erstem und letztem Frame bei Seedance 2.5: Die Ausgabe folgt dem Seitenverhältnis des ersten Frames, daher wird nur `adaptive` (oder das Weglassen des Feldes) akzeptiert; ein konkretes Seitenverhältnis wird vor dem Versand mit einem 400 abgelehnt. Seedance 2.0 akzeptiert in diesen Modi ein konkretes Seitenverhältnis.Mögliche Werte: `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `21:9`, `9:21`, `adaptive`

resolution

string

Videoauflösung. Standard für Seedance 2.5, 2.0, 2.0 fast & 2.0 mini, 1.0 lite: 720p. Standard für Seedance 1.0 pro & pro-fast: 1080p. Hinweis: Seedance 2.0, 2.0 fast & 2.0 mini unterstützen kein 1080p. Seedance 2.5 unterstützt 480p, 720p, 1080p und 4k.Mögliche Werte: `480p`, `720p`, `1080p`, `4k`

return_last_frame

boolean

Standard:"false"

Ob das Bild des letzten Frames des generierten Videos zurückgegeben wird. true: Gibt das Bild des letzten Frames des generierten Videos zurück. Nachdem Sie diesen Parameter auf true gesetzt haben, können Sie das Bild des letzten Frames über die Abfrage der Informationen zu einer Video-Generierungsaufgabe abrufen. Das Bild des letzten Frames liegt im PNG-Format vor, seine Pixelbreite und -höhe entsprechen denen des generierten Videos, und es enthält keine Wasserzeichen. Mit diesem Parameter können mehrere aufeinanderfolgende Videos generiert werden: Der letzte Frame des zuvor generierten Videos wird als erster Frame der nächsten Videoaufgabe verwendet, was eine schnelle Generierung mehrerer aufeinanderfolgender Videos ermöglicht. false: Gibt das Bild des letzten Frames des generierten Videos nicht zurück.

seed

integer

Seed-Ganzzahl zur Steuerung der Zufälligkeit. Bereich: [-1, 2^32-1]. -1 verwendet einen zufälligen Seed.Bereich: `-1` bis `4294967295`

service_tier

string

Service-Tier für die Verarbeitung. Seedance 2.5, 2.0 & 2.0 fast unterstützen flex (Offline-Inferenz) nicht.Mögliche Werte: `default`, `flex`

watermark

boolean

Standard:"false"

Ob das generierte Video ein Wasserzeichen enthält.

Generiert aus dem Schema, das Router unter `GET /v2/models/byteplus/dreamina-seedance-2-0-260128/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

content

object

Die Ausgabe nach Abschluss der Video-Generierungsaufgabe. Sie enthält die Download-URL des Ausgabevideos und, wenn BytePlus eine zurückgibt, die Download-URL seines letzten Frames. Sowohl `video_url` als auch `last_frame_url` werden auf den Comfy-Speicher umgehostet; alle anderen Felder hier stammen von BytePlus selbst. Nullable: BytePlus löscht die URLs 24 Stunden nach der Aufgabe, und ein danach abgefragtes Dokument einer erfolgreichen Aufgabe kann `content` fehlend oder null enthalten.

content.last_frame_url

string

Download-URL für den letzten Frame des generierten Videos, zurückgegeben, wenn die Anfrage `return_last_frame` gesetzt hat. Leiten Sie das Bildformat nicht aus dieser URL ab: BytePlus dokumentiert den letzten Frame auf der Anfrageseite als PNG, Router hostet die Bytes, die er erhält, erneut und bestimmt ihren Typ anhand des Content-Type des Upstreams oder einer Inhaltserkennung, und `image/jpeg` ist nur der letzte Rückfall, wenn beides fehlschlägt. Router hostet den letzten Frame erneut auf den Comfy-Speicher und schreibt dieses Feld um, daher ist es normalerweise eine Comfy-signierte URL, die bis zu 24 Stunden gültig ist: signiert für 24 Stunden beim Erzeugen und aus einem 23-Stunden-Memo wiedergegeben, sodass eine spätere Abfrage eine mit nur noch einer Stunde Restlaufzeit zurückgeben kann. Wenn das erneute Hosten nicht durchgeführt werden konnte, behält das Feld stattdessen BytePlus’ eigene URL, die BytePlus 24 Stunden nach der Aufgabe löscht. So oder so läuft der Link ab, laden Sie den Frame daher herunter, anstatt die URL zu speichern.

content.output_format

string

Containerformat des generierten Videos (mp4 oder mov), wenn BytePlus es in `content` verschachtelt. Seedance-Modelle geben es häufiger als NACHBAR AUF OBERSTER EBENE von `content` zurück, siehe das Feld `output_format` auf oberster Ebene, und Router liest, welches der beiden vorhanden ist.

content.upstream_expires_at

string (date-time)

RFC-3339-Zeitpunkt, zu dem die Upstream-URLs nicht mehr funktionieren: die früheste Signierungszeit plus die Gültigkeit, die die URLs selbst tragen, nie später als das `updated_at` der Aufgabe plus 24 Stunden (BytePlus’ dokumentierte URL-Lebensdauer), wenn `updated_at` vorhanden ist; andernfalls das `updated_at` der Aufgabe plus 24 Stunden. Nur vorhanden, wenn `upstream_video_url` oder `upstream_last_frame_url` vorhanden ist, und weggelassen, wenn keine der beiden Quellen eine Zeit liefert. Unabhängig von der Lebensdauer der erneut gehosteten `video_url` / `last_frame_url`.Format: `date-time`

content.upstream_last_frame_url

string

BytePlus’ eigene Download-URL für den letzten Frame, Byte für Byte neben der erneut gehosteten `last_frame_url` zurückgegeben, zu denselben Bedingungen wie `upstream_video_url`: nur für opt-in-Workspaces, nur Seedance 2.x, fehlt, sobald BytePlus sie löscht, und ein Bearer-Credential bis `upstream_expires_at`.

content.upstream_video_url

string

BytePlus’ eigene Download-URL für das Ausgabevideo, Byte für Byte neben der erneut gehosteten `video_url` zurückgegeben. Nur für Seedance-2.x-Aufgaben vorhanden, die von einem Workspace abgefragt werden, für den Comfy serverseitig opt-in aktiviert hat (es gibt keinen Anfrageparameter); für alle anderen fehlt sie, einschließlich eines Credentials, das keinem Workspace zugeordnet werden kann (etwa ein älterer API-Schlüssel ohne Workspace-Bindung), und sie fehlt, sobald BytePlus ihre URLs 24 Stunden nach der Generierung löscht. Sie ist eine vorsignierte Object-Storage-URL und damit ein Bearer-Credential: Wer sie besitzt, kann das Video bis zu ihrem Ablauf herunterladen, behandeln Sie sie daher wie ein Geheimnis. Sie läuft bei `upstream_expires_at` ab, und bei Seedance 2.5 begrenzt BytePlus sie auf 100 Downloads, wovon einer durch das erneute Hosten von Router selbst verbraucht wird.

content.video_url

string

Download-URL für das Ausgabevideo. Router hostet das Video erneut auf den Comfy-Speicher und schreibt dieses Feld um, daher ist es normalerweise eine Comfy-signierte URL, die bis zu 24 Stunden gültig ist: signiert für 24 Stunden beim Erzeugen und aus einem 23-Stunden-Memo wiedergegeben, sodass eine spätere Abfrage eine mit nur noch einer Stunde Restlaufzeit zurückgeben kann. Wenn das erneute Hosten nicht durchgeführt werden konnte, behält das Feld stattdessen BytePlus’ eigene URL, die BytePlus 24 Stunden nach der Aufgabe löscht und bei einigen Modellen auf 100 Downloads begrenzt. So oder so läuft der Link ab, laden Sie das Video daher herunter, anstatt die URL zu speichern.

created_at

integer

Der Zeitpunkt, zu dem die Aufgabe erstellt wurde. Der Wert ist ein UNIX-Zeitstempel in Sekunden.

duration

number

Die Dauer des generierten Videos in Sekunden. Als Zahl statt als Ganzzahl deklariert, weil BytePlus darin nicht konsistent ist: Video-Aufgaben wurden beobachtet, die ganze Sekunden zurückgaben, und benachbarte BytePlus-Oberflächen melden gebrochene Dauern, daher darf ein Client keinen ganzzahligen Wert annehmen. BytePlus’ eigenes Feld, zurückgegeben bei erfolgreichen Video-Aufgaben und unverändert weitergeleitet.

error

object

Die Fehlerinformationen. Wenn die Aufgabe erfolgreich ist, wird null zurückgegeben. Wenn die Aufgabe fehlschlägt, werden die Fehlerinformationen zurückgegeben.

error.code

string

Upstream-Fehlercode von ModelArk. SensitiveContentDetected, InputTextSensitiveContentDetected, InputImageSensitiveContentDetected, InputVideoSensitiveContentDetected, InputAudioSensitiveContentDetected, OutputTextSensitiveContentDetected, OutputImageSensitiveContentDetected, OutputVideoSensitiveContentDetected und OutputAudioSensitiveContentDetected kennzeichnen Ablehnungen durch die Inhaltsrichtlinie. Eine Familie kann einen durch Punkte getrennten Grund haben, etwa InputImageSensitiveContentDetected.PrivacyInformation, OutputVideoSensitiveContentDetected.PolicyViolation oder OutputImageSensitiveContentDetected.DeepFake. Dies ist ein offener String, kein Enum: andere Codes beschreiben Validierungs- und Anbieterfehler. Router erkennt Richtlinienfamilien in HTTP-400-Fehlerumschlägen und in HTTP-200-Antworten fehlgeschlagener Aufgaben, ohne Transportfehler zu überschreiben.

error.message

string

Die Fehlermeldung

id

string

Die ID der Video-Generierungsaufgabe

model

string

Der Name und die Version des Modells, das die Aufgabe verwendet

output_format

string

Containerformat des generierten Videos (mp4 oder mov), zurückgegeben auf der OBERSTEN EBENE als Geschwister von `content`. Genau dort liefert die Seedance-Video-Task-Abfrage es zurück. BytePlus-eigenes Feld, unverändert weitergegeben.

resolution

string

Die Auflösung des generierten Videos, zum Beispiel `1080p`. BytePlus-eigenes Feld, wird bei erfolgreichen Video-Aufgaben zurückgegeben und unverändert weitergegeben.

seed

integer

Der tatsächlich für die Aufgabe verwendete Generierungs-Seed. BytePlus-eigenes Feld, wird bei erfolgreichen Video-Aufgaben zurückgegeben und unverändert weitergegeben.Format: `int64`

status

string

Der Status der AufgabeMögliche Werte: `queued`, `running`, `cancelled`, `succeeded`, `failed`, `expired`

updated_at

integer

Der Zeitpunkt, an dem die Aufgabe zuletzt aktualisiert wurde. Der Wert ist ein UNIX-Zeitstempel in Sekunden.

usage

object

Die Token-Nutzung für die Anfrage

usage.completion_tokens

integer

Die Anzahl der vom Modell generierten Tokens

usage.total_tokens

integer

Beim Video-Generierungsmodell wird die Anzahl der Eingabe-Tokens nicht berechnet und beträgt standardmäßig 0. Daher gilt total_tokens = completion_tokens.

## Beispiele

### Eingaben
    
    
    {
      "content": [
        {
          "text": "A red fox trotting through a snowy pine forest",
          "type": "text"
        }
      ],
      "duration": 5,
      "ratio": "16:9",
      "resolution": "720p"
    }
    

### Ausgaben
    
    
    {
      "content": {
        "last_frame_url": "https://example.invalid/byteplus/seedance-1-0-pro-250528/last-frame",
        "video_url": "https://example.invalid/byteplus/seedance-1-0-pro-250528/generated.mp4"
      },
      "created_at": 1767225600,
      "duration": 5,
      "error": null,
      "id": "3f7a1b28-5c0d-4e91-8a6f-1b2c3d4e5f60",
      "model": "dreamina-seedance-2-0-260128",
      "output_format": "mp4",
      "resolution": "1080p",
      "seed": 1234567890123,
      "status": "succeeded",
      "updated_at": 1767225730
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code)

[Video Edit Replace Background](https://docs.comfy.org/de/development/comfy-router/models/bria/video-edit-replace-background/code)[Dreamina Seedance 2.0 Fast 260128](https://docs.comfy.org/de/development/comfy-router/models/byteplus/dreamina-seedance-2-0-fast-260128/code)
