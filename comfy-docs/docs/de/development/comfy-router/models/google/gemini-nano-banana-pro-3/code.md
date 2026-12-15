---
url: https://docs.comfy.org/de/development/comfy-router/models/google/gemini-nano-banana-pro-3/code/
title: Gemini Nano Banana Pro 3 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:52.904724+00:00
---

# Gemini Nano Banana Pro 3 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/google/gemini-nano-banana-pro-3/code/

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



Google

# Gemini Nano Banana Pro 3 mit Comfy Router verwenden

Seite kopierenSeite kopieren

vertexai/gemini-nano-banana-pro-3 über Comfy Router aufrufen: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `vertexai/gemini-nano-banana-pro-3`, bereitgestellt von Comfy Router von Google. **Eingabe:** Text, Bild · **Ausgabe:** Bild + Text

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über direktes HTTP. **Modell-ID:** `vertexai/gemini-nano-banana-pro-3` **Endpunkt:** `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "vertexai/gemini-nano-banana-pro-3",
            {
                "contents": [
                    {
                        "parts": [
                            {
                                "text": "A lighthouse on a cliff at dusk, watercolor.",
                            },
                        ],
                        "role": "user",
                    },
                ],
                "generationConfig": {
                    "imageConfig": {
                        "aspectRatio": "16:9",
                        "imageSize": "2K",
                    },
                    "responseModalities": ["IMAGE"],
                },
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("vertexai/gemini-nano-banana-pro-3", {
      contents: [
        {
          parts: [
            {
              text: "A lighthouse on a cliff at dusk, watercolor.",
            },
          ],
          role: "user",
        },
      ],
      generationConfig: {
        imageConfig: {
          aspectRatio: "16:9",
          imageSize: "2K",
        },
        responseModalities: ["IMAGE"],
      },
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"A lighthouse on a cliff at dusk, watercolor.\"}],\"role\":\"user\"}], \"generationConfig\": {\"imageConfig\":{\"aspectRatio\":\"16:9\",\"imageSize\":\"2K\"},\"responseModalities\":[\"IMAGE\"]}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3/requests`. Der Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen wurde, und das Ergebnis wird abgerufen, sobald es bereit ist: aus diesem Prozess oder aus einem anderen. [Auslieferung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abruf im Detail.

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
                "vertexai/gemini-nano-banana-pro-3",
                {
                    "contents": [
                        {
                            "parts": [
                                {
                                    "text": "A lighthouse on a cliff at dusk, watercolor.",
                                },
                            ],
                            "role": "user",
                        },
                    ],
                    "generationConfig": {
                        "imageConfig": {
                            "aspectRatio": "16:9",
                            "imageSize": "2K",
                        },
                        "responseModalities": ["IMAGE"],
                    },
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
            # Abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server genannte Retry-After-Zeit abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die Payload des Anbieters selbst, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("vertexai/gemini-nano-banana-pro-3", {
      contents: [
        {
          parts: [
            {
              text: "A lighthouse on a cliff at dusk, watercolor.",
            },
          ],
          role: "user",
        },
      ],
      generationConfig: {
        imageConfig: {
          aspectRatio: "16:9",
          imageSize: "2K",
        },
        responseModalities: ["IMAGE"],
      },
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess braucht
    
    // Abfragen, bis die Anfrage abgeschlossen ist; dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgewiesen.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Der Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"A lighthouse on a cliff at dusk, watercolor.\"}],\"role\":\"user\"}], \"generationConfig\": {\"imageConfig\":{\"aspectRatio\":\"16:9\",\"imageSize\":\"2K\"},\"responseModalities\":[\"IMAGE\"]}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist; dabei in jeder Antwort die genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-pro-3/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

contents

object[]

erforderlich

Der Inhalt der aktuellen Unterhaltung mit dem Modell. Bei Anfragen mit einem einzelnen Turn ist dies eine einzelne Instanz. Bei Anfragen mit mehreren Turns ist dies ein wiederholtes Feld, das den Gesprächsverlauf und die neueste Anfrage enthält.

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

Der Medientyp der Datei, die in den Feldern data oder fileUri angegeben ist. Zulässige Werte sind unter anderem die folgenden. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8.4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie in den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].imageMetadata

object

Wie eine Bildbearbeitung dieses Eingabebild verwendet. Nur einige Bildmodelle dokumentieren dieses Feld; bei den anderen und bei einem BYOK-Schlüssel für Google AI Studio wird es entfernt.

contents[].parts[].imageMetadata.referenceType

string

`BASE_IMAGE` für das zu bearbeitende Bild oder `MASK` für die Bearbeitungsmaskierung, wobei Weiß den zu ändernden Bereich markiert. Google prüft den Wert.

contents[].parts[].inlineData

object

Inline-Daten in Rohbytes. Für gemini-2.0-flash-lite und gemini-2.0-flash können Sie mit inlineData bis zu 3000 Bilder angeben.

contents[].parts[].inlineData.data

string (byte)

Die Base64-Kodierung von Bild, PDF oder Video, um diese inline in den Prompt aufzunehmen. Wenn Sie Medien inline einbinden, müssen Sie außerdem den Medientyp (mimeType) der Daten angeben. Größenlimit: 20MBFormat: `byte`

contents[].parts[].inlineData.mimeType

string

Der Medientyp der Datei, die in den Feldern data oder fileUri angegeben ist. Zulässige Werte sind unter anderem die folgenden. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8.4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie in den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Wie das Modell das Video dieses Teils liest. Legen Sie „AGENTIC“ fest, damit das Modell entscheidet, welche Segmente es untersucht, anstatt Frame-Sampling mit fester Rate zu verwenden. Lassen Sie den Wert weg, um das standardmäßige Sampling mit fester Rate zu verwenden. Unterstützt auf gemini-3.7-flash und neueren Flash-Modellen.

contents[].parts[].mediaResolution

object

Der Detailgrad, mit dem das Modell das Bild dieses Teils liest. Eine höhere Stufe verbraucht mehr Eingabe-Tokens. Diese Einstellung hat für diesen Teil Vorrang vor `generationConfig.mediaResolution`.

contents[].parts[].mediaResolution.level

string

`MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM`, `MEDIA_RESOLUTION_HIGH` oder `MEDIA_RESOLUTION_ULTRA_HIGH`. Google prüft den Wert.

contents[].parts[].speechMetadata

object

Einstellungen pro Turn für die Text-to-Speech-Modelle. Das Feld speaker benennt den konfigurierten Sprecher, der diesen Teil in einer Anfrage mit mehreren Sprechern liest. Das Feld style beschreibt die Vortragsweise, zum Beispiel „cheerful“. Beide zählen als Eingabe-Tokens.

contents[].parts[].speechMetadata.speaker

string

contents[].parts[].speechMetadata.style

string

contents[].parts[].text

string

Ein Text-Prompt oder Codeschnipsel.

contents[].parts[].thought

boolean

Gibt an, dass dieser Teil ein Denk- oder Schlussfolgerungsschritt des Modells ist.

contents[].parts[].thoughtSignature

string

Eine opake Signatur, die das Modell zu einem Teil zurückgibt. Senden Sie in einer Anfrage mit mehreren Turns die Teile jedes früheren Modell-Turns mit unveränderten Signaturen zurück. Eine Signatur kann mehrere Megabytes groß sein.

contents[].parts[].toolCall

object

Ein Werkzeugaufruf des Modells, zurückgegeben so, wie Google ihn sendet. Eine Bildaufgabe mit `SVG_LAYERING` gibt ihr SVG in `toolCall.args.svg_code` zurück.

contents[].parts[].toolResponse

object

Das Ergebnis eines früheren `toolCall`, das in einem späteren Turn gemäß der Definition von Google zurückgesendet wird.

contents[].role

string

Mögliche Werte: `user`, `model`

generationConfig

object

Sampling-, Längen- und Ausgabeeinstellungen für die Generierung. Jedes Feld ist optional: Bei den unten aufgeführten Feldern, die einen `default` deklarieren, wird dieser angewendet, wenn das Feld weggelassen wird; die übrigen greifen auf das Verhalten des Modells selbst zurück.

generationConfig.imageConfig

object

Konfiguration für die Bildgenerierung

generationConfig.imageConfig.aspectRatio

string

Optional. Seitenverhältnis des generierten Bildes. Lassen Sie es weg, damit das Modell selbst wählt. Es wird nicht benötigt, wenn `imageSize` ein exaktes `WIDTHxHEIGHT` ist, das die Form bereits festlegt.Mögliche Werte: `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`, `1:4`, `4:1`, `1:8`, `8:1`

generationConfig.imageConfig.background

string

Optional. `TRANSPARENT` fordert ein PNG mit Alphakanal und transparentem Hintergrund an; `OPAQUE` fordert einen deckenden Hintergrund an; `AUTO` lässt das Modell wählen.Mögliche Werte: `AUTO`, `OPAQUE`, `TRANSPARENT`

generationConfig.imageConfig.imageOutputOptions

object

Optional. Das Bildausgabeformat für generierte Bilder.

generationConfig.imageConfig.imageOutputOptions.compressionQuality

integer

Optional. Die Komprimierungsqualität des Ausgabebildes.

generationConfig.imageConfig.imageOutputOptions.mimeType

string

Optional. Das Bildformat, in dem die Ausgabe gespeichert werden soll, auf den Vertex-AI-Pfaden: Anfragen, die mit Comfys eigenen Anmeldedaten bedient werden, und BYOK-Anfragen, die mit einem GCP-Servicekonto authentifiziert werden. Akzeptiert werden dort `image/png` und `image/jpeg`, abgeglichen ohne Rücksicht auf Groß- und Kleinschreibung und vor dem Weiterleiten der Anfrage in Kleinbuchstaben normalisiert; jeder andere Wert wird mit einem 400 abgelehnt, das dieses Feld nennt. Ohne Angabe gilt `image/png`. Die Ausnahme ist eine BYOK-Anfrage, die mit einem Google AI Studio API-Schlüssel authentifiziert wird: Dieser Upstream kennt diese Eigenschaft nicht und lehnt den gesamten Aufruf ab, wenn sie vorhanden ist. Deshalb wird das Feld aus der Anfrage entfernt, statt berücksichtigt oder abgelehnt zu werden, und das Ausgabeformat ist das, was AI Studio wählt. Lesen Sie auf jedem Pfad den Medientyp aus dem Antwortteil, den Sie erhalten (`inlineData.mimeType` oder `fileData.mimeType`, wenn `uploadImagesToStorage` gesetzt ist), statt den von Ihnen gesendeten Wert anzunehmen.

generationConfig.imageConfig.imageSize

`1K`, `2K`, `4K`, `8K` | string

Optional. Größe des generierten Bildes: eine der benannten Größen `1K`, `2K`, `4K` oder `8K`, oder eine exakte Größe als `WIDTHxHEIGHT` in Pixeln, zum Beispiel `1536x1024`. Eine exakte Größe darf insgesamt höchstens 2048x2048 Pixel Fläche und in jeder Ausrichtung höchstens 8:1 haben; diese beiden Grenzen setzt Vertex AI durch, nicht dieses Schema.

generationConfig.imageConfig.task

string

Optional. Fordert eine Bildaufgabe statt einer einfachen Generierung an: `SVG_LAYERING` gibt ein editierbares, geschichtetes SVG in einem `toolCall`-Teil zurück (`toolCall.args.svg_code`), und `UPSCALE` skaliert das Eingabebild hoch.Mögliche Werte: `SVG_LAYERING`, `UPSCALE`

generationConfig.maxOutputTokens

integer

Maximale Anzahl an Tokens, die in der Antwort generiert werden können. Ein Token entspricht ungefähr 4 Zeichen. 100 Tokens entsprechen etwa 60-80 Wörtern.Bereich: `16` bis `65536`

generationConfig.mediaResolution

string

Optional. Der Standard-Detailgrad, mit dem das Modell die Eingabebilder liest: `MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM` oder `MEDIA_RESOLUTION_HIGH`. Ein höherer Grad verbraucht mehr Eingabe-Tokens. Der eigene `mediaResolution` eines Teils hat Vorrang davor. Google prüft den Wert.

generationConfig.responseFormat

object[]

Das Ausgabe-Audioformat der Text-to-Speech-Modelle. Setzen Sie audio.mimeType auf AUDIO_WAV, AUDIO_L16, AUDIO_MULAW oder AUDIO_ALAW. Ohne Angabe ist das Audio AUDIO_WAV.

generationConfig.responseFormat[].audio

object

generationConfig.responseFormat[].audio.mimeType

string

Einer von AUDIO_WAV, AUDIO_L16, AUDIO_MULAW oder AUDIO_ALAW.

generationConfig.responseModalities

`TEXT`, `IMAGE`, `AUDIO`[]

generationConfig.seed

integer

Wenn seed auf einen bestimmten Wert festgelegt ist, bemüht sich das Modell, bei wiederholten Anfragen die gleiche Antwort zu liefern. Eine deterministische Ausgabe ist nicht garantiert. Außerdem können Änderungen am Modell oder an den Einstellungen von Parametern wie der Temperatur selbst bei gleichem seed-Wert Abweichungen in der Antwort verursachen. Standardmäßig wird ein zufälliger seed-Wert verwendet. Verfügbar für die folgenden Modelle:, gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.speechConfig

object

Stimmen-Einstellungen für die Text-to-Speech-Modelle (gemini-3.8-flash-tts und gemini-3.8-flash-lite-tts). Legen Sie voiceConfig für einen Sprecher fest oder multiSpeakerVoiceConfig für zwei Sprecher.

generationConfig.speechConfig.multiSpeakerVoiceConfig

object

Die Stimmen eines Gesprächs mit zwei Sprechern. Jeder Sprechername muss mit dem speechMetadata.speaker der Teile übereinstimmen, die dieser Sprecher liest.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs

object[]

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].speaker

