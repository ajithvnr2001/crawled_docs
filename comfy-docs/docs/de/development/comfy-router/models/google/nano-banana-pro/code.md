---
url: https://docs.comfy.org/de/development/comfy-router/models/google/nano-banana-pro/code/
title: Nano Banana Pro mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:52:03.520436+00:00
---

# Nano Banana Pro mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/google/nano-banana-pro/code/

## Auf dieser Seite

Nach oben

  * Schnellstart
  * Anbieter
  * Schema
    * Eingaben
    * Ausgaben
  * Beispiele
    * Eingaben
    * Ausgaben
    * Die Parts lesen
    * imageSize ist eine Klasse, keine Breite
    * Referenzen verketten
  * Bevor Sie live gehen



Google

# Nano Banana Pro mit Comfy Router verwenden

Seite kopierenSeite kopieren

Python-, TypeScript- und cURL-Snippets für die Bilderzeugung mit Nano Banana Pro (Gemini 3 Pro Image) über Comfy Router, plus Anfragefelder

Seite kopierenSeite kopieren

API-Referenz für Nano Banana Pro. Nano Banana Pro (Gemini 3 Pro Image) ist die Pro-Stufe von Googles Nano-Banana-Bildgenerierungsfamilie und richtet sich an komplexe Szenen und gut lesbaren Text. **Eingabe:** Text, Bild · **Ausgabe:** Bild + Text

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `vertexai/gemini-3-pro-image` **Endpunkt:** `POST https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "vertexai/gemini-3-pro-image",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "a single red maple leaf on a plain white background, studio lighting",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "responseModalities": ["IMAGE"],
                        "imageConfig": {
                            "aspectRatio": "1:1",
                        },
                    },
                },
            )
    
        print("image (base64):", result["candidates"][0]["content"]["parts"][0]["inlineData"]["data"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    type Result = { candidates: { content: { parts: { inlineData: { data: string } }[] } }[] };
    const result = await comfy.models.run<Result>("vertexai/gemini-3-pro-image", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "a single red maple leaf on a plain white background, studio lighting",
            },
          ],
        },
      ],
      generationConfig: {
        responseModalities: ["IMAGE"],
        imageConfig: {
          aspectRatio: "1:1",
        },
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image (base64):", result.data.candidates[0].content.parts[0].inlineData.data);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"a single red maple leaf on a plain white background, studio lighting\"}]}], \"generationConfig\": {\"responseModalities\":[\"IMAGE\"],\"imageConfig\":{\"aspectRatio\":\"1:1\"}}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird, sobald es bereit ist, von diesem oder einem anderen Prozess abgeholt. [Lieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abruf.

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
                "vertexai/gemini-3-pro-image",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "a single red maple leaf on a plain white background, studio lighting",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "responseModalities": ["IMAGE"],
                        "imageConfig": {
                            "aspectRatio": "1:1",
                        },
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
    
        print("image (base64):", result["candidates"][0]["content"]["parts"][0]["inlineData"]["data"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    type Result = { candidates: { content: { parts: { inlineData: { data: string } }[] } }[] };
    const handle = await comfy.models.submit<Result>("vertexai/gemini-3-pro-image", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "a single red maple leaf on a plain white background, studio lighting",
            },
          ],
        },
      ],
      generationConfig: {
        responseModalities: ["IMAGE"],
        imageConfig: {
          aspectRatio: "1:1",
        },
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Wiederholt abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server angegebene Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier zurückgewiesen.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("image (base64):", result.data.candidates[0].content.parts[0].inlineData.data);
    
    
    
    # 1. Absenden. Der Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"a single red maple leaf on a plain white background, studio lighting\"}]}], \"generationConfig\": {\"responseModalities\":[\"IMAGE\"],\"imageConfig\":{\"aspectRatio\":\"1:1\"}}}"
    
    # 2. Abfragen, bis der Status COMPLETED lautet; dabei jeweils die in der Antwort angegebenen Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange die Ausführung noch läuft.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Anbieter

Dieses Modell wird von Comfy Router direkt bedient, sofern die Anfrage keinen anderen Anbieter nennt. Die Anbieter unten bedienen es ebenfalls, auf demselben Endpunkt und mit derselben Modell-ID, ausgewählt über den Query-Parameter `model_provider`.

  * **Comfy** (Standard): `POST https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image`
  * **fal** , als `fal/fal-nano-banana-pro`: `POST https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image?model_provider=fal`
    * Grenzen: 1K
    * Fallback: Wenn fal fehlschlägt, wird die Anfrage einmal auf Google (dem Standardanbieter) wiederholt. Senden Sie `fallback_provider=false`, um dies zu deaktivieren. Bei abgelehnten Eingängen und BYOK-Anfragen greift kein Fallback.
  * **MiniMax** , als `minimax/minimax-nano-banana-pro`: `POST https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image?model_provider=minimax`
  * **Pika** , als `pika/pika-nano-banana-pro`: `POST https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image?model_provider=pika`
  * **Runware** , als `runware/runware-nano-banana-pro`: `POST https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image?model_provider=runware`
  * **WaveSpeed** , als `wavespeed/wavespeed-nano-banana-pro`: `POST https://api.comfy.org/v2/models/vertexai/gemini-3-pro-image?model_provider=wavespeed`
    * Grenzen: 1K, 2K
    * Fallback: Wenn WaveSpeed fehlschlägt, wird die Anfrage einmal auf Google (dem Standardanbieter) wiederholt. Senden Sie `fallback_provider=false`, um dies zu deaktivieren. Bei abgelehnten Eingängen und BYOK-Anfragen greift kein Fallback.

