---
url: https://docs.comfy.org/de/development/comfy-router/models/byteplus/seedance-1-0-pro-fast-251015/code/
title: Seedance 1.0 Pro Fast 251015 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:02.002265+00:00
---

# Seedance 1.0 Pro Fast 251015 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/byteplus/seedance-1-0-pro-fast-251015/code/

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



BytePlus

# Seedance 1.0 Pro Fast 251015 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie byteplus/seedance-1-0-pro-fast-251015 über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `byteplus/seedance-1-0-pro-fast-251015`, bereitgestellt von Comfy Router von BytePlus. **Eingabe:** Text, Bild · **Ausgabe:** Video

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. **Modell-ID:** `byteplus/seedance-1-0-pro-fast-251015` **Endpunkt:** `POST https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-fast-251015`

  * Auf das Ergebnis warten

  * Einreihen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "byteplus/seedance-1-0-pro-fast-251015",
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
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("byteplus/seedance-1-0-pro-fast-251015", {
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
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-fast-251015 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-fast-251015/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder aus einem anderen abgeholt. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abholung im Detail.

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
                "byteplus/seedance-1-0-pro-fast-251015",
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
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("byteplus/seedance-1-0-pro-fast-251015", {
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
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage führt hier zu einer Ablehnung.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-fast-251015/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"text\":\"A red fox trotting through a snowy pine forest\",\"type\":\"text\"}], \"duration\": 5, \"ratio\": \"16:9\", \"resolution\": \"720p\"}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-fast-251015/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/byteplus/seedance-1-0-pro-fast-251015/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

callback_url

string (uri)

Wird ignoriert. Wird aus Kompatibilität mit der BytePlus-Anfrageform akzeptiert, aber vor dem Absenden der Aufgabe entfernt, sodass niemals ein Callback gesendet wird; fragen Sie stattdessen die Route für den Aufgabenstatus ab, um das Ergebnis zu erhalten.Format: `uri`

content

object[]

erforderlich

Der Eingabeinhalt, aus dem das Modell ein Video generiert

content[].audio_url

object

Eingabe-Audio-Objekt. Nur Seedance 2.5, 2.0, 2.0 fast und 2.0 mini unterstützen Audio-Eingaben. Seedance 2.0, 2.0 fast und 2.0 mini können Audio nicht allein verwenden - sie müssen mindestens 1 Bild oder Video enthalten; Seedance 2.5 unterstützt reine Audio-Eingaben.

content[].audio_url.url

string

erforderlich

Audio-URL, Base64-Kodierung oder Asset-ID. Audio-URL: Öffentliche URL des Audios (wav, mp3). Base64: Format data:audio/<format>;base64,<content> Asset-ID: Format asset://<ASSET_ID>

content[].draft_task

object

Nur Seedance 2.5. Die Draft-Aufgabe, die als finales Video gerendert werden soll. Sie muss das einzige Inhaltselement sein. Das finale Video übernimmt Prompt, Eingabe-Assets, Dauer, Seitenverhältnis, Seed, generate_audio und omni_reference_task_type der Draft-Aufgabe; senden Sie diese nicht erneut. Legen Sie die Auflösung in dieser Anfrage für die Ausgabestufe des finalen Videos fest, einschließlich 4k; wenn sie weggelassen wird, ist das finale Video 1080p.

content[].draft_task.id

string

erforderlich

Die Aufgaben-ID, die zurückgegeben wurde, als das Draft-Video mit `draft` auf true erstellt wurde.

content[].image_url

object

content[].image_url.url

string

erforderlich

Bildinhalt für die Generierung von Bild zu Video (wenn type „image_url“ ist) Bild-URL: Stellen Sie sicher, dass die Bild-URL erreichbar ist. Base64-kodierter Inhalt: Das Format muss data:image/<format>;base64,<content> sein Asset-ID: Format asset://<ASSET_ID>

content[].role

string

Die Rolle/Position des Inhaltselements. Für Bilder: first_frame, last_frame oder reference_image. Für Videos: reference_video (nur Seedance 2.5, 2.0, 2.0 fast und 2.0 mini). Für Audio: reference_audio (nur Seedance 2.5, 2.0, 2.0 fast und 2.0 mini).Mögliche Werte: `first_frame`, `last_frame`, `reference_image`, `reference_video`, `reference_audio`

content[].text

string

Die Eingabetextinformationen für das Modell. Enthält den Text-Prompt und optionale Parameter.Text-Prompt (erforderlich): Beschreibung des zu generierenden Videos in chinesischen und englischen Zeichen.Parameter (optional): Fügen Sie —[parameters] nach dem Text-Prompt hinzu, um die Video-Spezifikationen zu steuern:

  * —resolution (—rs): 480p, 720p, 1080p (Standard: 720p)
  * —ratio (—rt): 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, 9:21, adaptive (Standard: 16:9 oder adaptive)
  * —duration (—dur): 3-12 Sekunden (Standard: 5)
  * —framepersecond (—fps): 24 (Standard: 24)
  * —watermark (—wm): true/false (Standard: false)
  * —seed (—seed): -1 bis 2^32-1 (Standard: -1)
  * —camerafixed (—cf): true/false (Standard: false)

Beispiel: „A beautiful landscape —ratio 16:9 —resolution 720p —duration 5“Schutzgrenze auf Comfy-Seite, keine BytePlus-Vorgabe. BytePlus veröffentlicht kein Limit für die Textlänge und akzeptierte im Test 40.000 Zeichen (2026-09-17). Gezählt werden Zeichen, nicht Bytes, sodass ein Multi-Byte-Prompt auf der Leitung ein Vielfaches dieser Größe haben kann. Die Grenze betrifft nur dieses eine Feld, nicht die Anfrage: `content` ist ein Array, und das Body-Limit pro Anfrage begrenzt das gesamte Dokument. Comfy Router (/v2/models/byteplus/{model}) ist die Oberfläche, die sie durchsetzt; bei einem direkten v1-/proxy-Aufruf antwortet stattdessen der Validator von BytePlus. Der Wert ist weit über dem realen Verkehr angesetzt, damit er nie über einen echten Prompt entscheidet. Erhöhen Sie ihn, wenn ein Aufrufer mehr benötigt.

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

Nur Seedance 2.5. Generiert ein Draft-Video in 480p; die Auflösung muss 480p sein. Übergeben Sie die zurückgegebene Aufgaben-ID in einem `draft_task`-Inhaltselement, um das finale Video zu rendern. Diese Anfrage legt die Auflösung des finalen Videos fest, einschließlich 4k; wenn die Auflösung weggelassen wird, ist das finale Video 1080p. Die ID der Draft-Aufgabe bleibt 7 Tage gültig.

duration

integer

Videodauer in Sekunden. Seedance 1.0 pro und 1.0 pro fast: [2,12].Mögliche Werte: `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`

execution_expires_after

integer

Zeitüberschreitungsschwelle für Aufgaben in Sekunden. Standard 172800 (48h). Bereich: [3600, 259200].Bereich: `3600` bis `259200`

generate_audio

boolean

Standard:"true"

Unterstützt von Seedance 2.5, 2.0, 2.0 fast und 2.0 mini. Ob das generierte Video Audio enthält, das mit dem Bild synchronisiert ist. true: Das Modell gibt ein Video mit synchronisiertem Audio aus. false: Das Modell gibt ein stummes Video aus. Bei Modellen, die dies unterstützen, wird die generierte Audiospur vom Anbieter getrennt vom Video auf ihren Inhalt geprüft; eine Ablehnung wird dort als `content_policy_violation` gemeldet und kann, weil sich das Audio bei jedem Lauf unterscheidet, für eine Eingabe, die der Anbieter ansonsten akzeptiert, unregelmäßig auftreten. Senden Sie `false` für ein stummes Video, falls das passiert; das hilft nur, wenn das Audio die abgelehnte Modalität war, was eine synchrone Router-Antwort als `refusal_subject: output_audio` benennt (eine in der Warteschlange befindliche Anfrage identifiziert es noch nicht). Ein finales Rendering von Seedance 2.5 übernimmt `generate_audio` von seiner Draft-Aufgabe, legen Sie den Draft daher stattdessen mit `false` neu an.

model

string

Die ID des aufzurufenden Modells. Unterstützte Modelle: seedance-1-0-pro-250528, seedance-1-0-pro-fast-251015, dreamina-seedance-2-0-260128, dreamina-seedance-2-0-fast-260128, dreamina-seedance-2-0-mini und dreamina-seedance-2-5-260628. Ein direkter v1-Aufruf von POST /proxy/byteplus/api/v3/contents/generations/tasks MUSS sie angeben: der Proxy lehnt jeden anderen Wert und auch ein Weglassen mit einem 400 ab. Sie steht NICHT in der `required`-Liste dieses Schemas, weil Comfy Router sie aus dem `{model}`-Pfadsegment von /v2/models/byteplus/{model} füllt, ein Router-Aufrufer lässt sie daher weg.

omni_reference_task_type

string

Nur Seedance 2.5. Die Aufgabe, für die die Referenzmedien verwendet werden. Weggelassen bedeutet automatisch: Das Modell leitet die Aufgabe aus dem Prompt und den Referenzmedien ab, und eine Einstellung, die seiner Auslegung widerspricht (etwa `duration` oder `ratio` bei dem, was es als Bearbeitung liest), wird erst aufgelöst, nachdem die Generierung begonnen hat, was berechnet wird. reference: Generiert ein neues Video mit der angeforderten `duration`, geleitet durch die Referenzbilder, -videos und -audios. edit: Ändert das verbundene Referenzvideo. Die Ausgabe behält Länge und Seitenverhältnis des Quellclips bei, senden Sie daher `duration: -1` und lassen Sie `ratio` weg (oder senden Sie `adaptive`). extend: Setzt das Referenzvideo fort. Die Ausgabe ist nur das neu generierte Segment mit der angeforderten `duration`; ihr Seitenverhältnis folgt dem Clip. Ein expliziter Wert wird vom Anbieter beim Absenden validiert (`InvalidParameter.TaskTypeConstraint` / `TaskTypeMismatch`), ein Wert, der nicht zur Anfrage passt, schlägt daher vor Beginn der Generierung fehl und wird nicht berechnet; auto hat keine solche Prüfung. Diese Prüfung läuft nur auf dem nativen BytePlus-Zweig: Ein alternativer Anbieter-Zweig (beim Fallback oder gewählt über `model_provider`) hat kein Task-Typ-Feld, verwirft den Wert, und dieser Anbieter leitet die Aufgabe selbst ab, wie bei auto. Das Verwerfen wird in `X-Comfy-Router-Dropped-Params` offengelegt, in der Antwort der synchronen Ausführungsroute und im `201` des Warteschlangen-Absendens. Die Warteschlangen-Route hat keinen Fallback, sie erreicht einen alternativen Zweig daher nur über `model_provider`.Mögliche Werte: `reference`, `edit`, `extend`

output_format

string

Standard:"\"mp4\""

Nur Seedance 2.5. Containerformat des Ausgabevideos. mp4: Allzweck-Container (H.264/AAC, yuv420p) mit breiter Kompatibilität und kleinerer Dateigröße. mov: Professioneller Container (H.264 High 4:4:4 Predictive/PCM, yuv444p) mit hoher Farbpräzision, geeignet für die Postproduktion; größere Dateigröße.Mögliche Werte: `mp4`, `mov`

ratio

string

Seitenverhältnis des generierten Videos. Seedance 2.0, 2.0 fast & 2.0 mini Standard: adaptive. Seedance 2.5 Generierung mit erstem Frame / erstem und letztem Frame: Die Ausgabe folgt dem Seitenverhältnis des ersten Frames, akzeptiert wird daher nur `adaptive` (oder das Weglassen des Feldes); ein konkretes Seitenverhältnis wird vor dem Versand mit einem 400 abgelehnt. Seedance 2.0 akzeptiert in diesen Modi ein konkretes Seitenverhältnis.Mögliche Werte: `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `21:9`, `9:21`, `adaptive`

resolution

string

Videoauflösung. Seedance 2.5, 2.0, 2.0 fast & 2.0 mini, 1.0 lite Standard: 720p. Seedance 1.0 pro & pro-fast Standard: 1080p. Hinweis: Seedance 2.0, 2.0 fast & 2.0 mini unterstützen 1080p nicht. Seedance 2.5 unterstützt 480p, 720p, 1080p und 4k.Mögliche Werte: `480p`, `720p`, `1080p`, `4k`

return_last_frame

boolean

Standard:"false"

Ob das Bild des letzten Frames des generierten Videos zurückgegeben wird. true: Gibt das Bild des letzten Frames des generierten Videos zurück. Nachdem Sie diesen Parameter auf true gesetzt haben, können Sie das Bild des letzten Frames über die Abfrage der Informationen zu einer Video-Generierungsaufgabe abrufen. Das Bild des letzten Frames liegt im PNG-Format vor, seine Pixelbreite und -höhe stimmen mit denen des generierten Videos überein, und es enthält keine Wasserzeichen. Mit diesem Parameter können mehrere aufeinanderfolgende Videos generiert werden: Der letzte Frame des zuvor generierten Videos wird als erster Frame der nächsten Videoaufgabe verwendet, was eine schnelle Generierung mehrerer aufeinanderfolgender Videos ermöglicht. false: Gibt das Bild des letzten Frames des generierten Videos nicht zurück.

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

Generiert aus dem Schema, das Router unter `GET /v2/models/byteplus/seedance-1-0-pro-fast-251015/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

content

object

Die Ausgabe nach Abschluss der Video-Generierungsaufgabe. Sie enthält die Download-URL des ausgegebenen Videos und, wenn BytePlus eine zurückgibt, die Download-URL seines letzten Frames. Sowohl `video_url` als auch `last_frame_url` werden auf den Comfy-Speicher umgehostet (RE-HOSTED); alle anderen Felder hier stammen von BytePlus selbst. Nullable: BytePlus löscht die URLs 24 Stunden nach der Aufgabe, und ein erfolgreiches Dokument, das danach abgefragt wird, kann `content` fehlend oder als null enthalten.

content.last_frame_url

string

Download-URL für das letzte Frame des generierten Videos. Sie wird zurückgegeben, wenn die Anfrage `return_last_frame` gesetzt hat. Leiten Sie das Bildformat nicht aus dieser URL ab: BytePlus dokumentiert das letzte Frame auf der Anfrageseite als PNG, Router hostet die Bytes, die es erhält, neu und bestimmt ihren Typ anhand des Upstream-Content-Type oder eines Content-Sniffs, und `image/jpeg` ist nur der letzte Ausweg, wenn beides fehlschlägt. Router hostet das letzte Frame auf den Comfy-Speicher um und schreibt dieses Feld neu. Es ist daher normalerweise eine von Comfy signierte URL, die bis zu 24 Stunden gültig ist: beim Erzeugen für 24 Stunden signiert und aus einem 23-Stunden-Memo erneut ausgegeben, sodass eine spätere Abfrage eine URL zurückgeben kann, die nur noch eine Stunde gültig ist. Konnte das Umhosten nicht durchgeführt werden, behält das Feld stattdessen BytePlus’ eigene URL, die BytePlus 24 Stunden nach der Aufgabe löscht. So oder so läuft der Link ab, laden Sie das Frame daher herunter, anstatt die URL zu speichern.

content.output_format

string

Containerformat des generierten Videos (mp4 oder mov), wenn BytePlus es in `content` verschachtelt. Seedance-Modelle geben es häufiger als Geschwisterfeld auf oberster Ebene von `content` zurück (siehe das Feld `output_format` auf oberster Ebene), und Router liest, welches der beiden vorhanden ist.

content.upstream_expires_at

string (date-time)

RFC-3339-Zeitpunkt, ab dem die Upstream-URLs nicht mehr funktionieren: der früheste Signierungszeitpunkt plus die Gültigkeit, die die URLs selbst mitbringen, nie später als `updated_at` der Aufgabe plus 24 Stunden (die von BytePlus dokumentierte Lebensdauer der URL), wenn `updated_at` vorhanden ist, andernfalls `updated_at` der Aufgabe plus 24 Stunden. Nur vorhanden, wenn `upstream_video_url` oder `upstream_last_frame_url` vorhanden ist, und weggelassen, wenn keine der beiden Quellen eine Zeit liefert. Hat nichts mit der Lebensdauer der umgehosteten `video_url` / `last_frame_url` zu tun.Format: `date-time`

content.upstream_last_frame_url

string

BytePlus’ eigene Download-URL für das letzte Frame, bytegenau neben der umgehosteten `last_frame_url` zurückgegeben, zu denselben Bedingungen wie `upstream_video_url`: nur für Workspaces mit Opt-in, nur für Seedance 2.x, fehlt, sobald BytePlus sie löscht, und bis `upstream_expires_at` ein Bearer-Credential.

content.upstream_video_url

string

BytePlus’ eigene Download-URL für das Ausgabevideo, bytegenau neben der umgehosteten `video_url` zurückgegeben. NUR für Seedance-2.x-Aufgaben vorhanden, die von einem Workspace abgefragt werden, für den Comfy serverseitig ein Opt-in hat (es gibt keinen Request-Parameter); für alle anderen fehlt sie, auch für ein Credential, das keinem Workspace zugeordnet ist (etwa ein älterer API-Schlüssel ohne Workspace-Bindung), und sie fehlt, sobald BytePlus seine URLs 24 Stunden nach der Generierung löscht. Sie ist eine vorsignierte Object-Storage-URL und damit ein Bearer-Credential: Wer sie besitzt, kann das Video bis zum Ablauf herunterladen, behandeln Sie sie daher wie ein Geheimnis. Sie läuft bei `upstream_expires_at` ab, und bei Seedance 2.5 begrenzt BytePlus sie auf 100 Downloads, von denen einer vom Umhosten durch Router selbst verbraucht wird.

content.video_url

string

Download-URL für das Ausgabevideo. Router hostet das Video auf den Comfy-Speicher um und schreibt dieses Feld neu. Es ist daher normalerweise eine von Comfy signierte URL, die bis zu 24 Stunden gültig ist: beim Erzeugen für 24 Stunden signiert und aus einem 23-Stunden-Memo erneut ausgegeben, sodass eine spätere Abfrage eine URL zurückgeben kann, die nur noch eine Stunde gültig ist. Konnte das Umhosten nicht durchgeführt werden, behält das Feld stattdessen BytePlus’ eigene URL, die BytePlus 24 Stunden nach der Aufgabe löscht und bei einigen Modellen auf 100 Downloads begrenzt. So oder so läuft der Link ab, laden Sie das Video daher herunter, anstatt die URL zu speichern.

created_at

integer

Der Zeitpunkt, zu dem die Aufgabe erstellt wurde. Der Wert ist ein UNIX-Zeitstempel in Sekunden.

duration

number

Die Dauer des generierten Videos in Sekunden. Als Zahl und nicht als Integer deklariert, weil BytePlus darin nicht konsistent ist: Bei Videoaufgaben wurden ganze Sekunden beobachtet, während benachbarte BytePlus-Oberflächen gebrochene Dauern melden. Ein Client darf daher keinen ganzzahligen Wert annehmen. Ein eigenes Feld von BytePlus, das bei erfolgreichen Videoaufgaben zurückgegeben und unverändert weitergeleitet wird.

error

object

Die Fehlerinformationen. Ist die Aufgabe erfolgreich, wird null zurückgegeben. Schlägt die Aufgabe fehl, werden die Fehlerinformationen zurückgegeben.

error.code

string

Fehlercode von Upstream ModelArk. SensitiveContentDetected, InputTextSensitiveContentDetected, InputImageSensitiveContentDetected, InputVideoSensitiveContentDetected, InputAudioSensitiveContentDetected, OutputTextSensitiveContentDetected, OutputImageSensitiveContentDetected, OutputVideoSensitiveContentDetected und OutputAudioSensitiveContentDetected kennzeichnen Ablehnungen durch die Inhaltsrichtlinie. Eine Familie kann einen durch Punkte getrennten Grund haben, etwa InputImageSensitiveContentDetected.PrivacyInformation, OutputVideoSensitiveContentDetected.PolicyViolation oder OutputImageSensitiveContentDetected.DeepFake. Dies ist ein offener String, kein Enum: Andere Codes beschreiben Validierungs- und Anbieterfehler. Router erkennt Richtlinien-Familien in HTTP-400-Fehlerhüllen und HTTP-200-Antworten fehlgeschlagener Aufgaben, ohne Transportfehler zu überschreiben.

error.message

string

Die Fehlermeldung

id

string

Die ID der Videoerzeugungsaufgabe

model

string

Der Name und die Version des von der Aufgabe verwendeten Modells

output_format

string

Containerformat des generierten Videos (mp4 oder mov), das auf der OBERSTEN EBENE als Geschwister von `content` zurückgegeben wird. Genau dort gibt die Seedance-Abfrage für Videoaufgaben es zurück. BytePlus’ eigenes Feld, unverändert weitergegeben.

resolution

string

Die Auflösung des generierten Videos, zum Beispiel `1080p`. BytePlus’ eigenes Feld, das bei erfolgreichen Videoaufgaben zurückgegeben und unverändert weitergegeben wird.

seed

integer

Der tatsächlich für die Aufgabe verwendete Seed. BytePlus’ eigenes Feld, das bei erfolgreichen Videoaufgaben zurückgegeben und unverändert weitergegeben wird.Format: `int64`

status

string

Der Status der AufgabeMögliche Werte: `queued`, `running`, `cancelled`, `succeeded`, `failed`, `expired`

updated_at

integer

Der Zeitpunkt, zu dem die Aufgabe zuletzt aktualisiert wurde. Der Wert ist ein UNIX-Zeitstempel in Sekunden.

usage

object

Die Token-Nutzung für die Anfrage

usage.completion_tokens

integer

Die Anzahl der vom Modell generierten Tokens

usage.total_tokens

integer

Beim Videoerzeugungsmodell wird die Anzahl der Eingabe-Tokens nicht berechnet und ist standardmäßig 0. Daher gilt: total_tokens = completion_tokens.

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
      "model": "seedance-1-0-pro-fast-251015",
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/byteplus/seedance-1-0-pro-fast-251015/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/byteplus/seedance-1-0-pro-fast-251015/code)

[Seedance 1.0 Pro 250528](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seedance-1-0-pro-250528/code)[Seedream 4.0 250828](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seedream-4-0-250828/code)