string

Der Sprechername, wie er in speechMetadata.speaker verwendet wird.

generationConfig.speechConfig.multiSpeakerVoiceConfig.speakerVoiceConfigs[].voiceConfig

object

Die Stimme eines Text-to-Speech-Sprechers: ein vordefinierter Stimmenname wie Kore oder Puck oder eine ID aus der Extended Voice Library.

generationConfig.speechConfig.voiceConfig

object

Die Stimme eines Text-to-Speech-Sprechers: ein vordefinierter Stimmenname wie Kore oder Puck oder eine ID aus der Extended Voice Library.

generationConfig.speechConfig.voiceConfig.voice

string

generationConfig.stopSequences

string[]

generationConfig.temperature

number

Standard:"1"

Die Temperatur wird für das Sampling während der Antwortgenerierung verwendet, das erfolgt, wenn topP und topK angewendet werden. Die Temperatur steuert den Grad der Zufälligkeit bei der Token-Auswahl. Niedrigere Temperaturen sind gut für Prompts, die eine weniger offene oder kreative Antwort erfordern, während höhere Temperaturen zu vielfältigeren oder kreativeren Ergebnissen führen können. Eine Temperatur von 0 bedeutet, dass immer die Token mit der höchsten Wahrscheinlichkeit ausgewählt werden. In diesem Fall sind die Antworten auf einen bestimmten Prompt weitgehend deterministisch, aber eine geringe Variation ist weiterhin möglich. Wenn das Modell eine zu generische oder zu kurze Antwort zurückgibt oder eine Fallback-Antwort liefert, versuchen Sie, die Temperatur zu erhöhenBereich: `0` bis `2`Format: `float`