`strict_mode` ist standardmäßig false, sodass Router den auf dieser Seite dokumentierten nativen Anfragebody in das Schema des Anbieters übersetzt und die Antwort zurückübersetzt. Siehe [`model_provider`, `strict_mode` und `fallback_provider`](https://docs.comfy.org/de/development/comfy-router/reference#post-v2modelsprovidermodel) in der API-Referenz und [Anbieter](https://docs.comfy.org/de/development/comfy-router/providers) für jedes so geroutete Modell.

## Schema

### Eingaben

contents

object[]

erforderlich

Der Inhalt der aktuellen Konversation mit dem Modell. Bei Single-Turn-Abfragen ist dies eine einzelne Instanz. Bei Multi-Turn-Abfragen ist dies ein wiederholtes Feld, das den Gesprächsverlauf und die neueste Anfrage enthält.

contents[].parts

object[]

erforderlich

contents[].parts[].fileData

object

URI-basierte Daten.

contents[].parts[].fileData.fileUri

string

URI

contents[].parts[].fileData.mimeType

string

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässige Werte sind unter anderem die folgenden. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8.4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie unter Gemini-Anforderungen für Audio und Video. Textdateien müssen in UTF-8 kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].imageMetadata

object

Wie ein Image Edit dieses Eingabebild verwendet. Nur einige Bildmodelle dokumentieren dieses Feld; bei den anderen Modellen und bei einem BYOK-Schlüssel für Google AI Studio wird es entfernt.

contents[].parts[].imageMetadata.referenceType

string

`BASE_IMAGE` für das zu bearbeitende Bild oder `MASK` für die Bearbeitungsmaskierung, wobei Weiß den zu ändernden Bereich markiert. Google prüft den Wert.

contents[].parts[].inlineData

object

Inline-Daten als Rohbytes. Für gemini-2.0-flash-lite und gemini-2.0-flash können Sie mit inlineData bis zu 3000 Bilder angeben.

contents[].parts[].inlineData.data

string (byte)

Die Base64-Kodierung des Bildes, PDF- oder Videos, das inline in den Prompt eingefügt werden soll. Wenn Sie Medien inline einfügen, müssen Sie auch den Medientyp (`mimeType`) der Daten angeben. Größenbeschränkung: 20MBFormat: `byte`

contents[].parts[].inlineData.mimeType

string

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässige Werte sind unter anderem die folgenden. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8.4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie unter Gemini-Anforderungen für Audio und Video. Textdateien müssen in UTF-8 kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Wie das Modell das Video dieses Parts liest. Setzen Sie „AGENTIC“, damit das Modell entscheidet, welche Segmente untersucht werden, statt eines Frame-Samplings mit fester Rate. Lassen Sie den Wert weg, um das Standard-Sampling mit fester Rate zu verwenden. Unterstützt von gemini-3.7-flash und neueren Flash-Modellen.

contents[].parts[].mediaResolution

object

Die Detailstufe, mit der das Modell das Bild dieses Teils liest. Eine höhere Stufe verbraucht mehr Eingabe-Tokens. Diese Einstellung hat für diesen Teil Vorrang vor `generationConfig.mediaResolution`.

contents[].parts[].mediaResolution.level

string

`MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM`, `MEDIA_RESOLUTION_HIGH` oder `MEDIA_RESOLUTION_ULTRA_HIGH`. Google prüft den Wert.

contents[].parts[].speechMetadata

object

Einstellungen pro Zug für die Text-to-Speech-Modelle. speaker benennt den konfigurierten Sprecher, der diesen Teil in einer Multi-Speaker-Anfrage liest. style beschreibt die Vortragsart, zum Beispiel „cheerful“. Beide zählen als Eingabe-Token.

contents[].parts[].speechMetadata.speaker

string

contents[].parts[].speechMetadata.style

string

contents[].parts[].text

string

Ein Text-Prompt oder ein Code-Snippet.

contents[].parts[].thought

boolean

Gibt an, dass dieser Teil ein Denk- oder Reasoning-Schritt des Modells ist.

contents[].parts[].thoughtSignature

string

Eine opake Signatur, die das Modell für einen Part zurückgibt. Senden Sie in einer Multi-Turn-Anfrage die Parts jeder früheren Modellrunde mit unveränderten Signaturen zurück. Eine Signatur kann mehrere Megabyte groß sein.

contents[].parts[].toolCall

object

Ein Werkzeugaufruf, den das Modell ausgeführt hat, zurückgegeben in der Form, in der Google ihn sendet. Eine Bildaufgabe `SVG_LAYERING` gibt ihr SVG in `toolCall.args.svg_code` zurück.

contents[].parts[].toolResponse

object

Das Ergebnis eines früheren `toolCall`, in einem späteren Turn zurückgesendet, so wie Google es definiert.

contents[].role

string

Mögliche Werte: `user`, `model`

generationConfig

object

Sampling-, Längen- und Ausgabeeinstellungen für die Generierung. Jedes Feld ist optional: Die unten aufgeführten Felder, die einen `default` deklarieren, verwenden ihn, wenn sie weggelassen werden, und bei den übrigen greift das Verhalten des Modells selbst.

