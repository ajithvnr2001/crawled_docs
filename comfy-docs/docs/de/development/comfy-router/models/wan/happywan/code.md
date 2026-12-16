---
url: https://docs.comfy.org/de/development/comfy-router/models/wan/happywan/code/
title: Happywan mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:31.541659+00:00
---

# Happywan mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/wan/happywan/code/

## Auf dieser Seite

Nach oben

  * Anfrage einrichten
  * Schema
    * Eingaben
    * Ausgaben
  * Beispiele
    * Ausgaben
  * Bevor Sie live gehen



Wan

# Happywan mit Comfy Router verwenden

Seite kopierenSeite kopieren

wan/happywan über Comfy Router aufrufen: Endpunkt, Anfrageform und Antwort von Router.

Seite kopierenSeite kopieren

API-Referenz für `wan/happywan`, bereitgestellt von Comfy Router aus Wan. **Eingabe:** Text, Bild, Video, Audio · **Ausgabe:** Video + Audio

## Anfrage einrichten

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Für Python führen Sie `pip install comfy-sdk` aus. Für TypeScript führen Sie `npm install @comfyorg/sdk` aus. cURL verwendet reines HTTP. **Modell-ID:** `wan/happywan` **Endpunkt:** `POST https://api.comfy.org/v2/models/wan/happywan`