generationConfig.thinkingConfig

object

Optional. Konfiguration für Thinking-Funktionen. Thinking ist ein Prozess, bei dem das Modell eine komplexe Aufgabe in kleinere Schritte zerlegt, um eine Antwort in höherer Qualität zu generieren.

generationConfig.thinkingConfig.includeThoughts

boolean

Optional. Wenn wahr, fügt das Modell seine Gedanken in die Antwort ein.

generationConfig.thinkingConfig.thinkingBudget

integer

Optional. Das Token-Budget für den Thinking-Prozess des Modells. Das Modell bemüht sich, innerhalb dieses Budgets zu bleiben.

generationConfig.thinkingConfig.thinkingLevel

string

Optional. Die Thinking-Stufe für das Modell.Mögliche Werte: `THINKING_LEVEL_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`, `MINIMAL`, `XHIGH`

generationConfig.topK

integer

Standard:"40"

Top-K ändert, wie das Modell Token für die Ausgabe auswählt. Ein Top-K von 1 bedeutet, dass das nächste ausgewählte Token das wahrscheinlichste unter allen Token im Vokabular des Modells ist. Ein Top-K von 3 bedeutet, dass das nächste Token mithilfe der Temperatur unter den 3 wahrscheinlichsten Token ausgewählt wird.Bereich: `1` bis `…`