generationConfig.imageConfig

object

Konfiguration für die Bilderzeugung

generationConfig.imageConfig.aspectRatio

string

Seitenverhältnis für generierte Bilder

generationConfig.imageConfig.background

string

Optional. `TRANSPARENT` fordert ein PNG mit einem Alpha-Kanal und transparentem Hintergrund an. Nur einige Bildmodelle dokumentieren dieses Feld.

generationConfig.imageConfig.imageOutputOptions

object

Optional. Das Ausgabeformat für generierte Bilder.

generationConfig.imageConfig.imageOutputOptions.compressionQuality

integer

Optional. Die Kompressionsqualität des Ausgabebilds.

generationConfig.imageConfig.imageOutputOptions.mimeType

string

Optional. Das Bildformat, in dem die Ausgabe gespeichert werden soll, gilt auf den Vertex-AI-Pfaden: Anfragen, die mit den eigenen Anmeldedaten von Comfy bedient werden, sowie BYOK-Anfragen, die mit einem GCP-Dienstkonto authentifiziert werden. Zulässige Werte sind dort `image/png` und `image/jpeg`; sie werden ohne Unterscheidung der Groß-/Kleinschreibung abgeglichen und vor dem Weiterleiten der Anfrage in Kleinbuchstaben normalisiert. Jeder andere Wert wird mit einem 400 abgelehnt, das dieses Feld nennt. Bei Auslassung gilt `image/png` als Standard. Eine BYOK-Anfrage, die mit einem Google AI Studio API-Schlüssel authentifiziert wird, ist die Ausnahme: Dieses Upstream hat keine solche Eigenschaft und lehnt den gesamten Aufruf ab, wenn sie vorhanden ist. Daher wird das Feld aus der Anfrage entfernt, statt berücksichtigt oder abgelehnt zu werden, und das Ausgabeformat ist das, was AI Studio wählt. Lesen Sie auf jedem Pfad den Medientyp aus dem Antwortteil, den Sie erhalten (`inlineData.mimeType` oder `fileData.mimeType`, wenn `uploadImagesToStorage` gesetzt ist), statt den von Ihnen gesendeten Wert anzunehmen.

generationConfig.imageConfig.imageSize

string

Optional. Gibt die Größe generierter Bilder an. Unterstützte Werte sind 1K, 2K, 4K. Wenn nicht angegeben, verwendet das Modell den Standardwert 1K. Einige Modelle akzeptieren auch eine exakte Größe im Format `WIDTHxHEIGHT` in Pixeln, zum Beispiel `1536x1024`, und einige verwenden standardmäßig 2K.

generationConfig.imageConfig.task

string

Optional. Fordert eine Bildaufgabe statt einer einfachen Generierung an: `SVG_LAYERING` gibt ein editierbares geschichtetes SVG in einem `toolCall`-Teil zurück (`toolCall.args.svg_code`), und `UPSCALE` skaliert das Eingabebild hoch. Nur einige Bildmodelle dokumentieren dieses Feld.

generationConfig.maxOutputTokens

integer

Maximale Anzahl von Tokens, die in der Antwort generiert werden können. Ein Token entspricht etwa 4 Zeichen. 100 Tokens entsprechen ungefähr 60-80 Wörtern.Bereich: `16` bis `65536`

generationConfig.mediaResolution

string

Optional. Die Standard-Detailstufe, mit der das Modell die Eingabebilder liest: `MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM` oder `MEDIA_RESOLUTION_HIGH`. Eine höhere Stufe verwendet mehr Eingabe-Tokens. Die eigene `mediaResolution` eines Teils hat Vorrang davor. Google prüft den Wert.

generationConfig.responseFormat

object[]

Das Audio-Ausgabeformat der Text-to-Speech-Modelle. Setzen Sie audio.mimeType auf AUDIO_WAV, AUDIO_L16, AUDIO_MULAW oder AUDIO_ALAW. Wenn die Angabe fehlt, ist das Audio AUDIO_WAV.

generationConfig.responseFormat[].audio

object

generationConfig.responseFormat[].audio.mimeType

string

Eines von AUDIO_WAV, AUDIO_L16, AUDIO_MULAW oder AUDIO_ALAW.

generationConfig.responseModalities

`TEXT`, `IMAGE`, `AUDIO`[]

generationConfig.seed

integer

Wenn der Seed auf einen bestimmten Wert festgelegt ist, bemüht sich das Modell nach besten Kräften, bei wiederholten Anfragen die gleiche Antwort zu liefern. Deterministische Ausgaben sind nicht garantiert. Außerdem können Änderungen am Modell oder an den Parametereinstellungen, etwa der Temperatur, selbst bei Verwendung desselben Seed-Werts zu Abweichungen in der Antwort führen. Standardmäßig wird ein zufälliger Seed-Wert verwendet. Verfügbar für die folgenden Modelle:, gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.speechConfig

object

Spracheinstellungen für die Text-to-Speech-Modelle (gemini-3.8-flash-tts und gemini-3.8-flash-lite-tts). Legen Sie voiceConfig für einen Sprecher oder multiSpeakerVoiceConfig für zwei Sprecher fest.

generationConfig.speechConfig.multiSpeakerVoiceConfig

object

Die Stimmen einer Konversation mit zwei Sprechern. Jeder Sprechernname muss mit dem speechMetadata.speaker der Teile übereinstimmen, die der jeweilige Sprecher liest.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs

object[]

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].speaker

string

Der Name des Sprechers, wie er in `speechMetadata.speaker` verwendet wird.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].voiceConfig

object

Die Stimme eines Text-to-Speech-Sprechers: ein vorgefertigter Stimmenname wie Kore oder Puck oder eine ID aus der Extended Voice Library.

generationConfig.speechConfig.voiceConfig

object

Die Stimme eines Text-to-Speech-Sprechers: ein vorgefertigter Stimmenname wie Kore oder Puck oder eine ID aus der Extended Voice Library.

generationConfig.speechConfig.voiceConfig.voice

string

generationConfig.stopSequences

string[]

generationConfig.temperature

number

Standard:"1"

Die Temperatur wird für das Sampling während der Antwortgenerierung verwendet, das erfolgt, wenn topP und topK angewendet werden. Die Temperatur steuert den Grad der Zufälligkeit bei der Token-Auswahl. Niedrigere Temperaturen sind für Prompts geeignet, die eine weniger offene oder kreative Antwort erfordern, während höhere Temperaturen zu vielfältigeren oder kreativeren Ergebnissen führen können. Eine Temperatur von 0 bedeutet, dass immer die Token mit der höchsten Wahrscheinlichkeit ausgewählt werden. In diesem Fall sind Antworten für einen bestimmten Prompt weitgehend deterministisch, aber eine geringe Menge an Variation ist weiterhin möglich. Wenn das Modell eine Antwort zurückgibt, die zu allgemein oder zu kurz ist, oder wenn das Modell eine Fallback-Antwort liefert, versuchen Sie, die Temperatur zu erhöhen.Bereich: `0` bis `2`Format: `float`

generationConfig.thinkingConfig

object

Optional. Konfiguration für Thinking-Funktionen. Thinking ist ein Prozess, bei dem das Modell eine komplexe Aufgabe in kleinere Schritte zerlegt, um eine Antwort von höherer Qualität zu generieren.

generationConfig.thinkingConfig.includeThoughts

boolean

Optional. Wenn wahr, nimmt das Modell seine Gedanken in die Antwort auf.

generationConfig.thinkingConfig.thinkingBudget

integer

Optional. Das Token-Budget für den Denkprozess des Modells. Das Modell bemüht sich, dieses Budget einzuhalten.

generationConfig.thinkingConfig.thinkingLevel

string

Optional. Die Denkstufe für das Modell.Mögliche Werte: `THINKING_LEVEL_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`, `MINIMAL`, `XHIGH`

generationConfig.topK

integer

Standard:"40"

Top-K ändert, wie das Modell Tokens für die Ausgabe auswählt. Ein Top-K von 1 bedeutet, dass das nächste ausgewählte Token das wahrscheinlichste aller Tokens im Vokabular des Modells ist. Ein Top-K von 3 bedeutet, dass das nächste Token mithilfe der Temperatur aus den 3 wahrscheinlichsten Tokens ausgewählt wird.Bereich: `1` bis `…`

generationConfig.topP

number

Standard:"0.95"

Wenn angegeben, wird Nucleus-Sampling verwendet. Top-P ändert, wie das Modell Tokens für die Ausgabe auswählt. Tokens werden von der höchsten (siehe top-K) bis zur geringsten Wahrscheinlichkeit ausgewählt, bis die Summe ihrer Wahrscheinlichkeiten dem Top-P-Wert entspricht. Wenn beispielsweise die Tokens A, B und C Wahrscheinlichkeiten von 0.3, 0.2 und 0.1 haben und der Top-P-Wert 0.5 beträgt, wählt das Modell mithilfe der Temperatur entweder A oder B als nächstes Token aus und schließt C als Kandidaten aus. Geben Sie einen niedrigeren Wert für weniger zufällige Antworten und einen höheren Wert für zufälligere Antworten an.Bereich: `0` bis `1`Format: `float`

safetySettings

object[]

Einstellungen pro Anfrage zum Blockieren unsicherer Inhalte. Werden für GenerateContentResponse.candidates durchgesetzt.

safetySettings[].category

string

erforderlich

Mögliche Werte: `HARM_CATEGORY_SEXUALLY_EXPLICIT`, `HARM_CATEGORY_HATE_SPEECH`, `HARM_CATEGORY_HARASSMENT`, `HARM_CATEGORY_DANGEROUS_CONTENT`

safetySettings[].threshold

string

erforderlich

Mögliche Werte: `OFF`, `BLOCK_NONE`, `BLOCK_LOW_AND_ABOVE`, `BLOCK_MEDIUM_AND_ABOVE`, `BLOCK_ONLY_HIGH`

systemInstruction

object

Anweisungen für das Modell, um es zu besserer Leistung zu steuern. Zum Beispiel „Antworten Sie so knapp wie möglich“ oder „Verwenden Sie in Ihrer Antwort keine Fachbegriffe“. Die Textstrings zählen zum Token-Limit. Das Feld role von systemInstruction wird ignoriert und beeinflusst die Leistung des Modells nicht. Hinweis: In parts sollte nur Text verwendet werden, und der Inhalt jedes Parts sollte in einem separaten Absatz stehen.

systemInstruction.parts

object[]

erforderlich