Für dieses Modell gibt es kein ausführbares Anfragebeispiel. Erstellen Sie den Body anhand der unten stehenden Eingabedokumentation und verwenden Sie ihn dann mit dem [Router-Schnellstart](https://docs.comfy.org/de/development/comfy-router/quickstart).

## Schema

### Eingaben

input

object

erforderlich

Geben Sie grundlegende Informationen ein, z. B. Prompt-Wörter usw.

input.audio_url

string

URL zum Herunterladen der Audiodatei. Unterstützte Formate: mp3 und wav. Kann nicht zusammen mit reference_video_urls verwendet werden.

input.img_url

string

Bild-URL des ersten Frames oder Base64-kodierte Daten. Erforderlich für die Modelle wan2.5-i2v-preview und wan2.6-i2v. Die happyhorse-1.x-i2v-Schreibweisen übernehmen ihr erstes Frame NICHT hier, sondern als Medienelement vom Typ first_frame (siehe media unten). Ein img_url-Body, der bei wan2.6-i2v erfolgreich ist, wird vom Anbieter bei happyhorse-1.0-i2v und happyhorse-1.1-i2v abgelehnt. Die wan2.7/wan3.0-Schreibweisen übernehmen ihre Referenzressourcen ebenfalls in media. Bildformate: JPEG, JPG, PNG, BMP, WEBP. Auflösung: 360-2000 Pixel. Dateigröße: max. 10MB.

input.media

object[]

Liste der Medienressourcen. Gibt Referenzmaterialien (Bild, Audio, Video) für die Videogenerierung an. Jedes Element enthält die Felder type und url. Dieses Feld wird von jedem Modell verwendet, das über diese Komponente bereitgestellt wird. Welche type-Werte ein bestimmtes Modell akzeptiert und ob es seine Bild- oder Videoeingabe überhaupt hier statt in img_url oder reference_video_urls übergibt, hängt vom Modell ab. Unterstützte type-Werte nach Modell:

  * wan2.7-i2v: first_frame, last_frame, driving_audio, first_clip. first_frame und last_frame: JPEG/JPG/PNG/BMP/WEBP, 240-8000 Pixel pro Seite, Seitenverhältnis zwischen 1:8 und 8:1, maximal 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL. driving_audio (WAV/MP3, 2-30 Sekunden, maximal 15MB) und first_clip (MP4/MOV, 2-10 Sekunden, 240-4096 Pixel pro Seite, maximal 100MB): eine öffentliche HTTP/HTTPS-URL; eine Inline-data:-URL wird nicht akzeptiert.
  * wan2.7-r2v: first_frame (optional, max. 1), reference_image, reference_video. Mindestens eine reference_image oder reference_video ist erforderlich, und Referenzbilder plus Referenzvideos ergeben zusammen höchstens 5. first_frame und reference_image: JPEG/JPG/PNG/BMP/WEBP (kein Alphakanal), 240-8000 Pixel pro Seite, Seitenverhältnis zwischen 1:8 und 8:1, maximal 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL. reference_video: eine öffentliche HTTP/HTTPS-URL; eine Inline-data:-URL wird nicht akzeptiert.
  * wan2.7-videoedit: video (genau 1, der zu bearbeitende Clip: MP4/MOV, 2-10 Sekunden, 240-4096 Pixel pro Seite, maximal 100MB, eine öffentliche HTTP/HTTPS-URL; eine Inline-data:-URL wird nicht akzeptiert) plus optional 0 bis 4 reference_image (JPEG/JPG/PNG/BMP/WEBP, 240-8000 Pixel pro Seite, Seitenverhältnis zwischen 1:8 und 8:1, maximal 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL).
  * wan3.0-video, wan3.0-video-prime: first_frame (max. 1), last_frame (max. 1), reference_image (max. 10), reference_video (max. 5 Clips, Gesamtdauer <= 15s), reference_audio (max. 5 Clips, Gesamtdauer <= 15s), file (max. 1, nicht zusammen mit link verwendbar), link (max. 1, nicht zusammen mit file verwendbar). Die Typen reference_*/file/link und first_frame/last_frame schließen sich innerhalb derselben Anfrage gegenseitig aus. Die Reihenfolge im Array legt die Referenzreihenfolge der Ressourcen im Prompt fest (Image 1, Video 1, Audio 1, …). first_frame, last_frame und reference_image: JPEG/JPG/PNG/BMP/WEBP, 240-8000 Pixel pro Seite, Seitenverhältnis höchstens 8:1, maximal 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL. reference_video, reference_audio, file und link: eine öffentliche HTTP/HTTPS-URL; eine Inline-data:-URL wird nicht akzeptiert.
  * happywan, happywan-prime: first_frame (max. 1), last_frame (max. 1), reference_image (max. 50), reference_video (max. 10 Clips, jeweils 2-45 Sekunden, Gesamtdauer <= 45s), reference_audio (max. 10 Clips, jeweils 2-45 Sekunden, Gesamtdauer <= 45s). first_frame und last_frame können nicht zusammen mit den Typen reference_* in derselben Anfrage verwendet werden. Lassen Sie media für Text zu Video ungesetzt. Video edit und video extend verwenden eine reference_video (plus optional reference_image und reference_audio) und setzen parameters.reference_task_type. Die Reihenfolge im Array legt die Referenzreihenfolge der Ressourcen im Prompt fest (Image 1, Video 1, Audio 1, …), pro Typ gezählt. first_frame, last_frame und reference_image: JPEG/JPG/PNG/BMP/WEBP/HEIC/HEIF/TIFF/GIF, 240-8000 Pixel pro Seite, Seitenverhältnis höchstens 8:1, maximal 30MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL. reference_video: MP4/MOV, 24-60 fps, 240-4096 Pixel pro Seite, maximal 100MB, eine öffentliche HTTP/HTTPS-URL. reference_audio: WAV/MP3, maximal 15MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL.
  * happyhorse-1.0-i2v, happyhorse-1.1-i2v: nur first_frame, genau 1. Diese Schreibweisen übernehmen ihr erstes Frame HIER und nicht in img_url. Mindestens 300x300 Pixel, Seitenverhältnis zwischen 1:2.5 und 2.5:1, JPEG/JPG/PNG/WEBP, maximal 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL.
  * happyhorse-1.0-r2v, happyhorse-1.1-r2v: nur reference_image, 1 bis 9 davon. Dies ist die einzige Referenzeingabe des Modells. Kürzeste Seite mindestens 400 Pixel, JPEG/JPG/PNG/WEBP, maximal 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL. reference_video ist für diese Operation kein Eingabetyp.
  * happyhorse-1.0-video-edit: video (genau 1, der zu bearbeitende Clip: MP4/MOV, 3-60 Sekunden, längere Seite maximal 4096 Pixel, kürzere Seite mindestens 360 Pixel, Seitenverhältnis zwischen 1:2.5 und 2.5:1, maximal 100MB, eine öffentliche HTTP/HTTPS-URL; eine Inline-data:-URL wird nicht akzeptiert) plus optional 0 bis 5 reference_image (JPEG/JPG/PNG/WEBP, mindestens 300x300 Pixel, Seitenverhältnis zwischen 1:2.5 und 2.5:1, maximal 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL).
  * happyhorse-1.0-t2v, happyhorse-1.1-t2v, wan2.7-t2v, wan2.6-t2v, wan2.5-t2v-preview: Operationen für Text zu Video. Die Partnerreferenzen dokumentieren keine media-Eingabe, daher lassen Sie dieses Feld ungesetzt.
  * wan2.5-i2v-preview, wan2.6-i2v, wan2.6-r2v: Diese Komponente führt für diese Schreibweisen kein Medienvokabular auf. wan2.5-i2v-preview und wan2.6-i2v übernehmen ihr erstes Frame in img_url; wan2.6-r2v übernimmt seine Referenzclips in reference_video_urls. Die obigen modellspezifischen Anzahlen sind die Einschränkungen des Partners, nicht die dieses Schemas: Für media ist weder minItems noch maxItems deklariert, weil die zulässigen Typen und ihre Obergrenzen je Modell unterschiedlich sind. Die Akzeptanz durch das Schema bedeutet nicht, dass der Anbieter dies akzeptiert. In der anderen Richtung gelten die obigen Werte „höchstens 20MB“ pro Asset (die Obergrenze für die Bildeingaben, also die einzigen Eingaben, die inline gesendet werden dürfen) als Obergrenze des Partners für das Asset, das er letztlich erhält, und sie gelten unverändert, wenn das Asset eine öffentliche URL ist, da diese Bytes niemals durch Comfy laufen. Eine Inline-URL data:{MIME_type};base64,… durchläuft Comfy und trifft ebenfalls auf eine Transportgrenze: Ein Comfy Router POST-Body ist insgesamt auf 100 MiB begrenzt und wird darüber mit 413 beantwortet, und Base64 vergrößert eine Nutzlast um etwa 4/3, sodass ein einzelnes Inline-Asset über etwa 75 MB abgelehnt wird, bevor eine der Partnerregeln hier greift. Bei dieser Größe passt ein einzelnes Asset mit der Obergrenze des Partners von 20MB problemlos inline, sodass für ein Asset die Partnerregel bindet. Die Transportgrenze bindet dagegen über mehrere Assets hinweg, da die 100 MiB-Grenze des Routers den GESAMTEN Request und nicht jedes Element begrenzt. Senden Sie alles nahe dieser Grenzen als öffentliche URL.



input.media[].type

string

erforderlich

Typ des Medien-AssetsMögliche Werte: `first_frame`, `last_frame`, `driving_audio`, `first_clip`, `reference_image`, `reference_video`, `reference_audio`, `video`, `file`, `link`

input.media[].url

string

erforderlich

URL der Mediendatei: eine öffentliche HTTP/HTTPS-URL oder, für genau die IMAGE-Eingaben, die die obige `media`-Beschreibung für jedes Modell auflistet (first_frame und last_frame bei wan2.7-i2v; first_frame und reference_image bei wan2.7-r2v; reference_image bei wan2.7-videoedit; first_frame, last_frame und reference_image bei wan3.0-video und wan3.0-video-prime; first_frame, last_frame, reference_image und reference_audio bei happywan und happywan-prime; first_frame bei happyhorse-1.0-i2v und happyhorse-1.1-i2v; reference_image bei happyhorse-1.0-r2v und happyhorse-1.1-r2v; und reference_image bei happyhorse-1.0-video-edit), eine Inline-URL `data:{MIME_type};base64,...`. Keine Video-, Audio-, Datei- oder Link-Eingabe bei einem dieser Modelle akzeptiert eine Inline-data:-URL. Eine temporäre URL oss://dashscope-instant vom eigenen Upload-Dienst des Partners oder (bei wan2.7-videoedit) eine Asset-Center-asset_id wird nur für das Alibaba Cloud-Konto aufgelöst, das sie hochgeladen hat; Comfy führt den Modellaufruf mit seinem eigenen Schlüssel aus und bietet keine Upload-Route an, sodass eine eigene oss://-URL oder asset_id des Aufrufers keine unterstützte Eingabe ist. Dieses Feld validiert das URL-Schema nicht, daher wird ein solcher Wert unverändert an den Partner weitergeleitet, statt hier abgelehnt zu werden. Beachten Sie die `media`-Beschreibung für die modellspezifischen Größen- und Pixelgrenzen sowie für die 100 MiB-Grenze des Routers für den Request-Body, die eine Inline-Nutzlast insgesamt begrenzt.

input.negative_prompt

string

Reverse-Prompt-Wörter werden verwendet, um Inhalt zu beschreiben, den Sie im Video nicht sehen möchten. Über 500 Zeichen hinaus kürzt ein wan-Modell sie, statt sie abzulehnen. Er wird auf dasselbe Eingabe-Budget wie der Prompt angerechnet.

input.prompt

string

Text-Prompt-Wörter. Unterstützt Chinesisch und Englisch. happywan und happywan-prime akzeptieren höchstens 25,000 Zeichen. Verwenden Sie ‘Image 1’, ‘Video 1’, ‘Audio 1’ usw., um Medien-Assets in der entsprechenden Reihenfolge innerhalb des media-Arrays zu referenzieren, gezählt pro Typ.

input.reference_video_urls

string[]

Referenz-Video-URLs nur für das Modell wan2.6-r2v. Array aus 1-3 Video-URLs. Einschränkungen für Eingaben:

  * Format: mp4, mov
  * Anzahl: 1-3 Videos
  * Länge eines einzelnen Videos: 2-30 Sekunden
  * Dateigröße einer einzelnen Datei: max. 30MB
  * Kann nicht mit audio_url verwendet werden Referenzdauer: Ein einzelnes Video max. 5s, zwei Videos max. 2.5s jeweils, drei Videos anteilig kürzer. Abrechnung: Basierend auf der tatsächlich verwendeten Referenzdauer.



input.template

string

Name der Videoeffekt-Vorlage. Optional. Derzeit unterstützt: squish, flying, carousel. Bei Verwendung wird der Parameter prompt ignoriert.

model

string

Die ID des aufzurufenden Modells. Auf dieser Komponente NICHT eingeschränkt: Comfy Router füllt sie aus dem `{model}`-Pfadsegment von `POST /v2/models/wan/{model}`, daher lässt ein Router-Aufrufer sie weg.

parameters

object

erforderlich

Videogenerierungsparameter für happywan und happywan-prime.

parameters.audio

boolean

Standard:"true"

Gibt an, ob das Ausgabevideo Audio enthält. Der Preis ist mit oder ohne Audio gleich.

parameters.duration

integer

Die Dauer des generierten Videos in Sekunden: -1 oder eine ganze Zahl in [2, 45] ohne Videoeingabe. 0 und 1 sind nicht gültig. Mit Videoeingabe darf die Dauer des Eingabevideos plus die Dauer des Ausgabevideos 90 Sekunden nicht überschreiten. -1 (der Upstream-Standardwert) aktiviert den intelligenten Dauer-Modus; wenn duration weggelassen wird, leitet dieser Proxy keinen Wert weiter, sodass dieser Upstream-Standardwert gilt. Video edit muss -1 senden. Video extend gibt nur das neue Segment zurück. Eingabevideo-Sekunden und Ausgabevideo-Sekunden werden zu ihren jeweiligen Sätzen abgerechnet. Dieser Proxy gibt 400 für eine Dauer zurück, die nicht -1 oder eine ganze Zahl in [2, 45] ist.Bereich: `-1` bis `45`

parameters.output_format

string

Standard:"\"mp4\""

Container des Ausgabevideos.Mögliche Werte: `mp4`, `mov`

parameters.ratio

string

Seitenverhältnis des generierten Videos. adaptive (der Standard) empfiehlt ein geeignetes Seitenverhältnis anhand der Eingabemedien und des Prompts. Video edit und video extend müssen adaptive senden.Mögliche Werte: `adaptive`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`

parameters.reference_task_type

string

Standard:"\"auto\""

auto (die Standardeinstellung) lässt das Modell die Aufgabe anhand der Eingänge wählen; Text zu Video und Bild zu Video mit erstem/letztem Frame müssen auto verwenden. reference ist Referenz zu Video. edit bearbeitet das reference_video (Seitenverhältnis muss adaptive sein und Dauer -1). extend verlängert das reference_video vorwärts oder rückwärts und gibt nur das neue Segment zurück (Seitenverhältnis muss adaptive sein).Mögliche Werte: `auto`, `reference`, `edit`, `extend`

parameters.resolution

string

erforderlich

Auflösungsstufe des generierten Videos. Erforderlich: Die Auflösung bestimmt den Abrechnungssatz, daher fällt dieser Proxy nicht auf den Standardwert des Upstream (1080P) zurück. Er wandelt den Wert vor der Prüfung in Großbuchstaben um und gibt 400 für einen Wert außerhalb dieser Enumeration zurück.Mögliche Werte: `480P`, `720P`, `1080P`

parameters.return_last_frame

boolean

Standard:"false"

Wenn true, gibt die abgeschlossene Aufgabe zusätzlich output.last_frame_url zurück, ein JPEG des letzten Frames.

parameters.watermark

boolean

Standard:"false"

Ob ein Wasserzeichen-Logo hinzugefügt wird; das Wasserzeichen befindet sich in der unteren rechten Ecke.

Generiert aus dem Schema, das Router unter `GET /v2/models/wan/happywan/openapi.json` bereitstellt. Es ist dasselbe Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

output

object

erforderlich

output.actual_prompt

string

Tatsächlicher Prompt nach intelligenter Umschreibung (für Video-Aufgaben)

output.check_audio

string

Audio-URL für I2V-Aufgaben mit Audio-Generierung

output.code

string

Der Fehlercode für die fehlgeschlagene Anfrage (wird nicht zurückgegeben, wenn die Anfrage erfolgreich ist)

output.end_time

string

Abschlusszeit der Aufgabe

output.last_frame_url

string

JPEG-URL des letzten Frames. happywan und happywan-prime geben sie zurück, wenn parameters.return_last_frame true ist. Gültigkeitsdauer des Links 24 Stunden

output.message

string

Detaillierte Informationen über die fehlgeschlagene Anfrage (wird nicht zurückgegeben, wenn die Anfrage erfolgreich ist)

output.orig_prompt

string

Ursprünglicher Eingabe-Prompt (für Video-Aufgaben)

output.output_format

string

Container des generierten Videos (happywan- und happywan-prime-Aufgaben)

output.results

object[]

Liste der Aufgabenergebnisse für Bildgenerierungsaufgaben

output.results[].actual_prompt

string

Tatsächlicher Prompt nach intelligenter Umschreibung (falls aktiviert)

output.results[].code

string

Bild-Fehlercode (wird zurückgegeben, wenn einige Aufgaben fehlschlagen)

output.results[].message

string

Bild-Fehlerinformationen (werden zurückgegeben, wenn einige Aufgaben fehlschlagen)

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

Anzahl der fehlgeschlagenen Aufgaben

output.task_metrics.SUCCEEDED

integer

Anzahl der erfolgreichen Aufgaben

output.task_metrics.TOTAL

integer

Gesamtanzahl der Aufgaben

output.task_status

string

erforderlich

AufgabenstatusMögliche Werte: `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELED`, `UNKNOWN`

output.video_url

string

Video-URL für abgeschlossene Video-Generierungsaufgaben. Gültigkeitsdauer des Links 24 Stunden

request_id

string

erforderlich

Eindeutige Anfragekennung

usage

object

Statistik der Ausgabeinformationen. Nur erfolgreiche Ergebnisse werden gezählt

usage.SR

number

Auflösungsstufe des Videos (I2V- und wan3.0-video-Aufgaben)

usage.duration

number

Dauer des generierten Videos in Sekunden (I2V-, wan3.0-video- und happywan-Aufgaben). Bei einem Eingabevideo melden wan3.0 und happywan hier die Eingabevideosekunden plus die Ausgabesekunden. wan3.0 berechnet diese Gesamtsumme; happywan berechnet output_video_duration und input_video_duration zu ihren jeweiligen Tarifen

usage.fps

number

Bildrate des generierten Videos (wan3.0-video-Aufgaben)

usage.image_count

integer

Anzahl der generierten Bilder (T2I- und I2I-Aufgaben)

usage.input_video_duration

number

Dauer des Eingabevideos in Sekunden, 0.0 ohne Videoeingabe (wan3.0-video- und happywan-Aufgaben)

usage.output_video_duration

number

Dauer des Ausgabevideos in Sekunden (wan3.0-video- und happywan-Aufgaben)

usage.ratio

string

Seitenverhältnis des generierten Videos, z. B. 16:9 (wan3.0-video-Aufgaben)

usage.size

string

Bildauflösung (T2I- und I2I-Aufgaben)

usage.video_count

number

Anzahl der generierten Videos (T2V-Aufgaben)

usage.video_duration

number

Dauer des generierten Videos in Sekunden (T2V-Aufgaben)

usage.video_ratio

string

Auflösungsverhältnis des Videos (T2V-Aufgaben)

code

string

Fehlercode für eine fehlgeschlagene Anfrage, gemeldet an der WURZEL des Umschlags und nicht unter `output` (wird nicht zurückgegeben, wenn die Anfrage erfolgreich war).

message

string

Detaillierte Informationen über eine fehlgeschlagene Anfrage, gemeldet an der WURZEL des Umschlags und nicht unter `output` (wird nicht zurückgegeben, wenn die Anfrage erfolgreich war). Lesen Sie dies, bevor Sie auf `output.message` zurückgreifen.

## Beispiele

### Ausgaben
    
    
    {
      "output": {
        "actual_prompt": "a single red maple leaf falling onto still water, slow motion, shallow depth of field",
        "end_time": "2027-01-01T00:01:04.000Z",
        "orig_prompt": "a single red maple leaf falling onto still water",
        "scheduled_time": "2027-01-01T00:00:01.000Z",
        "submit_time": "2027-01-01T00:00:00.000Z",
        "task_id": "0385dc79-5ff8-4d82-bcb6-7c1a9f2e4d60",
        "task_status": "SUCCEEDED",
        "video_url": "https://example.invalid/wan/wan3.0-video/generated.mp4"
      },
      "request_id": "7574ee8f-38a3-4b1e-9280-11c33ab46e51",
      "usage": {
        "SR": 720,
        "duration": 5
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

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/wan/happywan/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/wan/happywan/code)

[Happywan Prime](https://docs.comfy.org/de/development/comfy-router/models/wan/happywan-prime/code)[Wan 2.5 I2I Preview](https://docs.comfy.org/de/development/comfy-router/models/wan/wan2-5-i2i-preview/code)