generationConfig.topP

number

Standard:"0.95"

Wenn angegeben, wird Nucleus-Sampling verwendet. Top-P ändert, wie das Modell Token für die Ausgabe auswählt. Token werden vom wahrscheinlichsten (siehe Top-K) bis zum unwahrscheinlichsten ausgewählt, bis die Summe ihrer Wahrscheinlichkeiten dem Top-P-Wert entspricht. Wenn beispielsweise die Token A, B und C eine Wahrscheinlichkeit von 0.3, 0.2 und 0.1 haben und der Top-P-Wert 0.5 ist, wählt das Modell mithilfe der Temperatur entweder A oder B als nächstes Token und schließt C als Kandidaten aus. Geben Sie einen niedrigeren Wert für weniger zufällige Antworten und einen höheren Wert für zufälligere Antworten an.Bereich: `0` bis `1`Format: `float`

safetySettings

object[]

Einstellungen pro Anfrage zum Blockieren unsicherer Inhalte. Werden auf GenerateContentResponse.candidates durchgesetzt.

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

Anweisungen für das Modell, um es zu besserer Leistung zu lenken. Zum Beispiel: „Antworten Sie so prägnant wie möglich“ oder „Verwenden Sie in Ihrer Antwort keine Fachbegriffe“. Die Textzeichenfolgen zählen zum Token-Limit. Das Feld role von systemInstruction wird ignoriert und beeinflusst die Leistung des Modells nicht. Hinweis: In parts sollte nur Text verwendet werden, und der Inhalt jedes parts sollte in einem eigenen Absatz stehen.