Eine Liste geordneter Teile, aus denen eine einzelne Nachricht besteht. Verschiedene Teile können unterschiedliche IANA-MIME-Typen aufweisen. Informationen zu den Grenzwerten für die Eingänge, etwa die maximale Anzahl an Tokens oder die Anzahl an Bildern, finden Sie in den Modellspezifikationen auf der Seite zu den Google-Modellen.

systemInstruction.parts[].text

string

Ein Text-Prompt oder ein Code-Snippet.

systemInstruction.role

string

Die Identität der Entität, die die Nachricht erstellt. Die folgenden Werte werden unterstützt: user: Dies gibt an, dass die Nachricht von einer echten Person gesendet wird, typischerweise eine benutzergenerierte Nachricht. model: Dies gibt an, dass die Nachricht vom Modell generiert wird. Der Wert model wird verwendet, um Nachrichten vom Modell während Multi-Turn-Konversationen in die Konversation einzufügen. Bei Nicht-Multi-Turn-Konversationen kann dieses Feld leer oder nicht gesetzt bleiben.Mögliche Werte: `user`, `model`

tools

object[]

Ein Stück Code, das es dem System ermöglicht, mit externen Systemen zu interagieren, um eine Aktion oder eine Reihe von Aktionen außerhalb des Wissens und des Kompetenzbereichs des Modells auszuführen. Siehe Function calling.

tools[].functionDeclarations

object[]

tools[].functionDeclarations[].description

string

tools[].functionDeclarations[].name

string

erforderlich

tools[].functionDeclarations[].parameters

object

JSON-Schema für die Funktionsparameter

uploadImagesToStorage

boolean

Wenn wahr, werden generierte Bilder in den Cloud-Speicher hochgeladen und als signierte URLs statt als Inline-Base64-Daten zurückgegeben. Die URLs laufen nach 24 Stunden ab.

videoMetadata

object

Für die Videoeingabe geben Sie den Start- und Endoffset des Videos im Duration-Format an. Um beispielsweise einen 10-Sekunden-Clip ab 1:00 anzugeben, setzen Sie `"startOffset": { "seconds": 60 }` und `"endOffset": { "seconds": 70 }`. Die Metadaten sollten nur angegeben werden, während die Videodaten in inlineData oder fileData bereitgestellt werden.

videoMetadata.endOffset

object

Stellt einen Dauer-Offset für Positionen auf der Video-Zeitleiste dar.

videoMetadata.endOffset.nanos

integer

Vorzeichenbehaftete Bruchteile einer Sekunde mit Auflösung in Nanosekunden. Negative Sekundenwerte mit Bruchteilen müssen dennoch nicht-negative `nanos`-Werte haben.Bereich: `0` bis `999999999`

videoMetadata.endOffset.seconds

integer

Vorzeichenbehaftete Sekunden der Zeitspanne. Muss von -315,576,000,000 bis +315,576,000,000 einschließlich liegen.Bereich: `-315576000000` bis `315576000000`

videoMetadata.startOffset

object

Stellt einen Dauer-Offset für Positionen auf der Video-Zeitleiste dar.

videoMetadata.startOffset.nanos

integer

Vorzeichenbehaftete Bruchteile einer Sekunde mit Auflösung in Nanosekunden. Negative Sekundenwerte mit Bruchteilen müssen dennoch nicht-negative `nanos`-Werte haben.Bereich: `0` bis `999999999`

videoMetadata.startOffset.seconds

integer

Vorzeichenbehaftete Sekunden der Zeitspanne. Muss von -315,576,000,000 bis +315,576,000,000 einschließlich liegen.Bereich: `-315576000000` bis `315576000000`

Generiert aus dem Schema, das Router unter `GET /v2/models/vertexai/gemini-3-pro-image/openapi.json` bereitstellt, demselben Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

candidates

object[]

candidates[].citationMetadata

object

candidates[].citationMetadata.citations

object[]

candidates[].citationMetadata.citations[].authors

string[]

candidates[].citationMetadata.citations[].endIndex

integer

candidates[].citationMetadata.citations[].license

string

candidates[].citationMetadata.citations[].publicationDate

string (date)

Format: `date`

candidates[].citationMetadata.citations[].startIndex

integer

candidates[].citationMetadata.citations[].title

string

candidates[].citationMetadata.citations[].uri

string

candidates[].content

object

Der Inhalt der aktuellen Konversation mit dem Modell. Bei Single-Turn-Abfragen ist dies eine einzelne Instanz. Bei Multi-Turn-Abfragen ist dies ein wiederholtes Feld, das den Gesprächsverlauf und die neueste Anfrage enthält.

candidates[].content.parts

object[]

erforderlich

candidates[].content.parts[].fileData

object

URI-basierte Daten.

candidates[].content.parts[].fileData.fileUri

string

URI

candidates[].content.parts[].fileData.mimeType

string

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässige Werte sind unter anderem die folgenden. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8.4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie unter Gemini-Anforderungen für Audio und Video. Textdateien müssen in UTF-8 kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].imageMetadata

object

Wie ein Image Edit dieses Eingabebild verwendet. Nur einige Bildmodelle dokumentieren dieses Feld; bei den anderen Modellen und bei einem BYOK-Schlüssel für Google AI Studio wird es entfernt.

candidates[].content.parts[].imageMetadata.referenceType

string

`BASE_IMAGE` für das zu bearbeitende Bild oder `MASK` für die Bearbeitungsmaskierung, wobei Weiß den zu ändernden Bereich markiert. Google prüft den Wert.

