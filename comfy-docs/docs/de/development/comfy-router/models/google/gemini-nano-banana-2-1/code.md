---
url: https://docs.comfy.org/de/development/comfy-router/models/google/gemini-nano-banana-2-1/code/
title: Gemini Nano Banana 2.1 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:06.174147+00:00
---

# Gemini Nano Banana 2.1 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/google/gemini-nano-banana-2-1/code/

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



Google

# Gemini Nano Banana 2.1 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie vertexai/gemini-nano-banana-2.1 über Comfy Router auf: Endpoint, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `vertexai/gemini-nano-banana-2.1`, bereitgestellt von Comfy Router von Google. **Eingabe:** Text, Bild, Video · **Ausgabe:** Bild + Text

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy-Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `vertexai/gemini-nano-banana-2.1` **Endpunkt:** `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abholen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    with Comfy() as client:
        result = client.models.run(
            "vertexai/gemini-nano-banana-2.1",
            {
                "contents": [
                    {
                        "parts": [
                            {
                                "text": "Describe a robot learning to paint, in two sentences.",
                            },
                        ],
                        "role": "user",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const { data } = await comfy.models.run("vertexai/gemini-nano-banana-2.1", {
      contents: [
        {
          parts: [
            {
              text: "Describe a robot learning to paint, in two sentences.",
            },
          ],
          role: "user",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"Describe a robot learning to paint, in two sentences.\"}],\"role\":\"user\"}]}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1/requests`. Router antwortet mit `201` und einer `request_id`, sobald die Ausführung angenommen wurde, und das Ergebnis wird abgeholt, sobald es bereit ist, und zwar aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erläutert Status, Abbruch und Abholung.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder Aufruf von submit() erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-nano-banana-2.1",
                {
                    "contents": [
                        {
                            "parts": [
                                {
                                    "text": "Describe a robot learning to paint, in two sentences.",
                                },
                            ],
                            "role": "user",
                        },
                    ],
                },
            )
            print("request_id:", handle.request_id)  # zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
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
    // Jeder Aufruf von submit() erzeugt einen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungsversuchen erneut.
    const handle = await comfy.models.submit("vertexai/gemini-nano-banana-2.1", {
      contents: [
        {
          parts: [
            {
              text: "Describe a robot learning to paint, in two sentences.",
            },
          ],
          role: "user",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // zusammen mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server genannte Retry-After-Zeit abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 sowie request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"parts\":[{\"text\":\"Describe a robot learning to paint, in two sentences.\"}],\"role\":\"user\"}]}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Bereitstellende Anbieter

Dieses Modell wird direkt von Comfy Router bereitgestellt, es sei denn, die Anfrage gibt einen anderen Anbieter an. Die unten aufgeführten Anbieter stellen es ebenfalls bereit, am selben Endpunkt und mit derselben Modell-ID, ausgewählt mit dem Query-Parameter `model_provider`.

  * **Comfy** (Standard): `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1`
  * **MiniMax** , als `minimax/minimax-nano-banana-2.1`: `POST https://api.comfy.org/v2/models/vertexai/gemini-nano-banana-2.1?model_provider=minimax`

`strict_mode` steht standardmäßig auf false, sodass Router den auf dieser Seite dokumentierten nativen Anfragetext in das eigene Schema des Anbieters übersetzt und die Antwort zurückübersetzt. Siehe [`model_provider`, `strict_mode` und `fallback_provider`](https://docs.comfy.org/de/development/comfy-router/reference#post-v2modelsprovidermodel) in der API-Referenz und [Bereitstellende Anbieter](https://docs.comfy.org/de/development/comfy-router/providers) für jedes auf diese Weise geroutete Modell.

## Schema

### Eingaben

contents

object[]

erforderlich

Der Inhalt der aktuellen Konversation mit dem Modell. Bei Einzelabfragen ist dies eine einzelne Instanz. Bei Mehrfachabfragen ist dies ein wiederholtes Feld, das den Gesprächsverlauf und die neueste Anfrage enthält.

contents[].parts

object[]

erforderlich

contents[].parts[].fileData

object

Daten auf URI-Basis.

contents[].parts[].fileData.fileUri

string

URI

contents[].parts[].fileData.mimeType

string

Der Medientyp der Datei, die in den Feldern data oder fileUri angegeben ist. Zulässige Werte sind die folgenden. Bei gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie unter den Audio- und Videoanforderungen von Gemini. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].inlineData

object

Inline-Daten als Rohbytes. Bei gemini-2.0-flash-lite und gemini-2.0-flash können Sie mit inlineData bis zu 3000 Bilder angeben.

contents[].parts[].inlineData.data

string (byte)

Die Base64-Kodierung des Bildes, PDFs oder Videos, das inline in den Prompt aufgenommen werden soll. Wenn Sie Medien inline einfügen, müssen Sie zusätzlich den Medientyp (mimeType) der Daten angeben. Größenlimit: 20MBFormat: `byte`

contents[].parts[].inlineData.mimeType

string

Der Medientyp der Datei, die in den Feldern data oder fileUri angegeben ist. Zulässige Werte sind die folgenden. Bei gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie unter den Audio- und Videoanforderungen von Gemini. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Wie das Modell das Video dieses Teils liest. Setzen Sie „AGENTIC“, damit das Modell entscheidet, welche Segmente es untersucht, statt einer Frame-Sammlung mit fester Rate. Lassen Sie das Feld weg, um die standardmäßige Frame-Sammlung mit fester Rate zu verwenden. Unterstützt auf gemini-3.7-flash und neueren Flash-Modellen.

contents[].parts[].text

string

Ein Text-Prompt oder Codeschnipsel.

contents[].parts[].thought

boolean

Gibt an, dass dieser Teil ein Denk-/Schlussfolgerungsschritt des Modells ist.

contents[].role

string

Mögliche Werte: `user`, `model`

generationConfig

object

Sampling-, Längen- und Ausgabeeinstellungen für die Generierung. Jedes Feld ist optional: Die unten stehenden Felder, die einen `default` angeben, verwenden diesen, wenn sie weggelassen werden; die übrigen greifen auf das Verhalten des Modells selbst zurück.

generationConfig.imageConfig

object

Konfiguration für die Bildgenerierung

generationConfig.imageConfig.aspectRatio

string

Seitenverhältnis für generierte Bilder

generationConfig.imageConfig.imageOutputOptions

object

Optional. Das Bildausgabeformat für generierte Bilder.

generationConfig.imageConfig.imageOutputOptions.compressionQuality

integer

Optional. Die Komprimierungsqualität des Ausgabebildes.

generationConfig.imageConfig.imageOutputOptions.mimeType

string

Optional. Das Bildformat, in dem die Ausgabe gespeichert werden soll, auf den Vertex-AI-Pfaden: Anfragen, die mit Comfys eigenen Zugangsdaten bedient werden, und BYOK-Anfragen, die mit einem GCP-Dienstkonto authentifiziert werden. Dort sind `image/png` und `image/jpeg` als Werte zulässig; die Groß-/Kleinschreibung wird nicht unterschieden, und der Wert wird vor dem Weiterleiten der Anfrage in Kleinbuchstaben normalisiert. Jeder andere Wert wird mit einem 400 abgelehnt, das dieses Feld benennt. Wird das Feld weggelassen, gilt `image/png` als Standard. Eine Ausnahme ist eine BYOK-Anfrage, die mit einem Google AI Studio API-Schlüssel authentifiziert wird: Dieses Upstream kennt diese Eigenschaft nicht und weist den gesamten Aufruf zurück, wenn sie vorhanden ist. Daher wird das Feld aus der Anfrage entfernt, statt berücksichtigt oder abgelehnt zu werden, und das Ausgabeformat ist das, was AI Studio wählt. Lesen Sie auf jedem Pfad den Medientyp aus dem Antwortteil, den Sie erhalten (`inlineData.mimeType` oder `fileData.mimeType`, wenn `uploadImagesToStorage` gesetzt ist), statt den von Ihnen gesendeten Wert anzunehmen.

generationConfig.imageConfig.imageSize

string

Optional. Legt die Größe der generierten Bilder fest. Unterstützte Werte sind 1K, 2K, 4K. Wird kein Wert angegeben, verwendet das Modell den Standardwert 1K.

generationConfig.maxOutputTokens

integer

Maximale Anzahl von Tokens, die in der Antwort generiert werden können. Ein Token entspricht etwa 4 Zeichen. 100 Tokens entsprechen ungefähr 60-80 Wörtern.Bereich: `16` bis `65536`

generationConfig.responseModalities

`TEXT`, `IMAGE`[]

generationConfig.seed

integer

Wenn der Seed auf einen bestimmten Wert festgelegt ist, bemüht sich das Modell, bei wiederholten Anfragen die gleiche Antwort zu liefern. Eine deterministische Ausgabe ist nicht garantiert. Auch eine Änderung des Modells oder der Parametereinstellungen, etwa der Temperatur, kann selbst bei gleichem Seed-Wert Abweichungen in der Antwort verursachen. Standardmäßig wird ein zufälliger Seed-Wert verwendet. Verfügbar für die folgenden Modelle:, gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.stopSequences

string[]

generationConfig.temperature

number

Standard:"1"

Die Temperatur wird für das Sampling während der Antwortgenerierung verwendet, das nach Anwendung von topP und topK erfolgt. Die Temperatur steuert den Grad der Zufälligkeit bei der Token-Auswahl. Niedrigere Temperaturen eignen sich für Prompts, die eine weniger offene oder kreative Antwort verlangen, während höhere Temperaturen zu vielfältigeren oder kreativeren Ergebnissen führen können. Eine Temperatur von 0 bedeutet, dass immer die Token mit der höchsten Wahrscheinlichkeit ausgewählt werden. In diesem Fall sind die Antworten auf einen bestimmten Prompt weitgehend deterministisch, eine geringe Variation ist jedoch weiterhin möglich. Wenn das Modell eine zu allgemeine oder zu kurze Antwort liefert oder eine Fallback-Antwort zurückgibt, erhöhen Sie die TemperaturBereich: `0` bis `2`Format: `float`

generationConfig.thinkingConfig

object

Optional. Konfiguration für Thinking-Funktionen. Thinking ist ein Prozess, bei dem das Modell eine komplexe Aufgabe in kleinere Schritte zerlegt, um eine Antwort in höherer Qualität zu erzeugen.

generationConfig.thinkingConfig.includeThoughts

boolean

Optional. Wenn true, nimmt das Modell seine Gedanken in die Antwort auf.

generationConfig.thinkingConfig.thinkingBudget

integer

Optional. Das Token-Budget für den Thinking-Prozess des Modells. Das Modell bemüht sich, innerhalb dieses Budgets zu bleiben.

generationConfig.thinkingConfig.thinkingLevel

string

Optional. Die Thinking-Stufe für das Modell.Mögliche Werte: `THINKING_LEVEL_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`, `MINIMAL`, `XHIGH`

generationConfig.topK

integer

Standard:"40"

Top-K ändert, wie das Modell Token für die Ausgabe auswählt. Ein Top-K von 1 bedeutet, dass das nächste ausgewählte Token das wahrscheinlichste im gesamten Vokabular des Modells ist. Ein Top-K von 3 bedeutet, dass das nächste Token mithilfe der Temperatur aus den 3 wahrscheinlichsten Token ausgewählt wird.Bereich: `1` bis `…`

generationConfig.topP

number

Standard:"0.95"

Wenn angegeben, wird Nucleus-Sampling verwendet. Top-P ändert, wie das Modell Token für die Ausgabe auswählt. Token werden vom wahrscheinlichsten (siehe top-K) bis zum unwahrscheinlichsten ausgewählt, bis die Summe ihrer Wahrscheinlichkeiten dem Top-P-Wert entspricht. Wenn beispielsweise die Token A, B und C eine Wahrscheinlichkeit von 0.3, 0.2 und 0.1 haben und der Top-P-Wert 0.5 ist, wählt das Modell mithilfe der Temperatur entweder A oder B als nächstes Token und schließt C als Kandidaten aus. Geben Sie einen niedrigeren Wert für weniger zufällige Antworten und einen höheren Wert für zufälligere Antworten an.Bereich: `0` bis `1`Format: `float`

safetySettings

object[]

Einstellungen pro Anfrage zum Blockieren unsicherer Inhalte. Werden auf GenerateContentResponse.candidates angewendet.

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

Anweisungen an das Modell, um es zu besserer Leistung zu lenken. Zum Beispiel „Antworte so knapp wie möglich“ oder „Verwende in deiner Antwort keine Fachbegriffe“. Die Textzeichenfolgen zählen zum Token-Limit. Das Feld role von systemInstruction wird ignoriert und beeinflusst die Leistung des Modells nicht. Hinweis: In parts sollte nur Text verwendet werden, und der Inhalt jedes Teils sollte in einem eigenen Absatz stehen.

systemInstruction.parts

object[]

erforderlich

Eine Liste geordneter Teile, die eine einzelne Nachricht bilden. Verschiedene Teile können unterschiedliche IANA-MIME-Typen haben. Zu Limits für die Eingänge, etwa die maximale Anzahl von Token oder die Anzahl der Bilder, siehe die Modellspezifikationen auf der Google-Modelle-Seite.

systemInstruction.parts[].text

string

Ein Text-Prompt oder ein Code-Schnipsel.

systemInstruction.role

string

Die Identität der Entität, die die Nachricht erstellt. Die folgenden Werte werden unterstützt: user: Dies zeigt an, dass die Nachricht von einer echten Person stammt, typischerweise eine benutzergenerierte Nachricht. model: Dies zeigt an, dass die Nachricht vom Modell generiert wird. Der Wert model wird verwendet, um bei mehrteiligen Konversationen Nachrichten des Modells in die Konversation einzufügen. Bei nicht mehrteiligen Konversationen kann dieses Feld leer bleiben oder nicht gesetzt werden.Mögliche Werte: `user`, `model`

tools

object[]

Ein Stück Code, das es dem System ermöglicht, mit externen Systemen zu interagieren, um eine Aktion oder eine Reihe von Aktionen außerhalb des Wissens und des Umfangs des Modells auszuführen. Siehe Function calling.

tools[].functionDeclarations

object[]

tools[].functionDeclarations[].description

string

tools[].functionDeclarations[].name

string

erforderlich

tools[].functionDeclarations[].parameters

object

JSON-Schema für die Parameter der Funktion

uploadImagesToStorage

boolean

Wenn wahr, werden generierte Bilder in den Cloud-Speicher hochgeladen und als signierte URLs anstelle von Inline-base64-Daten zurückgegeben. Die URLs laufen nach 24 Stunden ab.

videoMetadata

object

Für Videoeingaben der Start- und End-Offset des Videos im Duration-Format. Um beispielsweise einen 10-Sekunden-Clip ab 1:00 anzugeben, setzen Sie “startOffset”: { “seconds”: 60 } und “endOffset”: { “seconds”: 70 }. Die Metadaten sollten nur angegeben werden, solange die Videodaten in inlineData oder fileData übermittelt werden.

videoMetadata.endOffset

object

Stellt einen Dauer-Offset für Positionen auf der Video-Zeitleiste dar.

videoMetadata.endOffset.nanos

integer

Vorzeichenbehaftete Sekundenbruchteile in Nanosekunden-Auflösung. Negative Sekundenwerte mit Bruchteilen müssen dennoch nicht-negative Nanos-Werte haben.Bereich: `0` bis `999999999`

videoMetadata.endOffset.seconds

integer

Vorzeichenbehaftete Sekunden des Zeitraums. Muss von -315.576.000.000 bis +315.576.000.000 einschließlich liegen.Bereich: `-315576000000` bis `315576000000`

videoMetadata.startOffset

object

Stellt einen Dauer-Offset für Positionen auf der Video-Zeitleiste dar.

videoMetadata.startOffset.nanos

integer

Vorzeichenbehaftete Sekundenbruchteile in Nanosekunden-Auflösung. Negative Sekundenwerte mit Bruchteilen müssen dennoch nicht-negative Nanos-Werte haben.Bereich: `0` bis `999999999`

videoMetadata.startOffset.seconds

integer

Vorzeichenbehaftete Sekunden des Zeitraums. Muss von -315.576.000.000 bis +315.576.000.000 einschließlich liegen.Bereich: `-315576000000` bis `315576000000`

Generiert aus dem Schema, das der Router unter `GET /v2/models/vertexai/gemini-nano-banana-2.1/openapi.json` bereitstellt, also demselben Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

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

Der Medientyp der im Feld data oder fileUri angegebenen Datei. Zulässige Werte sind unter anderem die folgenden. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8.4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie unter den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].inlineData

object

Inline-Daten als Rohbytes. Für gemini-2.0-flash-lite und gemini-2.0-flash können Sie mit inlineData bis zu 3000 Bilder angeben.

candidates[].content.parts[].inlineData.data

string (byte)

Die Base64-Kodierung des Bilds, PDFs oder Videos, das inline in den Prompt eingefügt werden soll. Wenn Sie Medien inline einfügen, müssen Sie außerdem den Medientyp (mimeType) der Daten angeben. Größenlimit: 20MBFormat: `byte`

candidates[].content.parts[].inlineData.mimeType

string

Der Medientyp der im Feld data oder fileUri angegebenen Datei. Zulässige Werte sind unter anderem die folgenden. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8.4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie unter den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es kein Limit.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Wie das Modell das Video dieses Teils liest. Legen Sie „AGENTIC“ fest, damit das Modell entscheidet, welche Segmente untersucht werden, statt eines Frame-Samplings mit fester Rate. Lassen Sie den Wert weg, um das standardmäßige Sampling mit fester Rate zu verwenden. Wird auf gemini-3.7-flash und neueren Flash-Modellen unterstützt.

candidates[].content.parts[].text

string

Ein Text-Prompt oder ein Code-Snippet.

candidates[].content.parts[].thought

boolean

Gibt an, dass dieser Teil ein Denk- oder Reasoning-Schritt des Modells ist.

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

Eindeutige Kennung für die Antwort.

usageMetadata

object

usageMetadata.cachedContentTokenCount

integer

Nur Ausgabe. Anzahl der Tokens im zwischengespeicherten Teil der Eingabe (der zwischengespeicherte Inhalt).

usageMetadata.candidatesTokenCount

integer

Anzahl der Tokens in der/den Antwort(en).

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

Anzahl der Tokens in der Anfrage. Wenn cachedContent gesetzt ist, ist dies weiterhin die gesamte effektive Prompt-Größe, d. h. dies schließt die Anzahl der Tokens im zwischengespeicherten Inhalt ein.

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

Anzahl der Tokens in der Gedankenausgabe.

usageMetadata.toolUsePromptTokenCount

integer

Anzahl der Tokens in Prompts zur Werkzeugnutzung.

usageMetadata.toolUsePromptTokensDetails

object[]

Aufschlüsselung der Prompt-Tokens zur Werkzeugnutzung nach Modalität.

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

Für die Anfrage verwendeter Traffic-Typ (z. B. PROVISIONED_THROUGHPUT).

## Beispiele

### Eingaben
    
    
    {
      "contents": [
        {
          "parts": [
            {
              "text": "Describe a robot learning to paint, in two sentences."
            }
          ],
          "role": "user"
        }
      ]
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
      "modelVersion": "gemini-nano-banana-2.1",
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/google/gemini-nano-banana-2-1/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/google/gemini-nano-banana-2-1/code)

[Gemini 4 Neon](https://docs.comfy.org/de/development/comfy-router/models/google/gemini-4-neon/code)[Google Gemini](https://docs.comfy.org/de/development/comfy-router/models/google/gemini/code)