systemInstruction.parts

object[]

erforderlich

Eine Liste geordneter Teile, die eine einzelne Nachricht bilden. Verschiedene Teile können unterschiedliche IANA-MIME-Typen haben. Zu den Limits für die Eingänge, etwa die maximale Anzahl an Token oder die Anzahl an Bildern, siehe die Modellspezifikationen auf der Google-Modelle-Seite.

systemInstruction.parts[].text

string

Ein Text-Prompt oder ein Code-Schnipsel.

systemInstruction.role

string

Die Identität der Entität, die die Nachricht erstellt. Die folgenden Werte werden unterstützt: user: Dies bedeutet, dass die Nachricht von einer echten Person gesendet wird, typischerweise eine vom Benutzer erstellte Nachricht. model: Dies bedeutet, dass die Nachricht vom Modell generiert wird. Der Wert model wird verwendet, um Nachrichten des Modells während Multi-Turn-Konversationen in die Konversation einzufügen. Bei Konversationen, die keine Multi-Turn-Konversationen sind, kann dieses Feld leer bleiben oder nicht gesetzt werden.Mögliche Werte: `user`, `model`

tools

object[]

Ein Stück Code, das dem System ermöglicht, mit externen Systemen zu interagieren, um eine Aktion oder eine Reihe von Aktionen außerhalb des Wissens und des Umfangs des Modells auszuführen. Siehe Function calling.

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

Wenn wahr, werden generierte Bilder in den Cloud-Speicher hochgeladen und als signierte URLs anstelle von Inline-Base64-Daten zurückgegeben. Die URLs verfallen nach 24 Stunden.

videoMetadata

object

Bei Videoeingaben der Start- und Endoffset des Videos im Duration-Format. Um etwa einen 10-Sekunden-Clip ab 1:00 festzulegen, setzen Sie “startOffset”: { “seconds”: 60 } und “endOffset”: { “seconds”: 70 }. Die Metadaten sollten nur angegeben werden, solange die Videodaten in inlineData oder fileData vorliegen.

videoMetadata.endOffset

object

Represents a duration offset for video timeline positions.

videoMetadata.endOffset.nanos

integer

Signed fractions of a second at nanosecond resolution. Negative second values with fractions must still have non-negative nanos values.Range: `0` to `999999999`

videoMetadata.endOffset.seconds

integer