candidates[].content.parts[].inlineData

object

Inline-Daten als Rohbytes. Für gemini-2.0-flash-lite und gemini-2.0-flash können Sie mit inlineData bis zu 3000 Bilder angeben.

candidates[].content.parts[].inlineData.data

string (byte)

Die Base64-Kodierung des Bildes, PDF- oder Videos, das inline in den Prompt eingefügt werden soll. Wenn Sie Medien inline einfügen, müssen Sie auch den Medientyp (`mimeType`) der Daten angeben. Größenbeschränkung: 20MBFormat: `byte`

candidates[].content.parts[].inlineData.mimeType

string

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässige Werte sind unter anderem die folgenden. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8.4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie unter Gemini-Anforderungen für Audio und Video. Textdateien müssen in UTF-8 kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Wie das Modell das Video dieses Parts liest. Setzen Sie „AGENTIC“, damit das Modell entscheidet, welche Segmente untersucht werden, statt eines Frame-Samplings mit fester Rate. Lassen Sie den Wert weg, um das Standard-Sampling mit fester Rate zu verwenden. Unterstützt von gemini-3.7-flash und neueren Flash-Modellen.

candidates[].content.parts[].mediaResolution

object

Die Detailstufe, mit der das Modell das Bild dieses Teils liest. Eine höhere Stufe verbraucht mehr Eingabe-Tokens. Diese Einstellung hat für diesen Teil Vorrang vor `generationConfig.mediaResolution`.

candidates[].content.parts[].mediaResolution.level

string

`MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM`, `MEDIA_RESOLUTION_HIGH` oder `MEDIA_RESOLUTION_ULTRA_HIGH`. Google prüft den Wert.

candidates[].content.parts[].speechMetadata

object

Einstellungen pro Zug für die Text-to-Speech-Modelle. speaker benennt den konfigurierten Sprecher, der diesen Teil in einer Multi-Speaker-Anfrage liest. style beschreibt die Vortragsart, zum Beispiel „cheerful“. Beide zählen als Eingabe-Token.

candidates[].content.parts[].speechMetadata.speaker

string

candidates[].content.parts[].speechMetadata.style

string

candidates[].content.parts[].text

string

Ein Text-Prompt oder ein Code-Snippet.

candidates[].content.parts[].thought

boolean

Gibt an, dass dieser Teil ein Denk- oder Reasoning-Schritt des Modells ist.

candidates[].content.parts[].thoughtSignature

string

Eine opake Signatur, die das Modell für einen Part zurückgibt. Senden Sie in einer Multi-Turn-Anfrage die Parts jeder früheren Modellrunde mit unveränderten Signaturen zurück. Eine Signatur kann mehrere Megabyte groß sein.

candidates[].content.parts[].toolCall

object

Ein Werkzeugaufruf, den das Modell ausgeführt hat, zurückgegeben in der Form, in der Google ihn sendet. Eine Bildaufgabe `SVG_LAYERING` gibt ihr SVG in `toolCall.args.svg_code` zurück.

candidates[].content.parts[].toolResponse

object

Das Ergebnis eines früheren `toolCall`, in einem späteren Turn zurückgesendet, so wie Google es definiert.

candidates[].content.role

string

Mögliche Werte: `user`, `model`

candidates[].finishReason

string

candidates[].safetyRatings

object[]

candidates[].safetyRatings[].category

string

Mögliche Werte: `HARM_CATEGORY_SEXUALLY_EXPLICIT`, `HARM_CATEGORY_HATE_SPEECH`, `HARM_CATEGORY_HARASSMENT`, `HARM_CATEGORY_DANGEROUS_CONTENT`

candidates[].safetyRatings[].probability

string

Die Wahrscheinlichkeit, dass der Inhalt gegen die angegebene Sicherheitskategorie verstößtMögliche Werte: `NEGLIGIBLE`, `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`

createTime

string

Zeitstempel, zu dem die Antwort erstellt wurde.

modelVersion

string

Die Modellversion, die zum Generieren der Antwort verwendet wird.

promptFeedback

object

promptFeedback.blockReason

string

promptFeedback.blockReasonMessage

string

promptFeedback.safetyRatings

object[]

promptFeedback.safetyRatings[].category

string

Mögliche Werte: `HARM_CATEGORY_SEXUALLY_EXPLICIT`, `HARM_CATEGORY_HATE_SPEECH`, `HARM_CATEGORY_HARASSMENT`, `HARM_CATEGORY_DANGEROUS_CONTENT`

promptFeedback.safetyRatings[].probability

string

Die Wahrscheinlichkeit, dass der Inhalt gegen die angegebene Sicherheitskategorie verstößtMögliche Werte: `NEGLIGIBLE`, `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`

responseId

string

Eindeutige Kennung für die Antwort.

usageMetadata

object

usageMetadata.cacheTokensDetails

object[]

Nur Ausgabe. Aufschlüsselung der zwischengespeicherten Eingabe-Tokens nach Modalität.

usageMetadata.cacheTokensDetails[].modality

string

Typ der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.cacheTokensDetails[].tokenCount

integer

Anzahl der Tokens für die angegebene Modalität.

usageMetadata.cachedContentTokenCount

integer

Nur Ausgabe. Anzahl der Tokens im zwischengespeicherten Teil der Eingabe (der zwischengespeicherte Inhalt).

usageMetadata.candidatesTokenCount

integer

