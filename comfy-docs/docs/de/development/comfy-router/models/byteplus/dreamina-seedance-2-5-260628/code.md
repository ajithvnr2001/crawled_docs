---
url: https://docs.comfy.org/de/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code/
title: Dreamina Seedance 2.5 260628 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:01.545406+00:00
---

# Dreamina Seedance 2.5 260628 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code/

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

# Dreamina Seedance 2.5 260628 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie byteplus/dreamina-seedance-2-5-260628 über Comfy Router auf: Endpoint, Anfrageform und die Antwort von Router.

Seite kopierenSeite kopieren

API-Referenz für `byteplus/dreamina-seedance-2-5-260628`, bereitgestellt von Comfy Router über BytePlus. **Eingabe:** Text, Bild, Video, Audio · **Ausgabe:** Video + Audio

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `byteplus/dreamina-seedance-2-5-260628` **Endpunkt:** `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-5-260628`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "byteplus/dreamina-seedance-2-5-260628",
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
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const { data } = await comfy.models.run("byteplus/dreamina-seedance-2-5-260628", {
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
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-5-260628 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-5-260628/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Einzelnen.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "byteplus/dreamina-seedance-2-5-260628",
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
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungen erneut.
    const handle = await comfy.models.submit("byteplus/dreamina-seedance-2-5-260628", {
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
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-5-260628/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    
    # 2. Abfragen, bis status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-5-260628/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-5-260628/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Bereitstellende Anbieter

Dieses Modell wird direkt von Comfy Router bereitgestellt, sofern die Anfrage keinen anderen Anbieter angibt. Die folgenden Anbieter stellen es ebenfalls bereit, unter demselben Endpunkt und mit derselben Modell-ID, ausgewählt über den Query-Parameter `model_provider`.

  * **Comfy** (Standard): `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-5-260628`
  * **fal** , als `fal/fal-seedance-2.5`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-5-260628?model_provider=fal`
  * **Higgsfield** , als `higgsfield/higgsfield-seedance-2.5`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-5-260628?model_provider=higgsfield`
    * Limits: 480p, 720p, 1080p; 4–30 Sekunden (Standard 5)
    * Abgelehnt mit `invalid_input`: `draft`
    * Fallback: Wenn Higgsfield fehlschlägt, wird die Anfrage einmal auf BytePlus (dem Standardanbieter) wiederholt. Senden Sie `fallback_provider=false`, um dies zu deaktivieren. Bei abgelehnten Eingaben und BYOK-Anfragen greift kein Fallback.
  * **Runware** , als `runware/runware-seedance-2.5`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-5-260628?model_provider=runware`
    * Limits: 480p, 720p, 1080p
    * Abgelehnt mit `invalid_input`: `draft`
    * Fallback: Wenn Runware fehlschlägt, wird die Anfrage einmal auf BytePlus (dem Standardanbieter) wiederholt. Senden Sie `fallback_provider=false`, um dies zu deaktivieren. Bei abgelehnten Eingaben und BYOK-Anfragen greift kein Fallback.
  * **WaveSpeed** , als `wavespeed/wavespeed-seedance-2.5`: `POST https://api.comfy.org/v2/models/byteplus/dreamina-seedance-2-5-260628?model_provider=wavespeed`
    * Limits: 480p; 4–5 Sekunden (Standard 5)
    * Abgelehnt mit `invalid_input`: `draft`
    * Fallback: Wenn WaveSpeed fehlschlägt, wird die Anfrage einmal auf BytePlus (dem Standardanbieter) wiederholt. Senden Sie `fallback_provider=false`, um dies zu deaktivieren. Bei abgelehnten Eingaben und BYOK-Anfragen greift kein Fallback.

Der Standardwert von `strict_mode` ist false, daher übersetzt Router den auf dieser Seite dokumentierten nativen Request-Body in das eigene Schema des Anbieters und übersetzt die Antwort zurück. Siehe [`model_provider`, `strict_mode` und `fallback_provider`](https://docs.comfy.org/de/development/comfy-router/reference#post-v2modelsprovidermodel) in der API-Referenz und [Bereitstellende Anbieter](https://docs.comfy.org/de/development/comfy-router/providers) für jedes auf diese Weise geroutete Modell.

## Schema

### Eingaben

callback_url

string (uri)

Wird ignoriert. Aus Kompatibilität mit der Anfrageform von BytePlus akzeptiert, aber vor dem Absenden der Aufgabe entfernt, sodass nie ein Callback gesendet wird; fragen Sie stattdessen die Route für den Aufgabenstatus ab, um das Ergebnis zu erhalten.Format: `uri`

content

object[]

erforderlich

Der Eingabeinhalt, aus dem das Modell ein Video generiert

content[].audio_url

object

Eingabe-Audioobjekt. Nur Seedance 2.5, 2.0, 2.0 fast und 2.0 mini unterstützen Audio-Eingaben. Seedance 2.0, 2.0 fast und 2.0 mini können Audio nicht allein verwenden - sie müssen mindestens 1 Bild oder Video enthalten; Seedance 2.5 unterstützt reine Audio-Eingaben.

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

Die Aufgaben-ID, die beim Erstellen des Draft-Videos zurückgegeben wurde, als `draft` auf true gesetzt war.

content[].image_url

object

content[].image_url.url

string

erforderlich

Bildinhalt für die Generierung von Bild zu Video (wenn type “image_url” ist) Bild-URL: Stellen Sie sicher, dass die Bild-URL erreichbar ist. Base64-kodierter Inhalt: Das Format muss data:image/<format>;base64,<content> sein Asset-ID: Format asset://<ASSET_ID>

content[].role

string

Die Rolle/Position des Inhaltselements. Für Bilder: first_frame, last_frame oder reference_image. Für Videos: reference_video (nur Seedance 2.5, 2.0, 2.0 fast und 2.0 mini). Für Audio: reference_audio (nur Seedance 2.5, 2.0, 2.0 fast und 2.0 mini).Mögliche Werte: `first_frame`, `last_frame`, `reference_image`, `reference_video`, `reference_audio`

content[].text

string

Die Eingabetextinformationen für das Modell. Enthält den Text-Prompt und optionale Parameter.Text-Prompt (erforderlich): Beschreibung des zu generierenden Videos mit chinesischen und englischen Zeichen.Parameter (optional): Fügen Sie —[parameters] nach dem Text-Prompt hinzu, um die Spezifikationen des Videos zu steuern:

  * —resolution (—rs): 480p, 720p, 1080p (Standard: 720p)
  * —ratio (—rt): 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 9:21, adaptive (Standard: 16:9 oder adaptive)
  * —duration (—dur): 3-12 Sekunden (Standard: 5)
  * —framepersecond (—fps): 24 (Standard: 24)
  * —watermark (—wm): true/false (Standard: false)
  * —seed (—seed): -1 bis 2^32-1 (Standard: -1)
  * —camerafixed (—cf): true/false (Standard: false)

Beispiel: “A beautiful landscape —ratio 16:9 —resolution 720p —duration 5”Schutzmaßnahme auf Comfy-Seite, keine Einschränkung von BytePlus. BytePlus veröffentlicht kein Limit für die Textlänge und akzeptierte im Test 40.000 Zeichen (2026-09-17). Gezählt werden Zeichen, nicht Bytes, sodass ein Multi-Byte-Prompt auf der Leitung ein Vielfaches dieser Größe haben kann. Die Grenze betrifft nur dieses eine Feld, nicht die Anfrage: `content` ist ein Array, und das Body-Limit pro Anfrage begrenzt das gesamte Dokument. Comfy Router (/v2/models/byteplus/{model}) ist die Oberfläche, die sie durchsetzt; bei einem direkten v1 /proxy-Aufruf antwortet stattdessen der Validator von BytePlus. Der Wert ist weit über dem realen Verkehr angesetzt, damit er nie über einen echten Prompt entscheidet. Erhöhen Sie ihn, wenn ein Aufrufer mehr benötigt.

content[].type

string

erforderlich

Der Typ des EingabeinhaltsMögliche Werte: `text`, `image_url`, `video_url`, `audio_url`, `draft_task`

content[].video_url

object

Eingabe-Videoobjekt. Nur Seedance 2.5, 2.0, 2.0 fast und 2.0 mini unterstützen Video-Eingaben.

content[].video_url.url

string

erforderlich

Video-URL oder Asset-ID. Video-URL: Öffentliche URL des Videos (mp4, mov). Asset-ID: Format asset://<ASSET_ID>

draft

boolean

Standard:"false"

Nur Seedance 2.5. Generiert ein Draft-Video in 480p; die Auflösung muss 480p sein. Übergeben Sie die zurückgegebene Aufgaben-ID in einem `draft_task`-Inhaltselement, um das finale Video zu rendern. Diese Anfrage legt die Auflösung des finalen Videos fest, einschließlich 4k; wenn die Auflösung weggelassen wird, hat das finale Video 1080p. Die Draft-Aufgaben-ID bleibt 7 Tage lang gültig.

duration

integer

Videodauer in Sekunden. Seedance 2.5: [4,30] oder -1 (automatisch).Mögliche Werte: `-1`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `26`, `27`, `28`, `29`, `30`

execution_expires_after

integer

Zeitlimit für die Aufgabe in Sekunden. Standard 172800 (48h). Bereich: [3600, 259200].Bereich: `3600` bis `259200`

generate_audio

boolean

Standard:"true"

Unterstützt von Seedance 2.5, 2.0, 2.0 fast und 2.0 mini. Ob das generierte Video Audio enthält, das mit den Bildern synchronisiert ist. true: Das Modell gibt ein Video mit synchronisiertem Audio aus. false: Das Modell gibt ein stummes Video aus.Bei Modellen, die dies unterstützen, wird die generierte Audiospur vom Anbieter getrennt vom Video einer Inhaltsprüfung unterzogen; eine Ablehnung dort wird als `content_policy_violation` gemeldet und kann, da sich das Audio bei jedem Lauf unterscheidet, bei einer Eingabe, die der Anbieter ansonsten akzeptiert, sporadisch auftreten. Senden Sie in diesem Fall `false` für ein stummes Video; das hilft nur, wenn das Audio die abgelehnte Modalität war, die eine synchrone Router-Antwort als `refusal_subject: output_audio` benennt (eine Anfrage in der Warteschlange identifiziert sie noch nicht). Ein finales Rendering von Seedance 2.5 erbt `generate_audio` von seiner Draft-Aufgabe; erstellen Sie den Draft daher stattdessen mit `false` neu.

model

string

Die ID des aufzurufenden Modells. Unterstützte Modelle: seedance-1-0-pro-250528, seedance-1-0-pro-fast-251015, dreamina-seedance-2-0-260128, dreamina-seedance-2-0-fast-260128, dreamina-seedance-2-0-mini und dreamina-seedance-2-5-260628. Ein direkter v1-Aufruf an POST /proxy/byteplus/api/v3/contents/generations/tasks MUSS ihn angeben: Der Proxy lehnt jeden anderen Wert sowie einen fehlenden Wert mit einem 400 ab. Er steht NICHT in der `required`-Liste dieses Schemas, weil Comfy Router ihn aus dem `{model}`-Pfadsegment von /v2/models/byteplus/{model} füllt, sodass ein Router-Aufrufer ihn weglässt.

omni_reference_task_type

string

Nur Seedance 2.5. Die Aufgabe, für die die Referenzmedien verwendet werden. Wird das Feld weggelassen, bedeutet das auto: Das Modell leitet die Aufgabe aus dem Prompt und den Referenzmedien ab. Eine Einstellung, die seiner Auslegung widerspricht (etwa `duration` oder `ratio` bei etwas, das es als Bearbeitung liest), wird erst aufgelöst, nachdem die Generierung begonnen hat; diese wird abgerechnet. reference: Erzeugt ein neues Video mit der angeforderten `duration`, geleitet durch die Referenzbilder, Referenzvideos und Referenzaudio. edit: Ändert das verbundene Referenzvideo. Die Ausgabe behält die eigene Länge und das Seitenverhältnis des Quellclips, senden Sie also `duration: -1` und lassen Sie `ratio` weg (oder senden Sie `adaptive`). extend: Setzt das Referenzvideo fort. Die Ausgabe ist nur das neu generierte Segment mit der angeforderten `duration`; ihr Seitenverhältnis folgt dem Clip. Ein expliziter Wert wird vom Anbieter beim Absenden validiert (`InvalidParameter.TaskTypeConstraint` / `TaskTypeMismatch`). Ein Wert, der nicht zur Anfrage passt, schlägt daher vor dem Start der Generierung fehl und wird nicht abgerechnet; bei auto gibt es keine solche Prüfung. Diese Prüfung erfolgt nur auf dem nativen BytePlus-Zweig: Ein alternativer Anbieter-Zweig (beim Fallback oder ausgewählt mit `model_provider`) hat kein Feld für den Aufgabentyp, verwirft den Wert, und dieser Anbieter leitet die Aufgabe selbst ab, wie bei auto. Das Verwerfen wird in `X-Comfy-Router-Dropped-Params` offengelegt: in der Antwort der synchronen Ausführungsroute und in der `201`-Antwort auf das Absenden in die Warteschlange. Die Warteschlangen-Route hat keinen Fallback und erreicht einen alternativen Zweig daher nur über `model_provider`.Mögliche Werte: `reference`, `edit`, `extend`

output_format

string

Standard:"\"mp4\""

Nur Seedance 2.5. Containerformat des Ausgabevideos. mp4: Allzweck-Container (H.264/AAC, yuv420p) mit breiter Kompatibilität und kleinerer Dateigröße. mov: Professioneller Container (H.264 High 4:4:4 Predictive/PCM, yuv444p) mit hoher Farbpräzision, geeignet für die Postproduktion; größere Dateigröße.Mögliche Werte: `mp4`, `mov`

ratio

string

Seitenverhältnis des generierten Videos. Standard für Seedance 2.0, 2.0 fast und 2.0 mini: adaptive. Generierung mit dem ersten Frame bzw. mit erstem und letztem Frame bei Seedance 2.5: Die Ausgabe folgt dem Seitenverhältnis des ersten Frames, daher wird nur `adaptive` (oder das Weglassen des Feldes) akzeptiert; ein konkretes Seitenverhältnis wird vor dem Versand mit einem 400 abgelehnt. Seedance 2.0 akzeptiert in diesen Modi ein konkretes Seitenverhältnis.Mögliche Werte: `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `21:9`, `9:21`, `adaptive`

resolution

string

Videoauflösung. Standard für Seedance 2.5, 2.0, 2.0 fast, 2.0 mini und 1.0 lite: 720p. Standard für Seedance 1.0 pro und pro-fast: 1080p. Hinweis: Seedance 2.0, 2.0 fast und 2.0 mini unterstützen 1080p nicht. Seedance 2.5 unterstützt 480p, 720p, 1080p und 4k.Mögliche Werte: `480p`, `720p`, `1080p`, `4k`

return_last_frame

boolean

Standard:"false"

Ob das Bild des letzten Frames des generierten Videos zurückgegeben werden soll. true: Gibt das Bild des letzten Frames des generierten Videos zurück. Nachdem Sie diesen Parameter auf true gesetzt haben, können Sie das Bild des letzten Frames abrufen, indem Sie die Informationen zu einer Videogenerierungsaufgabe abfragen. Das Bild des letzten Frames liegt im PNG-Format vor, seine Pixelbreite und -höhe entsprechen denen des generierten Videos, und es enthält keine Wasserzeichen. Mit diesem Parameter können mehrere aufeinanderfolgende Videos generiert werden: Der letzte Frame des zuvor generierten Videos wird als erster Frame der nächsten Videoaufgabe verwendet, wodurch sich mehrere aufeinanderfolgende Videos schnell generieren lassen. false: Gibt das Bild des letzten Frames des generierten Videos nicht zurück.

seed

integer

Ganzzahliger Seed zur Steuerung der Zufälligkeit. Bereich: [-1, 2^32-1]. -1 verwendet einen zufälligen Seed.Bereich: `-1` bis `4294967295`

service_tier

string

Service-Tier für die Verarbeitung. Seedance 2.5, 2.0 und 2.0 fast unterstützen flex (Offline-Inferenz) nicht.Mögliche Werte: `default`, `flex`

watermark

boolean

Standard:"false"

Ob das generierte Video ein Wasserzeichen enthält.

Generiert aus dem Schema, das Router unter `GET /v2/models/byteplus/dreamina-seedance-2-5-260628/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

content

object

Die Ausgabe nach Abschluss der Video-Generierungsaufgabe. Sie enthält die Download-URL des ausgegebenen Videos und, sofern BytePlus eine zurückgibt, die Download-URL seines letzten Frames. Sowohl `video_url` als auch `last_frame_url` werden erneut auf den Comfy-Speicher gehostet; jedes andere Feld hier stammt von BytePlus selbst. Nullable: BytePlus löscht die URLs 24 Stunden nach der Aufgabe, und ein erfolgreiches Dokument, das danach abgefragt wird, kann `content` fehlend oder null enthalten.

content.last_frame_url

string

Download-URL für den letzten Frame des generierten Videos, die zurückgegeben wird, wenn die Anfrage `return_last_frame` gesetzt hat. Leiten Sie das Bildformat nicht aus dieser URL ab: BytePlus dokumentiert den letzten Frame auf der Anfrageseite als PNG, Router hostet die Bytes, die er erhält, erneut und bestimmt deren Typ anhand des Content-Type der Upstream-Antwort oder eines Content-Sniffings, und `image/jpeg` ist nur der letzte Rückfall, wenn beides fehlschlägt. Router hostet den letzten Frame erneut auf den Comfy-Speicher und schreibt dieses Feld um, sodass es normalerweise eine von Comfy signierte URL mit bis zu 24 Stunden Gültigkeit ist: beim Ausstellen für 24 Stunden signiert und aus einem 23-Stunden-Memo erneut ausgeliefert, sodass eine spätere Abfrage eine URL mit nur noch einer Stunde Restgültigkeit zurückgeben kann. Konnte das erneute Hosten nicht durchgeführt werden, behält das Feld stattdessen BytePlus’ eigene URL, die BytePlus 24 Stunden nach der Aufgabe löscht. So oder so läuft der Link ab: Laden Sie den Frame daher herunter, statt die URL zu speichern.

content.output_format

string

Containerformat des generierten Videos (mp4 oder mov), wenn BytePlus es innerhalb von `content` verschachtelt. Seedance-Modelle geben es häufiger als TOP-LEVEL-Geschwister von `content` zurück, siehe das Feld `output_format` auf oberster Ebene; Router liest, welches der beiden vorhanden ist.

content.upstream_expires_at

string (date-time)

RFC-3339-Zeitpunkt, zu dem die Upstream-URLs nicht mehr funktionieren: der früheste Signierzeitpunkt plus die Gültigkeit, die die URLs selbst tragen, nie später als `updated_at` der Aufgabe plus 24 Stunden (die von BytePlus dokumentierte Lebensdauer der URLs), wenn `updated_at` vorhanden ist; andernfalls `updated_at` der Aufgabe plus 24 Stunden. Nur vorhanden, wenn `upstream_video_url` oder `upstream_last_frame_url` vorhanden ist, und weggelassen, wenn keine der beiden Quellen eine Zeit liefert. Unabhängig von der Lebensdauer der erneut gehosteten `video_url` / `last_frame_url`.Format: `date-time`

content.upstream_last_frame_url

string

BytePlus’ eigene Download-URL für den letzten Frame, die bytegenau neben der erneut gehosteten `last_frame_url` zurückgegeben wird, zu denselben Bedingungen wie `upstream_video_url`: nur für Workspaces, die dem zugestimmt haben, nur für Seedance 2.x, fehlend, sobald BytePlus sie löscht, und bis `upstream_expires_at` ein Bearer-Credential.

content.upstream_video_url

string

BytePlus’ eigene Download-URL für das ausgegebene Video, die bytegenau neben der erneut gehosteten `video_url` zurückgegeben wird. NUR für Seedance 2.x-Aufgaben vorhanden, die von einem Workspace abgefragt werden, für den Comfy serverseitig zugestimmt hat (es gibt keinen Anforderungsparameter); für alle anderen fehlend, auch für ein Credential, das keinem Workspace zugeordnet werden kann (etwa ein älterer API-Schlüssel ohne Workspace-Bezug), und fehlend, sobald BytePlus seine URLs 24 Stunden nach der Generierung löscht. Es handelt sich um eine vorsignierte Objektspeicher-URL und damit um ein Bearer-Credential: Wer sie besitzt, kann das Video bis zum Ablauf herunterladen, behandeln Sie sie daher wie ein Geheimnis. Sie läuft zum Zeitpunkt `upstream_expires_at` ab, und bei Seedance 2.5 begrenzt BytePlus sie auf 100 Downloads, von denen einer durch das erneute Hosten von Router selbst verbraucht wird.

content.video_url

string

Download-URL für das ausgegebene Video. Router hostet das Video erneut auf den Comfy-Speicher und schreibt dieses Feld um, sodass es normalerweise eine von Comfy signierte URL mit bis zu 24 Stunden Gültigkeit ist: beim Ausstellen für 24 Stunden signiert und aus einem 23-Stunden-Memo erneut ausgeliefert, sodass eine spätere Abfrage eine URL mit nur noch einer Stunde Restgültigkeit zurückgeben kann. Konnte das erneute Hosten nicht durchgeführt werden, behält das Feld stattdessen BytePlus’ eigene URL, die BytePlus 24 Stunden nach der Aufgabe löscht und bei manchen Modellen auf 100 Downloads begrenzt. So oder so läuft der Link ab: Laden Sie das Video daher herunter, statt die URL zu speichern.

created_at

integer

Der Zeitpunkt, zu dem die Aufgabe erstellt wurde. Der Wert ist ein UNIX-Zeitstempel in Sekunden.

duration

number

Die Dauer des generierten Videos in Sekunden. Sie ist als Zahl und nicht als Integer deklariert, weil BytePlus hier nicht konsistent ist: Bei Videoaufgaben wurden ganzzahlige Sekunden beobachtet, während andere BytePlus-Oberflächen gebrochene Dauern melden. Ein Client darf daher keinen ganzzahligen Wert annehmen. BytePlus’ eigenes Feld, das bei erfolgreichen Videoaufgaben zurückgegeben und unverändert weitergegeben wird.

error

object

Die Fehlerinformation. Wenn die Aufgabe erfolgreich ist, wird null zurückgegeben. Wenn die Aufgabe fehlschlägt, wird die Fehlerinformation zurückgegeben.

error.code

string

Fehlercode von Upstream ModelArk. SensitiveContentDetected, InputTextSensitiveContentDetected, InputImageSensitiveContentDetected, InputVideoSensitiveContentDetected, InputAudioSensitiveContentDetected, OutputTextSensitiveContentDetected, OutputImageSensitiveContentDetected, OutputVideoSensitiveContentDetected und OutputAudioSensitiveContentDetected kennzeichnen Ablehnungen durch die Inhaltsrichtlinie. Eine Familie kann einen durch Punkt getrennten Grund tragen, etwa InputImageSensitiveContentDetected.PrivacyInformation, OutputVideoSensitiveContentDetected.PolicyViolation oder OutputImageSensitiveContentDetected.DeepFake. Dies ist eine offene Zeichenkette, kein Enum: Andere Codes beschreiben Validierungs- und Anbieterfehler. Router erkennt Richtlinienfamilien in HTTP 400-Fehlerhüllen und in HTTP 200-Antworten auf fehlgeschlagene Aufgaben, ohne Transportfehler zu überschreiben.

error.message

string

Die Fehlermeldung

id

string

Die ID der Video-Generierungsaufgabe

model

string

Der Name und die Version des von der Aufgabe verwendeten Modells

output_format

string

Containerformat des generierten Videos (mp4 oder mov), zurückgegeben auf OBERSTER EBENE als Geschwister von `content`. Genau dort liefert die Seedance-Videoabfrage den Wert. Ein eigenes Feld von BytePlus, unverändert weitergegeben.

resolution

string

Die Auflösung des generierten Videos, zum Beispiel `1080p`. Ein eigenes Feld von BytePlus, das bei erfolgreichen Videoaufgaben zurückgegeben und unverändert weitergegeben wird.

seed

integer

Der tatsächlich für die Aufgabe verwendete Generierungs-Seed. Ein eigenes Feld von BytePlus, das bei erfolgreichen Videoaufgaben zurückgegeben und unverändert weitergegeben wird.Format: `int64`

status

string

Der Zustand der AufgabeMögliche Werte: `queued`, `running`, `cancelled`, `succeeded`, `failed`, `expired`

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

Bei Videogenerierungsmodellen wird die Anzahl der Eingabe-Tokens nicht berechnet und ist standardmäßig 0. Daher gilt: total_tokens = completion_tokens.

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
      "model": "dreamina-seedance-2-5-260628",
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code)

[Dreamina Seedance 2.0 Mini](https://docs.comfy.org/de/development/comfy-router/models/byteplus/dreamina-seedance-2-0-mini/code)[Dreamina Seedance 2.5 Flash 261115](https://docs.comfy.org/de/development/comfy-router/models/byteplus/dreamina-seedance-2-5-flash-261115/code)