Signed seconds of the span of time. Must be from -315,576,000,000 to +315,576,000,000 inclusive.Range: `-315576000000` to `315576000000`

videoMetadata.startOffset

object

Represents a duration offset for video timeline positions.

videoMetadata.startOffset.nanos

integer

Signed fractions of a second at nanosecond resolution. Negative second values with fractions must still have non-negative nanos values.Range: `0` to `999999999`

videoMetadata.startOffset.seconds

integer

Signed seconds of the span of time. Must be from -315,576,000,000 to +315,576,000,000 inclusive.Range: `-315576000000` to `315576000000`

Generiert aus dem Schema, das der Router unter `GET /v2/models/vertexai/gemini-nano-banana-pro-3/openapi.json` bereitstellt, also demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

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

Der Medientyp der Datei, die in den Feldern data oder fileUri angegeben ist. Zulässige Werte sind die folgenden. Bei gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie unter Gemini audio and video requirements. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].imageMetadata

object

Wie eine Bildbearbeitung dieses Eingabebild verwendet. Nur einige Bildmodelle dokumentieren dieses Feld; bei den anderen wird es entfernt, ebenso bei einem BYOK-Schlüssel für Google AI Studio.

candidates[].content.parts[].imageMetadata.referenceType

string

`BASE_IMAGE` für das zu bearbeitende Bild oder `MASK` für die Bearbeitungsmaskierung, wobei Weiß den zu ändernden Bereich markiert. Google prüft den Wert.

candidates[].content.parts[].inlineData

object

Inline-Daten als Rohbytes. Bei gemini-2.0-flash-lite und gemini-2.0-flash können Sie mit inlineData bis zu 3000 Bilder angeben.

candidates[].content.parts[].inlineData.data

string (byte)

Die Base64-Kodierung des Bildes, PDFs oder Videos, das inline in den Prompt aufgenommen werden soll. Wenn Sie Medien inline einfügen, müssen Sie außerdem den Medientyp (mimeType) der Daten angeben. Größenlimit: 20MBFormat: `byte`

candidates[].content.parts[].inlineData.mimeType

string

Der Medientyp der Datei, die in den Feldern data oder fileUri angegeben ist. Zulässige Werte sind die folgenden. Bei gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie unter Gemini audio and video requirements. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Wie das Modell das Video dieses Teils liest. Legen Sie “AGENTIC” fest, damit das Modell entscheidet, welche Segmente untersucht werden, statt einer Frame-Stichprobe mit fester Rate. Lassen Sie das Feld weg für die standardmäßige Stichprobe mit fester Rate. Unterstützt auf gemini-3.7-flash und neueren Flash-Modellen.

candidates[].content.parts[].mediaResolution

object

Der Detailgrad, mit dem das Modell das Bild dieses Teils liest. Eine höhere Stufe verbraucht mehr Eingabe-Tokens. Diese Einstellung hat für diesen Teil Vorrang vor `generationConfig.mediaResolution`.

candidates[].content.parts[].mediaResolution.level

string

`MEDIA_RESOLUTION_LOW`, `MEDIA_RESOLUTION_MEDIUM`, `MEDIA_RESOLUTION_HIGH` oder `MEDIA_RESOLUTION_ULTRA_HIGH`. Google prüft den Wert.

candidates[].content.parts[].speechMetadata

object

Einstellungen pro Turn für die Text-to-Speech-Modelle. speaker benennt den konfigurierten Sprecher, der diesen Teil in einer Anfrage mit mehreren Sprechern liest. style beschreibt die Vortragsart, zum Beispiel “cheerful”. Beides zählt als Eingabe-Tokens.

candidates[].content.parts[].speechMetadata.speaker

string

candidates[].content.parts[].speechMetadata.style

string

candidates[].content.parts[].text

string

Ein Text-Prompt oder ein Code-Schnipsel.

candidates[].content.parts[].thought

boolean

Zeigt an, dass dieser Teil ein Denk- bzw. Schlussfolgerungsschritt des Modells ist.

candidates[].content.parts[].thoughtSignature

string

Eine undurchsichtige Signatur, die das Modell bei einem Teil zurückgibt. Bei einer Anfrage über mehrere Turns senden Sie die Teile jedes früheren Modell-Turns mit unveränderten Signaturen zurück. Eine Signatur kann mehrere Megabyte groß sein.