Anzahl der Tokens in der Antwort (bzw. den Antworten).

usageMetadata.candidatesTokensDetails

object[]

Aufschlüsselung der Kandidaten-Tokens nach Modalität.

usageMetadata.candidatesTokensDetails[].modality

string

Typ der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.candidatesTokensDetails[].tokenCount

integer

Anzahl der Tokens für die angegebene Modalität.

usageMetadata.promptTokenCount

integer

Anzahl der Tokens in der Anfrage. Wenn cachedContent gesetzt ist, ist dies weiterhin die gesamte effektive Prompt-Größe, was bedeutet, dass die Anzahl der Tokens im zwischengespeicherten Inhalt enthalten ist.

usageMetadata.promptTokensDetails

object[]

Aufschlüsselung der Prompt-Tokens nach Modalität.

usageMetadata.promptTokensDetails[].modality

string

Typ der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.promptTokensDetails[].tokenCount

integer

Anzahl der Tokens für die angegebene Modalität.

usageMetadata.thoughtsTokenCount

integer

Anzahl der Token in der Thoughts-Ausgabe.

usageMetadata.toolUsePromptTokenCount

integer

Anzahl der Tokens in den Prompts zur Werkzeugnutzung.

usageMetadata.toolUsePromptTokensDetails

object[]

Aufschlüsselung der Prompt-Tokens für die Werkzeugnutzung nach Modalität.

usageMetadata.toolUsePromptTokensDetails[].modality

string

Typ der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.toolUsePromptTokensDetails[].tokenCount

integer

Anzahl der Tokens für die angegebene Modalität.

usageMetadata.totalTokenCount

integer

Gesamtzahl der Tokens (Prompt + Kandidaten).

usageMetadata.trafficType

string

Traffic-Typ, der für die Anfrage verwendet wird (z. B. PROVISIONED_THROUGHPUT).

## Beispiele

### Eingaben
    
    
    {
      "contents": [
        {
          "role": "user",
          "parts": [
            {
              "text": "a single red maple leaf on a plain white background, studio lighting"
            }
          ]
        }
      ],
      "generationConfig": {
        "responseModalities": [
          "IMAGE"
        ],
        "imageConfig": {
          "aspectRatio": "1:1"
        }
      }
    }
    

### Ausgaben
    
    
    {
      "candidates": [
        {
          "content": {
            "role": "model",
            "parts": [
              {
                "inlineData": {
                  "mimeType": "image/png",
                  "data": "PGJhc2U2ND4="
                }
              }
            ]
          },
          "finishReason": "STOP"
        }
      ],
      "usageMetadata": {
        "promptTokenCount": 12,
        "candidatesTokenCount": 1290
      }
    }
    

### Die Parts lesen

Standardmäßig enthalten generierte Bild-Parts base64-Bytes in `inlineData.data` und einen Medientyp in `inlineData.mimeType`. Dekodieren Sie die Bytes und speichern Sie sie in einer Datei. Mit `uploadImagesToStorage: true` verwenden hochgeladene Bilder stattdessen `fileData.fileUri` für eine signierte URL und `fileData.mimeType` für den Medientyp. Laden Sie diese Bilder herunter, bevor die URLs ablaufen, also 24 Stunden nach ihrer Erstellung. **`fileData` kann in einer Antwort auftauchen, die es gar nicht angefordert hat.** Die beiden Formen gelten pro Part, nicht pro Antwort: Ist `uploadImagesToStorage: true` gesetzt, bleibt ein Bild, dessen Upload fehlschlägt, als `inlineData` erhalten, sodass eine Antwort beide Formen mischen kann. Verzweigen Sie danach, welcher Schlüssel vorhanden ist, und nicht danach, was Sie angefordert haben. Der einzige Fall, der nicht eintreten kann, ist der umgekehrte: Ist das Feld nicht gesetzt oder `false`, kommt jedes generierte Bild als `inlineData` zurück, und es wird kein `fileData`-Bild-Part erzeugt. Text-Parts können ebenfalls auftauchen, und das Bild ist nicht zwingend der erste Part. Wählen Sie einen Part daher über das Feld aus, das Sie benötigen, und nicht über den Index. Der Pfad `candidates[0].content.parts[0].inlineData.data` in den Quickstart-Beispielen oben liest den einzigen Inline-Part der Beispielantwort auf dieser Seite; prüfen Sie bei einer echten Antwort `parts` auf den gewünschten Schlüssel, statt Position 0 zu indizieren. **`thoughtSignature` ist ebenfalls ein Part-Feld, und es ist groß.** Ein Part kann `thoughtSignature` tragen, eine undurchsichtige base64-Signatur der Denkweise des Modells, die existiert, damit der Gedanke in einer späteren Anfrage erneut abgespielt werden kann. Im oben generierten Schema fehlt es, weil dieses dem Request/Response-Dokument folgt, das Router veröffentlicht. Auf echten Antworten gemessen liegt es bei etwa 1 bis 2 MB pro Part, vergleichbar mit dem Bild selbst. Es lohnt sich daher, dafür Budget einzuplanen oder es explizit zu verwerfen, wenn Sie Antworten protokollieren, sie über eine serverlose Funktion weiterleiten oder sie speichern.

### `imageSize` ist eine Klasse, keine Breite

