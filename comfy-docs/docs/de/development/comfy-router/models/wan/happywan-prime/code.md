---
url: https://docs.comfy.org/de/development/comfy-router/models/wan/happywan-prime/code/
title: Happywan Prime mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:31.400376+00:00
---

# Happywan Prime mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/wan/happywan-prime/code/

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

# Happywan Prime mit Comfy Router verwenden

Seite kopierenSeite kopieren

wan/happywan-prime über Comfy Router aufrufen: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `wan/happywan-prime`, bereitgestellt von Comfy Router von Wan. **Eingabe:** Text, Bild, Video, Audio · **Ausgabe:** Video + Audio

## Anfrage einrichten

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Für Python führen Sie `pip install comfy-sdk` aus. Für TypeScript führen Sie `npm install @comfyorg/sdk` aus. cURL verwendet reines HTTP. **Modell-ID:** `wan/happywan-prime` **Endpunkt:** `POST https://api.comfy.org/v2/models/wan/happywan-prime`

Dieses Modell hat kein ausführbares Anfragebeispiel. Erstellen Sie den Body anhand der unten stehenden Eingabedokumentation und verwenden Sie ihn mit dem [Router-Schnellstart](https://docs.comfy.org/de/development/comfy-router/quickstart).

## Schema

### Eingaben

input

object

erforderlich

Geben Sie grundlegende Informationen wie Prompt-Begriffe usw. ein.

input.audio_url

string

URL zum Herunterladen der Audiodatei. Unterstützte Formate: mp3 und wav. Kann nicht zusammen mit reference_video_urls verwendet werden.

input.img_url

string

Bild-URL des ersten Bildes oder Base64-kodierte Daten. Erforderlich für die Modelle wan2.5-i2v-preview und wan2.6-i2v. Die happyhorse-1.x-i2v-Schreibweisen nehmen ihr erstes Bild NICHT hier entgegen: Sie übernehmen es als Medienelement vom Typ first_frame (siehe media unten), und ein img_url-Body, der bei wan2.6-i2v funktioniert, wird vom Anbieter bei happyhorse-1.0-i2v und happyhorse-1.1-i2v abgelehnt. Die wan2.7/wan3.0-Schreibweisen nehmen ihre Referenz-Assets ebenfalls in media auf. Bildformate: JPEG, JPG, PNG, BMP, WEBP. Auflösung: 360-2000 Pixel. Dateigröße: Max. 10MB.

input.media

object[]

Liste der Medien-Assets. Legt Referenzmaterialien (Bild, Audio, Video) für die Videoerzeugung fest. Jedes Element enthält ein type-Feld und ein url-Feld. Dieses Feld wird von jedem Modell verwendet, das über diese Komponente bereitgestellt wird, und welche type-Werte ein bestimmtes Modell akzeptiert, und ob es seine Bild- oder Videoeingabe überhaupt hier statt in img_url oder reference_video_urls übergibt, variiert je nach Modell. Unterstützte type-Werte je Modell:

  * wan2.7-i2v: first_frame, last_frame, driving_audio, first_clip. first_frame und last_frame: JPEG/JPG/PNG/BMP/WEBP, 240-8000 Pixel pro Seite, Seitenverhältnis zwischen 1:8 und 8:1, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL. driving_audio (WAV/MP3, 2-30 Sekunden, höchstens 15MB) und first_clip (MP4/MOV, 2-10 Sekunden, 240-4096 Pixel pro Seite, höchstens 100MB): eine öffentliche HTTP/HTTPS-URL; eine inline data:-URL wird nicht akzeptiert.
  * wan2.7-r2v: first_frame (optional, max 1), reference_image, reference_video. Mindestens eine reference_image oder reference_video ist erforderlich, und Referenzbilder plus Referenzvideos umfassen insgesamt höchstens 5. first_frame und reference_image: JPEG/JPG/PNG/BMP/WEBP (kein Alphakanal), 240-8000 Pixel pro Seite, Seitenverhältnis zwischen 1:8 und 8:1, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL. reference_video: eine öffentliche HTTP/HTTPS-URL; eine inline data:-URL wird nicht akzeptiert.
  * wan2.7-videoedit: video (genau 1, der zu bearbeitende Clip: MP4/MOV, 2-10 Sekunden, 240-4096 Pixel pro Seite, höchstens 100MB, eine öffentliche HTTP/HTTPS-URL; eine inline data:-URL wird nicht akzeptiert) plus optional 0 bis 4 reference_image (JPEG/JPG/PNG/BMP/WEBP, 240-8000 Pixel pro Seite, Seitenverhältnis zwischen 1:8 und 8:1, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL).
  * wan3.0-video, wan3.0-video-prime: first_frame (max 1), last_frame (max 1), reference_image (max 10), reference_video (max 5 Clips, Gesamtdauer <= 15s), reference_audio (max 5 Clips, Gesamtdauer <= 15s), file (max 1, kann nicht zusammen mit link verwendet werden), link (max 1, kann nicht zusammen mit file verwendet werden). Die Typen reference_*/file/link und first_frame/last_frame schließen sich innerhalb derselben Anfrage gegenseitig aus. Die Array-Reihenfolge legt die Referenzreihenfolge der Assets im Prompt fest (Image 1, Video 1, Audio 1, …). first_frame, last_frame und reference_image: JPEG/JPG/PNG/BMP/WEBP, 240-8000 Pixel pro Seite, Seitenverhältnis höchstens 8:1, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL. reference_video, reference_audio, file und link: eine öffentliche HTTP/HTTPS-URL; eine inline data:-URL wird nicht akzeptiert.
  * happywan, happywan-prime: first_frame (max 1), last_frame (max 1), reference_image (max 50), reference_video (max 10 Clips, jeweils 2-45 Sekunden, Gesamtdauer <= 45s), reference_audio (max 10 Clips, jeweils 2-45 Sekunden, Gesamtdauer <= 45s). first_frame und last_frame können in derselben Anfrage nicht mit den Typen reference_* verwendet werden. Lassen Sie media für Text zu Video ungesetzt. Video edit und Video extend übernehmen eine reference_video (plus optional reference_image und reference_audio) und setzen parameters.reference_task_type. Die Array-Reihenfolge legt die Referenzreihenfolge der Assets im Prompt fest (Image 1, Video 1, Audio 1, …), pro Typ gezählt. first_frame, last_frame und reference_image: JPEG/JPG/PNG/BMP/WEBP/HEIC/HEIF/TIFF/GIF, 240-8000 Pixel pro Seite, Seitenverhältnis höchstens 8:1, höchstens 30MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL. reference_video: MP4/MOV, 24-60 fps, 240-4096 Pixel pro Seite, höchstens 100MB, eine öffentliche HTTP/HTTPS-URL. reference_audio: WAV/MP3, höchstens 15MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL.
  * happyhorse-1.0-i2v, happyhorse-1.1-i2v: nur first_frame, genau 1. Diese Schreibweisen nehmen ihr erstes Bild HIER entgegen und nicht in img_url. Mindestens 300x300 Pixel, Seitenverhältnis zwischen 1:2.5 und 2.5:1, JPEG/JPG/PNG/WEBP, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL.
  * happyhorse-1.0-r2v, happyhorse-1.1-r2v: nur reference_image, 1 bis 9 davon. Dies ist die einzige Referenzeingabe des Modells. Kürzeste Seite mindestens 400 Pixel, JPEG/JPG/PNG/WEBP, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL. reference_video ist kein Eingabetyp für diese Operation.
  * happyhorse-1.0-video-edit: video (genau 1, der zu bearbeitende Clip: MP4/MOV, 3-60 Sekunden, längere Seite höchstens 4096 Pixel, kürzere Seite mindestens 360 Pixel, Seitenverhältnis zwischen 1:2.5 und 2.5:1, höchstens 100MB, eine öffentliche HTTP/HTTPS-URL; eine inline data:-URL wird nicht akzeptiert) plus optional 0 bis 5 reference_image (JPEG/JPG/PNG/WEBP, mindestens 300x300 Pixel, Seitenverhältnis zwischen 1:2.5 und 2.5:1, höchstens 20MB, eine öffentliche URL oder eine data:{MIME_type};base64,…-URL).
  * happyhorse-1.0-t2v, happyhorse-1.1-t2v, wan2.7-t2v, wan2.6-t2v, wan2.5-t2v-preview: Text-zu-Video-Operationen. Ihre Partner-Referenzen dokumentieren keine Medieneingabe, daher lassen Sie dieses Feld ungesetzt.
  * wan2.5-i2v-preview, wan2.6-i2v, wan2.6-r2v: Diese Komponente führt für diese Schreibweisen kein Medienvokabular auf. wan2.5-i2v-preview und wan2.6-i2v übernehmen ihr erstes Frame in img_url; wan2.6-r2v übernimmt seine Referenzclips in reference_video_urls. Die modellbezogenen Anzahlen oben sind Vorgaben des Partners, nicht dieses Schemas: Auf media ist weder minItems noch maxItems deklariert, weil die zulässigen Typen und ihre Obergrenzen je Modell variieren. Die Akzeptanz durch das Schema impliziert nicht die Akzeptanz durch den Anbieter. Und in die andere Richtung gilt: Die oben genannten Werte „höchstens 20MB“ pro Asset, also die Obergrenze für die Bildeingaben, die einzigen Eingaben, die inline gesendet werden dürfen, sind die Obergrenze des Partners für das Asset, das er am Ende erhält, und sie gelten unverändert, wenn das Asset eine öffentliche URL ist, weil diese Bytes niemals durch Comfy laufen. Eine Inline-URL data:{MIME_type};base64,… wird dagegen durch Comfy übertragen und unterliegt zusätzlich einer Transportgrenze: Ein POST-Body an den Comfy Router ist insgesamt auf 100 MiB begrenzt und wird darüber mit 413 beantwortet, und base64 vergrößert eine Nutzlast etwa um den Faktor 4/3, sodass ein einzelnes Inline-Asset über ungefähr 75 MB abgelehnt wird, bevor irgendeine der Partnerregeln hier greift. Bei dieser Größe passt ein einzelnes Asset selbst an der eigenen 20MB-Obergrenze des Partners problemlos inline, daher ist für ein einzelnes Asset die Partnerregel maßgeblich. Die Transportgrenze greift bei mehreren Assets, da die 100-MiB-Grenze des Routers die GESAMTE Anfrage und nicht jedes einzelne Element begrenzt. Senden Sie alles, was nahe an diesen Obergrenzen liegt, als öffentliche URL.



input.media[].type

string

erforderlich

Typ des Medien-AssetsMögliche Werte: `first_frame`, `last_frame`, `driving_audio`, `first_clip`, `reference_image`, `reference_video`, `reference_audio`, `video`, `file`, `link`

input.media[].url

string

erforderlich

URL der Mediendatei: eine öffentliche HTTP/HTTPS-URL oder, genau für die BILDEingaben, die die `media`-Beschreibung oben für jedes Modell auflistet: first_frame und last_frame bei wan2.7-i2v; first_frame und reference_image bei wan2.7-r2v; reference_image bei wan2.7-videoedit; first_frame, last_frame und reference_image bei wan3.0-video und wan3.0-video-prime; first_frame, last_frame, reference_image und reference_audio bei happywan und happywan-prime; first_frame bei happyhorse-1.0-i2v und happyhorse-1.1-i2v; reference_image bei happyhorse-1.0-r2v und happyhorse-1.1-r2v; und reference_image bei happyhorse-1.0-video-edit, eine Inline-URL `data:{MIME_type};base64,...`. Keine Video-, Audio-, Datei- oder Link-Eingabe eines dieser Modelle akzeptiert eine Inline-data:-URL. Eine temporäre URL oss://dashscope-instant aus dem eigenen Upload-Dienst des Partners oder, bei wan2.7-videoedit, eine Asset-Center-asset_id wird nur für das Alibaba-Cloud-Konto aufgelöst, das sie hochgeladen hat; Comfy führt den Modellaufruf mit seinem eigenen Schlüssel aus und stellt keine Upload-Route bereit, daher ist eine eigene oss://-URL oder asset_id eines Aufrufers keine unterstützte Eingabe. Dieses Feld validiert das URL-Schema nicht, daher wird ein solcher Wert unverändert an den Partner weitergeleitet, statt hier abgelehnt zu werden. Siehe die `media`-Beschreibung für die modellbezogenen Größen- und Pixelgrenzen sowie für die 100-MiB-Grenze für den Request-Body des Routers, die eine Inline-Nutzlast insgesamt begrenzt.

input.negative_prompt

string

Reverse-Prompt-Wörter beschreiben Inhalte, die Sie nicht im Video sehen möchten. Ab 500 Zeichen kürzt ein wan-Modell den Text, statt ihn abzulehnen. Er zählt zum selben Eingabe-Budget wie der Prompt.

input.prompt

string

Text-Prompt-Wörter. Unterstützt Chinesisch und Englisch. happywan und happywan-prime akzeptieren höchstens 25,000 Zeichen. Verwenden Sie „Image 1“, „Video 1“, „Audio 1“ usw., um Medien-Assets in der entsprechenden Reihenfolge innerhalb des media-Arrays zu referenzieren, pro Typ gezählt.

input.reference_video_urls

string[]

Referenz-Video-URLs nur für das Modell wan2.6-r2v. Array aus 1-3 Video-URLs. Eingabebeschränkungen:

  * Format: mp4, mov
  * Anzahl: 1-3 Videos
  * Länge eines einzelnen Videos: 2-30 Sekunden
  * Dateigröße einer einzelnen Datei: max. 30MB
  * Kann nicht mit audio_url verwendet werden Referenzdauer: Ein einzelnes Video max. 5s, zwei Videos max. 2.5s jeweils, drei Videos anteilig weniger. Abrechnung: Basierend auf der tatsächlich verwendeten Referenzdauer.



input.template

string

Name der Videoeffekt-Vorlage. Optional. Derzeit unterstützt: squish, flying, carousel. Bei Verwendung wird der Parameter prompt ignoriert.

model

string

Die ID des aufzurufenden Modells. Auf dieser Komponente NICHT eingeschränkt: Comfy Router füllt sie aus dem Pfadsegment `{model}` von `POST /v2/models/wan/{model}`, daher lässt ein Router-Aufrufer sie weg.

parameters

object

erforderlich

Parameter der Videogenerierung für happywan und happywan-prime.

parameters.audio

boolean

Standard:"true"

Ob das Ausgabevideo Audio enthält. Der Preis ist mit und ohne Audio gleich.

parameters.duration

integer

Die Dauer des generierten Videos in Sekunden: -1 oder eine ganze Zahl in [2, 45] ohne Videoeingabe. 0 und 1 sind nicht gültig. Bei Videoeingabe darf die Dauer des Eingabevideos plus die Dauer des Ausgabevideos 90 Sekunden nicht überschreiten. -1 (die Voreinstellung des Upstreams) aktiviert den intelligenten Dauermodus; wenn duration weggelassen wird, leitet dieser Proxy keinen Wert weiter, sodass die Upstream-Voreinstellung gilt. Video edit muss -1 senden. Video extend gibt nur das neue Segment zurück. Die Sekunden des Eingabevideos und die Sekunden des Ausgabevideos werden zu ihren eigenen Sätzen abgerechnet. Dieser Proxy gibt 400 für eine Dauer zurück, die weder -1 noch eine ganze Zahl in [2, 45] ist.Bereich: `-1` bis `45`

parameters.output_format

string

Standard:"\"mp4\""

Containerformat des Ausgabevideos.Mögliche Werte: `mp4`, `mov`

parameters.ratio

string

Seitenverhältnis des generierten Videos. adaptive (die Voreinstellung) empfiehlt ein passendes Seitenverhältnis anhand der Eingabemedien und des Prompts. Video edit und Video extend müssen adaptive senden.Mögliche Werte: `adaptive`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`

parameters.reference_task_type

string

Standard:"\"auto\""

auto (der Standard) lässt das Modell die Aufgabe aus den Eingaben auswählen; Text zu Video und Bild zu Video mit erstem/letztem Frame müssen auto verwenden. reference steht für Referenz zu Video. edit bearbeitet das reference_video (Seitenverhältnis muss adaptive sein und Dauer -1). extend erweitert das reference_video vorwärts oder rückwärts und gibt nur das neue Segment zurück (Seitenverhältnis muss adaptive sein).Mögliche Werte: `auto`, `reference`, `edit`, `extend`

parameters.resolution

string

erforderlich

Auflösungsstufe des generierten Videos. Erforderlich: Die Auflösung wählt den Abrechnungssatz aus, daher fällt dieser Proxy nicht auf den Standard des Anbieters (1080P) zurück. Er wandelt den Wert vor der Prüfung in Großbuchstaben um und gibt 400 für einen Wert außerhalb dieses Enums zurück.Mögliche Werte: `480P`, `720P`, `1080P`

parameters.return_last_frame

boolean

Standard:"false"

Wenn true, gibt die abgeschlossene Aufgabe auch output.last_frame_url zurück, ein JPEG des letzten Frames.

parameters.watermark

boolean

Standard:"false"

Ob ein Wasserzeichen-Logo hinzugefügt wird; das Wasserzeichen befindet sich in der unteren rechten Ecke

Generiert aus dem Schema, das der Router unter `GET /v2/models/wan/happywan-prime/openapi.json` bereitstellt, demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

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

Der Fehlercode für die fehlgeschlagene Anfrage (wird bei erfolgreicher Anfrage nicht zurückgegeben)

output.end_time

string

Abschlusszeit der Aufgabe

output.last_frame_url

string

JPEG-URL des letzten Frames. happywan und happywan-prime geben sie zurück, wenn parameters.return_last_frame true ist. Gültigkeitsdauer des Links: 24 Stunden

output.message

string

Detaillierte Informationen über die fehlgeschlagene Anfrage (wird bei erfolgreicher Anfrage nicht zurückgegeben)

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

Aufgabenergebnisstatistik für Bildgenerierungsaufgaben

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

Eindeutige Anfragekennung

usage

object

Statistik der Ausgabeinformationen. Nur erfolgreiche Ergebnisse werden gezählt

usage.SR

number

Auflösungsstufe des Videos (I2V- und wan3.0-video-Aufgaben)

usage.duration

number

Dauer des generierten Videos in Sekunden (I2V-, wan3.0-video- und happywan-Aufgaben). Bei einem Eingabevideo melden wan3.0 und happywan hier die Sekunden des Eingabevideos plus die Sekunden der Ausgabe. wan3.0 berechnet diese Gesamtsumme; happywan berechnet output_video_duration und input_video_duration zu ihren jeweiligen Sätzen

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

Fehlercode für eine fehlgeschlagene Anfrage, gemeldet an der WURZEL der Envelope und nicht unter `output` (wird nicht zurückgegeben, wenn die Anfrage erfolgreich war).

message

string

Detaillierte Informationen über eine fehlgeschlagene Anfrage, gemeldet an der WURZEL der Envelope und nicht unter `output` (wird nicht zurückgegeben, wenn die Anfrage erfolgreich war). Lesen Sie diese, bevor Sie auf `output.message` zurückgreifen.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/wan/happywan-prime/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/wan/happywan-prime/code)

[HappyHorse 1.1 T2V](https://docs.comfy.org/de/development/comfy-router/models/wan/happyhorse-1-1-t2v/code)[Happywan](https://docs.comfy.org/de/development/comfy-router/models/wan/happywan/code)