candidates[].content.parts[].toolCall

object

Ein Werkzeugaufruf, den das Modell ausgeführt hat, zurückgegeben in der Form, in der Google ihn sendet. Eine `SVG_LAYERING`-Bildaufgabe gibt ihr SVG in `toolCall.args.svg_code` zurück.

candidates[].content.parts[].toolResponse

object

Das Ergebnis eines früheren `toolCall`, das in einem späteren Turn so zurückgesendet wird, wie Google es definiert.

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

Die Modellversion, mit der die Antwort generiert wurde.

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

Eindeutige Kennung der Antwort.

usageMetadata

object

usageMetadata.cachedContentTokenCount

integer

Nur Ausgabe. Anzahl der Tokens im zwischengespeicherten Teil der Eingabe (der zwischengespeicherte Inhalt).

usageMetadata.candidatesTokenCount

integer

Anzahl der Tokens in der Antwort bzw. den Antworten.

usageMetadata.candidatesTokensDetails

object[]

Aufschlüsselung der Kandidaten-Tokens nach Modalität.

usageMetadata.candidatesTokensDetails[].modality

string

Art der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.candidatesTokensDetails[].tokenCount

integer

Anzahl der Tokens für die angegebene Modalität.

usageMetadata.promptTokenCount

integer

Anzahl der Tokens in der Anfrage. Wenn cachedContent gesetzt ist, entspricht dies weiterhin der gesamten effektiven Prompt-Größe, das heißt, die Anzahl der Tokens im zwischengespeicherten Inhalt ist enthalten.

usageMetadata.promptTokensDetails

object[]

Aufschlüsselung der Prompt-Tokens nach Modalität.

usageMetadata.promptTokensDetails[].modality

string

Art der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.promptTokensDetails[].tokenCount

integer

Anzahl der Tokens für die angegebene Modalität.

usageMetadata.thoughtsTokenCount

integer

Anzahl der Tokens in der Gedanken-Ausgabe.

usageMetadata.toolUsePromptTokenCount

integer

Anzahl der Tokens in den Prompts zur Werkzeugnutzung.

usageMetadata.toolUsePromptTokensDetails

object[]

Aufschlüsselung der Prompt-Tokens zur Werkzeugnutzung nach Modalität.

usageMetadata.toolUsePromptTokensDetails[].modality

string

Art der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.toolUsePromptTokensDetails[].tokenCount

integer

Anzahl der Tokens für die angegebene Modalität.

usageMetadata.totalTokenCount

integer

Gesamtzahl der Tokens (Prompt + Kandidaten).

usageMetadata.trafficType

string

Für die Anfrage verwendeter Traffic-Typ (z. B. PROVISIONED_THROUGHPUT).

## Beispiele

### Eingaben
    
    
    {
      "contents": [
        {
          "parts": [
            {
              "text": "A lighthouse on a cliff at dusk, watercolor."
            }
          ],
          "role": "user"
        }
      ],
      "generationConfig": {
        "imageConfig": {
          "aspectRatio": "16:9",
          "imageSize": "2K"
        },
        "responseModalities": [
          "IMAGE"
        ]
      }
    }
    

### Ausgaben
    
    
    {
      "candidates": [
        {
          "content": {
            "parts": [
              {
                "inlineData": {
                  "data": "PGJhc2U2ND4=",
                  "mimeType": "image/png"
                }
              }
            ],
            "role": "model"
          },
          "finishReason": "STOP"
        }
      ],
      "modelVersion": "gemini-nano-banana-pro-3",
      "responseId": "7c6b5a49-3827-1605-f4e3-d2c1b0a99887",
      "usageMetadata": {
        "candidatesTokenCount": 1290,
        "promptTokenCount": 11,
        "totalTokenCount": 1301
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/google/gemini-nano-banana-pro-3/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/google/gemini-nano-banana-pro-3/code)

[Gemini Nano Banana 2.1](https://docs.comfy.org/de/development/comfy-router/models/google/gemini-nano-banana-2-1/code)[Google Gemini](https://docs.comfy.org/de/development/comfy-router/models/google/gemini/code)