`generationConfig.imageConfig.imageSize` akzeptiert `1K`, `2K` oder `4K`, und jede Stufe verdoppelt beide Kanten, statt eine Breite festzulegen. Eine 16:9-Anfrage maß 1376x768 bei etwa 1.35 MB unter `1K` und 2752x1536 bei etwa 5.6 MB unter `2K`: dasselbe Seitenverhältnis, viermal so viele Pixel und rund viermal so viele Bytes. `2K` bedeutet also nicht ein Bild mit 2048 Pixel Breite, und wenn Sie einen Upload-Pfad, ein Limit für den Antwort-Body oder einen Storage-Bucket gegen `2K` dimensionieren, als wäre es eine Breite, provisionieren Sie ihn um etwa das Vierfache zu klein.

### Referenzen verketten

Wenn Sie ein zuvor generiertes Bild direkt wieder einspeisen, erhalten Sie einen neuen Kamera-Winkel auf dasselbe Motiv. Eine Folge von Aufnahmen einer Szene ist daher eine Kette von Aufrufen und nicht ein Prompt, der alles auf einmal beschreiben muss. Architektur, Materialien und Beleuchtung bleiben oft über eine Kette hinweg erhalten, aber das Modell garantiert es nicht. Behandeln Sie Kontinuität als ein wahrscheinliches Ergebnis, das Sie prüfen sollten, und nicht als eine Eigenschaft, auf die Sie sich verlassen können. Senden Sie das Bild in der Form zurück, die die vorherige Antwort verwendet hat. Nehmen Sie bei einem `inlineData`-Part die base64-Bytes aus `inlineData.data` und senden Sie sie unverändert als `inlineData`, wie unten gezeigt. Bei einem Part, der unter `uploadImagesToStorage: true` als `fileData` zurückkam, senden Sie stattdessen `fileData.fileUri` und `fileData.mimeType` als `fileData`-Part, solange die signierte URL noch gültig ist; ein erneutes Hochladen der Bytes als `inlineData` funktioniert ebenfalls und läuft nicht ab. Fordern Sie dann die gewünschte Änderung an:
    
    
    {
      "contents": [
        {
          "role": "user",
          "parts": [
            {
              "inlineData": {
                "mimeType": "image/png",
                "data": "<the base64 from candidates[0].content.parts[].inlineData.data of the previous response>"
              }
            },
            { "text": "the same room, viewed from the opposite corner at eye level" }
          ]
        }
      ],
      "generationConfig": {
        "responseModalities": ["IMAGE"],
        "imageConfig": { "aspectRatio": "16:9" }
      }
    }
    

Jeder Aufruf ist unabhängig. Übergeben Sie daher das Bild, auf dem Sie aufbauen möchten, statt sich auf den Gesprächsverlauf zu verlassen. Achten Sie beim Verketten auf die Größe des Request-Bodys: Das Inline-Bild zählt gegen das [Limit für den Request-Body](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped) von Router, und ein `2K`-Bild hat etwa viermal so viele Bytes wie ein `1K`-Bild.

## Bevor Sie live gehen

Die SDKs erstellen einen `Idempotency-Key` und verwenden ihn bei automatischen Wiederholungsversuchen erneut. Bei manuellen Wiederholungsversuchen sollten Sie den ursprünglichen Schlüssel wiederverwenden. Router kann die Verbindung bis zu 10 Minuten lang offen halten. Wenn eine Anfrage fehlschlägt, sendet Router einen Response-Header `X-Comfy-Error-Type`, der den Grund erklärt. Ein `422` bedeutet, dass Router die Eingabe abgelehnt hat, bevor der Anbieter aufgerufen wurde, und ein `413` bedeutet, dass der Request-Body größer war, als Router akzeptiert. Laden Sie generierte Assets zeitnah herunter, da [Ergebnis-URLs ablaufen können](https://docs.comfy.org/de/development/comfy-router/reference#result-assets). Jede oben in einer Feldbeschreibung genannte Größenbeschränkung ist die eigene Obergrenze des Anbieters für dieses Feld, zitiert aus der Spezifikation des Anbieters. Router wendet eine separate Obergrenze auf den gesamten Request-Body an, gegen die auch base64-kodierte Medien zählen: siehe [Größe des Request-Bodys](https://docs.comfy.org/de/development/comfy-router/limitations#request-bodies-are-capped). Diese Seite dokumentiert ein Partner-Modell, das über Comfy Router aufgerufen wird. Dasselbe Paket `comfy-sdk` / `@comfyorg/sdk` enthält außerdem einen zweiten Client, mit dem Sie einen kompletten ComfyUI-Workflow-Graph auf Comfy Cloud ausführen: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, mit `client.workflows`, `client.assets` und `client.jobs`. Siehe [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks). Den Preis dieses Modells und den Vergleich mit anderen Modellen finden Sie unter [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentifizierung, Idempotenz, Request-IDs, Fehlerkategorien, Taktung der Wiederholungsversuche, Ausgabenlimits.

## Die Router-API verwenden

Modell-Erkennung, Validierungsfehler, Wiederholungsversuche und Abrechnung.

## Einschränkungen

Was Router heute nicht leistet und was Sie stattdessen verwenden sollten.

Zuletzt geändert am 22. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/google/nano-banana-pro/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/google/nano-banana-pro/code)

[Nano Banana 2](https://docs.comfy.org/de/development/comfy-router/models/google/nano-banana-2/code)[Starfish](https://docs.comfy.org/de/development/comfy-router/models/heygen/starfish/code)
