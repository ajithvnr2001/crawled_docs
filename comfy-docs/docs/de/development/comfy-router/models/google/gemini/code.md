---
url: https://docs.comfy.org/de/development/comfy-router/models/google/gemini/code/
title: Google Gemini mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:06.890508+00:00
---

# Google Gemini mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/google/gemini/code/

## Auf dieser Seite

Nach oben

  * Schnellstart
  * Bevor Sie live gehen



Google

# Google Gemini mit Comfy Router verwenden

Seite kopierenSeite kopieren

vertexai/Gemini-Modelle über Comfy Router aufrufen: Endpoint, Aufbau der Anfrage und die von Router zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für Google Gemini. Google Gemini ist Googles Familie multimodaler Textmodelle: von schnellen Entwürfen bis zu tiefem Reasoning über die Flash- und Pro-Stufen.

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über rohes HTTP. Wählen Sie das Modell, das Sie aufrufen möchten. Alles Folgende, von den Snippets bis zu Schema und Beispielen, richtet sich nach dieser Wahl.

  * Gemini 3.1 Pro

  * Gemini 3.5 Flash

  * Gemini 2.5 Pro

  * Gemini 2.5 Flash




**Modell-ID:** `vertexai/gemini-3.1-pro-preview`**Endpunkt:** `POST https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "vertexai/gemini-3.1-pro-preview",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const result = await comfy.models.run<Result>("vertexai/gemini-3.1-pro-preview", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erklärt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-3.1-pro-preview",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
            print("request_id:", handle.request_id)  # with the model ID, all another process needs
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const handle = await comfy.models.submit<Result>("vertexai/gemini-3.1-pro-preview", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    console.log("requestId:", handle.requestId); // with the model ID, all another process needs
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.1-pro-preview/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

contents

object[]

erforderlich

Der Inhalt der aktuellen Konversation mit dem Modell. Bei Einzelabfragen ist dies ein einzelner Eintrag. Bei Mehrrunden-Abfragen ist dies ein wiederholtes Feld, das den Gesprächsverlauf und die letzte Anfrage enthält.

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

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässig sind die folgenden Werte. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie in den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es keine Begrenzung.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].inlineData

object

Inline-Daten als Rohbytes. Für gemini-2.0-flash-lite und gemini-2.0-flash können Sie über inlineData bis zu 3000 Bilder angeben.

contents[].parts[].inlineData.data

string (byte)

Die Base64-Kodierung des Bildes, PDF- oder Videomaterials, das inline in den Prompt aufgenommen werden soll. Bei Inline-Medien müssen Sie zusätzlich den Medientyp (mimeType) der Daten angeben. Größenlimit: 20MBFormat: `byte`

contents[].parts[].inlineData.mimeType

string

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässig sind die folgenden Werte. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie in den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es keine Begrenzung.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Wie das Modell das Video in diesem Teil liest. Setzen Sie “AGENTIC”, damit das Modell selbst entscheidet, welche Segmente es prüft, statt einer Frame-Abtastung mit fester Rate. Ohne Angabe gilt die standardmäßige Abtastung mit fester Rate. Unterstützt auf gemini-3.7-flash und neueren Flash-Modellen.

contents[].parts[].text

string

Ein Text-Prompt oder ein Code-Ausschnitt.

contents[].parts[].thought

boolean

Zeigt an, dass dieser Teil ein Denk- bzw. Reasoning-Schritt des Modells ist.

contents[].role

string

Mögliche Werte: `user`, `model`

generationConfig

object

Einstellungen für Sampling, Länge und Ausgabe der Generierung. Alle Felder sind optional: Die unten aufgeführten Felder mit einem `default` wenden ihn beim Weglassen an, alle übrigen folgen dem Verhalten des Modells selbst.

generationConfig.imageConfig

object

Konfiguration für die Bildgenerierung

generationConfig.imageConfig.aspectRatio

string

Seitenverhältnis für generierte Bilder

generationConfig.imageConfig.imageOutputOptions

object

Optional. Das Ausgabeformat für generierte Bilder.

generationConfig.imageConfig.imageOutputOptions.compressionQuality

integer

Optional. Die Kompressionsqualität des Ausgabebildes.

generationConfig.imageConfig.imageOutputOptions.mimeType

string

Optional. Das Bildformat, in dem die Ausgabe gespeichert werden soll, auf den Vertex-AI-Pfaden: Anfragen, die mit Comfys eigenen Zugangsdaten bedient werden, und BYOK-Anfragen, die mit einem GCP-Servicekonto authentifiziert sind. Zulässig sind dort `image/png` und `image/jpeg`, ohne Beachtung der Groß- und Kleinschreibung und vor dem Weiterleiten der Anfrage in Kleinbuchstaben normalisiert; jeder andere Wert wird mit einem 400 abgelehnt, das dieses Feld nennt. Ohne Angabe gilt `image/png`. Ausnahme ist eine BYOK-Anfrage, die mit einem Google-AI-Studio-API-Schlüssel authentifiziert ist: Dieser Upstream kennt keine solche Eigenschaft und weist den gesamten Aufruf zurück, wenn sie vorhanden ist, deshalb wird das Feld aus der Anfrage entfernt, statt übernommen oder abgelehnt zu werden, und das Ausgabeformat ist das, was AI Studio wählt. Lesen Sie auf jedem Pfad den Medientyp aus dem Antwortteil, den Sie erhalten (`inlineData.mimeType` oder `fileData.mimeType`, wenn `uploadImagesToStorage` gesetzt ist), statt den gesendeten Wert anzunehmen.

generationConfig.imageConfig.imageSize

string

Optional. Gibt die Größe der generierten Bilder an. Unterstützte Werte sind 1K, 2K, 4K. Ohne Angabe verwendet das Modell den Standardwert 1K.

generationConfig.maxOutputTokens

integer

Maximale Anzahl der Token, die in der Antwort generiert werden können. Ein Token entspricht etwa 4 Zeichen. 100 Token entsprechen ungefähr 60 bis 80 Wörtern.Bereich: `16` bis `65536`

generationConfig.responseModalities

`TEXT`, `IMAGE`[]

generationConfig.seed

integer

Wenn seed auf einen bestimmten Wert gesetzt wird, bemüht sich das Modell um dieselbe Antwort bei wiederholten Anfragen. Eine deterministische Ausgabe ist nicht garantiert. Auch eine Änderung des Modells oder der Parametereinstellungen, etwa der Temperature, kann die Antwort variieren lassen, selbst wenn derselbe seed-Wert verwendet wird. Standardmäßig wird ein zufälliger seed-Wert verwendet. Verfügbar für die folgenden Modelle:, gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.stopSequences

string[]

generationConfig.temperature

number

Standard:"1"

Die Temperature wird beim Sampling während der Antwortgenerierung verwendet, also dann, wenn topP und topK angewendet werden. Sie steuert den Grad der Zufälligkeit bei der Token-Auswahl. Niedrigere Temperaturen eignen sich für Prompts, die eine weniger offene oder kreative Antwort verlangen, höhere Temperaturen können zu vielfältigeren oder kreativeren Ergebnissen führen. Eine Temperature von 0 bedeutet, dass immer die Token mit der höchsten Wahrscheinlichkeit ausgewählt werden. In diesem Fall sind die Antworten auf einen bestimmten Prompt weitgehend deterministisch, eine geringe Variation ist aber weiterhin möglich. Wenn das Modell zu generisch oder zu kurz antwortet oder eine Ausweichantwort liefert, versuchen Sie, die Temperature zu erhöhenBereich: `0` bis `2`Format: `float`

generationConfig.thinkingConfig

object

Optional. Konfiguration für Thinking-Funktionen. Thinking ist ein Prozess, bei dem das Modell eine komplexe Aufgabe in kleinere Schritte zerlegt, um eine Antwort mit höherer Qualität zu erzeugen.

generationConfig.thinkingConfig.includeThoughts

boolean

Optional. Bei true nimmt das Modell seine Gedanken in die Antwort auf.

generationConfig.thinkingConfig.thinkingBudget

integer

Optional. Das Token-Budget für den Thinking-Prozess des Modells. Das Modell bemüht sich, innerhalb dieses Budgets zu bleiben.

generationConfig.thinkingConfig.thinkingLevel

string

Optional. Die Thinking-Stufe des Modells.Mögliche Werte: `THINKING_LEVEL_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`, `MINIMAL`, `XHIGH`

generationConfig.topK

integer

Standard:"40"

Top-K ändert, wie das Modell Token für die Ausgabe auswählt. Ein Top-K von 1 bedeutet, dass das nächste ausgewählte Token das wahrscheinlichste im gesamten Vokabular des Modells ist. Ein Top-K von 3 bedeutet, dass das nächste Token anhand der Temperature unter den 3 wahrscheinlichsten Token ausgewählt wird.Bereich: `1` bis `…`

generationConfig.topP

number

Standard:"0.95"

Wenn angegeben, wird Nucleus-Sampling verwendet. Top-P ändert, wie das Modell Token für die Ausgabe auswählt. Token werden vom wahrscheinlichsten (siehe top-K) bis zum unwahrscheinlichsten ausgewählt, bis die Summe ihrer Wahrscheinlichkeiten dem Top-P-Wert entspricht. Haben etwa die Token A, B und C eine Wahrscheinlichkeit von 0.3, 0.2 und 0.1 und der Top-P-Wert ist 0.5, wählt das Modell anhand der Temperature entweder A oder B als nächstes Token und schließt C als Kandidat aus. Geben Sie einen niedrigeren Wert für weniger zufällige Antworten und einen höheren Wert für zufälligere Antworten an.Bereich: `0` bis `1`Format: `float`

safetySettings

object[]

Einstellungen pro Anfrage zum Blockieren unsicherer Inhalte. Durchgesetzt auf GenerateContentResponse.candidates.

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

Anweisungen für das Modell, um es zu besserer Leistung zu lenken. Zum Beispiel “Antworten Sie so knapp wie möglich” oder “Verwenden Sie in Ihrer Antwort keine Fachbegriffe”. Die Textzeichenfolgen zählen zum Token-Limit. Das Feld role von systemInstruction wird ignoriert und beeinflusst die Leistung des Modells nicht. Hinweis: In parts sollte nur Text verwendet werden, und der Inhalt jedes Teils sollte in einem eigenen Absatz stehen.

systemInstruction.parts

object[]

erforderlich

Eine geordnete Liste von Teilen, die eine einzelne Nachricht bilden. Verschiedene Teile können unterschiedliche IANA-MIME-Typen haben. Zu Grenzen der Eingaben, etwa der maximalen Anzahl an Token oder Bildern, siehe die Modellspezifikationen auf der Google-Modelle-Seite.

systemInstruction.parts[].text

string

Ein Text-Prompt oder ein Code-Ausschnitt.

systemInstruction.role

string

Die Identität der Entität, die die Nachricht erzeugt. Unterstützt werden die folgenden Werte: user: Dies zeigt an, dass die Nachricht von einer realen Person stammt, typischerweise eine benutzergenerierte Nachricht. model: Dies zeigt an, dass die Nachricht vom Modell erzeugt wurde. Der Wert model wird verwendet, um in Mehrrunden-Konversationen Nachrichten des Modells in die Konversation einzufügen. Bei Konversationen ohne mehrere Runden kann dieses Feld leer bleiben oder nicht gesetzt werden.Mögliche Werte: `user`, `model`

tools

object[]

Ein Code-Element, mit dem das System mit externen Systemen interagieren kann, um eine Aktion oder eine Reihe von Aktionen außerhalb von Wissen und Umfang des Modells auszuführen. Siehe Function calling.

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

Bei true werden generierte Bilder in den Cloud-Speicher hochgeladen und als signierte URLs statt als Inline-Base64-Daten zurückgegeben. Die URLs laufen nach 24 Stunden ab.

videoMetadata

object

Für Videoeingaben der Start- und End-Offset des Videos im Duration-Format. Um etwa einen 10-Sekunden-Clip ab 1:00 anzugeben, setzen Sie “startOffset”: { “seconds”: 60 } und “endOffset”: { “seconds”: 70 }. Die Metadaten sollten nur angegeben werden, solange die Videodaten in inlineData oder fileData vorliegen.

videoMetadata.endOffset

object

Stellt einen Dauer-Offset für Positionen auf der Video-Zeitleiste dar.

videoMetadata.endOffset.nanos

integer

Signierte Sekundenbruchteile mit Nanosekunden-Auflösung. Negative Sekundenwerte mit Bruchteilen müssen dennoch nicht-negative Nanowerte haben.Bereich: `0` bis `999999999`

videoMetadata.endOffset.seconds

integer

Signierte Sekunden der Zeitdauer. Muss von -315.576.000.000 bis +315.576.000.000 reichen, einschließlich.Bereich: `-315576000000` bis `315576000000`

videoMetadata.startOffset

object

Stellt einen Dauer-Offset für Positionen auf der Video-Zeitleiste dar.

videoMetadata.startOffset.nanos

integer

Signierte Sekundenbruchteile mit Nanosekunden-Auflösung. Negative Sekundenwerte mit Bruchteilen müssen dennoch nicht-negative Nanowerte haben.Bereich: `0` bis `999999999`

videoMetadata.startOffset.seconds

integer

Signierte Sekunden der Zeitdauer. Muss von -315.576.000.000 bis +315.576.000.000 reichen, einschließlich.Bereich: `-315576000000` bis `315576000000`

Generiert aus dem Schema, das Router unter `GET /v2/models/vertexai/gemini-3.1-pro-preview/openapi.json` bereitstellt: dasselbe Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Output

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

Der Inhalt der aktuellen Konversation mit dem Modell. Bei Einzelabfragen ist dies ein einzelner Eintrag. Bei Mehrrunden-Abfragen ist dies ein wiederholtes Feld, das den Gesprächsverlauf und die letzte Anfrage enthält.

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

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässig sind die folgenden Werte. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie in den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es keine Begrenzung.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].inlineData

object

Inline-Daten als Rohbytes. Für gemini-2.0-flash-lite und gemini-2.0-flash können Sie über inlineData bis zu 3000 Bilder angeben.

candidates[].content.parts[].inlineData.data

string (byte)

Die Base64-Kodierung des Bildes, PDF- oder Videomaterials, das inline in den Prompt aufgenommen werden soll. Bei Inline-Medien müssen Sie zusätzlich den Medientyp (mimeType) der Daten angeben. Größenlimit: 20MBFormat: `byte`

candidates[].content.parts[].inlineData.mimeType

string

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässig sind die folgenden Werte. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie in den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es keine Begrenzung.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Wie das Modell das Video in diesem Teil liest. Setzen Sie “AGENTIC”, damit das Modell selbst entscheidet, welche Segmente es prüft, statt einer Frame-Abtastung mit fester Rate. Ohne Angabe gilt die standardmäßige Abtastung mit fester Rate. Unterstützt auf gemini-3.7-flash und neueren Flash-Modellen.

candidates[].content.parts[].text

string

Ein Text-Prompt oder ein Code-Ausschnitt.

candidates[].content.parts[].thought

boolean

Zeigt an, dass dieser Teil ein Denk- bzw. Reasoning-Schritt des Modells ist.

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

Die Wahrscheinlichkeit, dass der Inhalt die angegebene Sicherheitskategorie verletztMögliche Werte: `NEGLIGIBLE`, `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`

createTime

string

Zeitstempel der Erstellung der Antwort.

modelVersion

string

Die zur Erzeugung der Antwort verwendete Modellversion.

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

Die Wahrscheinlichkeit, dass der Inhalt die angegebene Sicherheitskategorie verletztMögliche Werte: `NEGLIGIBLE`, `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`

responseId

string

Eindeutige Kennung der Antwort.

usageMetadata

object

usageMetadata.cachedContentTokenCount

integer

Nur Ausgabe. Anzahl der Token im zwischengespeicherten Teil der Eingabe (der Cache-Inhalt).

usageMetadata.candidatesTokenCount

integer

Anzahl der Token in der bzw. den Antworten.

usageMetadata.candidatesTokensDetails

object[]

Aufschlüsselung der Kandidaten-Token nach Modalität.

usageMetadata.candidatesTokensDetails[].modality

string

Typ der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.candidatesTokensDetails[].tokenCount

integer

Anzahl der Token für die angegebene Modalität.

usageMetadata.promptTokenCount

integer

Anzahl der Token in der Anfrage. Wenn cachedContent gesetzt ist, ist dies weiterhin die gesamte effektive Prompt-Größe, enthält also die Token des zwischengespeicherten Inhalts.

usageMetadata.promptTokensDetails

object[]

Aufschlüsselung der Prompt-Token nach Modalität.

usageMetadata.promptTokensDetails[].modality

string

Typ der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.promptTokensDetails[].tokenCount

integer

Anzahl der Token für die angegebene Modalität.

usageMetadata.thoughtsTokenCount

integer

Anzahl der Token in der Thinking-Ausgabe.

usageMetadata.toolUsePromptTokenCount

integer

Anzahl der Token in Tool-Nutzungs-Prompts.

usageMetadata.toolUsePromptTokensDetails

object[]

Aufschlüsselung der Tool-Nutzungs-Prompt-Token nach Modalität.

usageMetadata.toolUsePromptTokensDetails[].modality

string

Typ der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.toolUsePromptTokensDetails[].tokenCount

integer

Anzahl der Token für die angegebene Modalität.

usageMetadata.totalTokenCount

integer

Gesamtzahl der Token (Prompt + Kandidaten).

usageMetadata.trafficType

string

Für die Anfrage verwendeter Traffic-Typ (z. B. PROVISIONED_THROUGHPUT).

## Examples

### Input
    
    
    {
      "contents": [
        {
          "role": "user",
          "parts": [
            {
              "text": "Describe a single red maple leaf on a white background in one sentence."
            }
          ]
        }
      ],
      "generationConfig": {
        "temperature": 0.7,
        "maxOutputTokens": 256
      }
    }
    

### Output
    
    
    {
      "candidates": [
        {
          "content": {
            "role": "model",
            "parts": [
              {
                "text": "A single red maple leaf rests on a plain white background, its edges sharp and its color deep."
              }
            ]
          },
          "finishReason": "STOP"
        }
      ],
      "usageMetadata": {
        "promptTokenCount": 18,
        "candidatesTokenCount": 24
      }
    }
    

**Modell-ID:** `vertexai/gemini-3.5-flash`**Endpunkt:** `POST https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "vertexai/gemini-3.5-flash",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const result = await comfy.models.run<Result>("vertexai/gemini-3.5-flash", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erklärt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-3.5-flash",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
            print("request_id:", handle.request_id)  # with the model ID, all another process needs
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const handle = await comfy.models.submit<Result>("vertexai/gemini-3.5-flash", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    console.log("requestId:", handle.requestId); // with the model ID, all another process needs
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/vertexai/gemini-3.5-flash/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

contents

object[]

erforderlich

Der Inhalt der aktuellen Konversation mit dem Modell. Bei Einzelabfragen ist dies ein einzelner Eintrag. Bei Mehrrunden-Abfragen ist dies ein wiederholtes Feld, das den Gesprächsverlauf und die letzte Anfrage enthält.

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

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässig sind die folgenden Werte. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie in den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es keine Begrenzung.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].inlineData

object

Inline-Daten als Rohbytes. Für gemini-2.0-flash-lite und gemini-2.0-flash können Sie über inlineData bis zu 3000 Bilder angeben.

contents[].parts[].inlineData.data

string (byte)

Die Base64-Kodierung des Bildes, PDF- oder Videomaterials, das inline in den Prompt aufgenommen werden soll. Bei Inline-Medien müssen Sie zusätzlich den Medientyp (mimeType) der Daten angeben. Größenlimit: 20MBFormat: `byte`

contents[].parts[].inlineData.mimeType

string

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässig sind die folgenden Werte. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie in den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es keine Begrenzung.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

contents[].parts[].mediaProcessing

string

Wie das Modell das Video in diesem Teil liest. Setzen Sie “AGENTIC”, damit das Modell selbst entscheidet, welche Segmente es prüft, statt einer Frame-Abtastung mit fester Rate. Ohne Angabe gilt die standardmäßige Abtastung mit fester Rate. Unterstützt auf gemini-3.7-flash und neueren Flash-Modellen.

contents[].parts[].text

string

Ein Text-Prompt oder ein Code-Ausschnitt.

contents[].parts[].thought

boolean

Zeigt an, dass dieser Teil ein Denk- bzw. Reasoning-Schritt des Modells ist.

contents[].role

string

Mögliche Werte: `user`, `model`

generationConfig

object

Einstellungen für Sampling, Länge und Ausgabe der Generierung. Alle Felder sind optional: Die unten aufgeführten Felder mit einem `default` wenden ihn beim Weglassen an, alle übrigen folgen dem Verhalten des Modells selbst.

generationConfig.imageConfig

object

Konfiguration für die Bildgenerierung

generationConfig.imageConfig.aspectRatio

string

Seitenverhältnis für generierte Bilder

generationConfig.imageConfig.imageOutputOptions

object

Optional. Das Ausgabeformat für generierte Bilder.

generationConfig.imageConfig.imageOutputOptions.compressionQuality

integer

Optional. Die Kompressionsqualität des Ausgabebildes.

generationConfig.imageConfig.imageOutputOptions.mimeType

string

Optional. Das Bildformat, in dem die Ausgabe gespeichert werden soll, auf den Vertex-AI-Pfaden: Anfragen, die mit Comfys eigenen Zugangsdaten bedient werden, und BYOK-Anfragen, die mit einem GCP-Servicekonto authentifiziert sind. Zulässig sind dort `image/png` und `image/jpeg`, ohne Beachtung der Groß- und Kleinschreibung und vor dem Weiterleiten der Anfrage in Kleinbuchstaben normalisiert; jeder andere Wert wird mit einem 400 abgelehnt, das dieses Feld nennt. Ohne Angabe gilt `image/png`. Ausnahme ist eine BYOK-Anfrage, die mit einem Google-AI-Studio-API-Schlüssel authentifiziert ist: Dieser Upstream kennt keine solche Eigenschaft und weist den gesamten Aufruf zurück, wenn sie vorhanden ist, deshalb wird das Feld aus der Anfrage entfernt, statt übernommen oder abgelehnt zu werden, und das Ausgabeformat ist das, was AI Studio wählt. Lesen Sie auf jedem Pfad den Medientyp aus dem Antwortteil, den Sie erhalten (`inlineData.mimeType` oder `fileData.mimeType`, wenn `uploadImagesToStorage` gesetzt ist), statt den gesendeten Wert anzunehmen.

generationConfig.imageConfig.imageSize

string

Optional. Gibt die Größe der generierten Bilder an. Unterstützte Werte sind 1K, 2K, 4K. Ohne Angabe verwendet das Modell den Standardwert 1K.

generationConfig.maxOutputTokens

integer

Maximale Anzahl der Token, die in der Antwort generiert werden können. Ein Token entspricht etwa 4 Zeichen. 100 Token entsprechen ungefähr 60 bis 80 Wörtern.Bereich: `16` bis `65536`

generationConfig.responseModalities

`TEXT`, `IMAGE`[]

generationConfig.seed

integer

Wenn seed auf einen bestimmten Wert gesetzt wird, bemüht sich das Modell um dieselbe Antwort bei wiederholten Anfragen. Eine deterministische Ausgabe ist nicht garantiert. Auch eine Änderung des Modells oder der Parametereinstellungen, etwa der Temperature, kann die Antwort variieren lassen, selbst wenn derselbe seed-Wert verwendet wird. Standardmäßig wird ein zufälliger seed-Wert verwendet. Verfügbar für die folgenden Modelle:, gemini-2.5-flash, gemini-2.5-pro, gemini-2.5-flash-preview-04-1, gemini-2.5-pro-preview-05-0, gemini-2.0-flash-lite-00, gemini-2.0-flash-001

generationConfig.stopSequences

string[]

generationConfig.temperature

number

Standard:"1"

Die Temperature wird beim Sampling während der Antwortgenerierung verwendet, also dann, wenn topP und topK angewendet werden. Sie steuert den Grad der Zufälligkeit bei der Token-Auswahl. Niedrigere Temperaturen eignen sich für Prompts, die eine weniger offene oder kreative Antwort verlangen, höhere Temperaturen können zu vielfältigeren oder kreativeren Ergebnissen führen. Eine Temperature von 0 bedeutet, dass immer die Token mit der höchsten Wahrscheinlichkeit ausgewählt werden. In diesem Fall sind die Antworten auf einen bestimmten Prompt weitgehend deterministisch, eine geringe Variation ist aber weiterhin möglich. Wenn das Modell zu generisch oder zu kurz antwortet oder eine Ausweichantwort liefert, versuchen Sie, die Temperature zu erhöhenBereich: `0` bis `2`Format: `float`

generationConfig.thinkingConfig

object

Optional. Konfiguration für Thinking-Funktionen. Thinking ist ein Prozess, bei dem das Modell eine komplexe Aufgabe in kleinere Schritte zerlegt, um eine Antwort mit höherer Qualität zu erzeugen.

generationConfig.thinkingConfig.includeThoughts

boolean

Optional. Bei true nimmt das Modell seine Gedanken in die Antwort auf.

generationConfig.thinkingConfig.thinkingBudget

integer

Optional. Das Token-Budget für den Thinking-Prozess des Modells. Das Modell bemüht sich, innerhalb dieses Budgets zu bleiben.

generationConfig.thinkingConfig.thinkingLevel

string

Optional. Die Thinking-Stufe des Modells.Mögliche Werte: `THINKING_LEVEL_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`, `MINIMAL`, `XHIGH`

generationConfig.topK

integer

Standard:"40"

Top-K ändert, wie das Modell Token für die Ausgabe auswählt. Ein Top-K von 1 bedeutet, dass das nächste ausgewählte Token das wahrscheinlichste im gesamten Vokabular des Modells ist. Ein Top-K von 3 bedeutet, dass das nächste Token anhand der Temperature unter den 3 wahrscheinlichsten Token ausgewählt wird.Bereich: `1` bis `…`

generationConfig.topP

number

Standard:"0.95"

Wenn angegeben, wird Nucleus-Sampling verwendet. Top-P ändert, wie das Modell Token für die Ausgabe auswählt. Token werden vom wahrscheinlichsten (siehe top-K) bis zum unwahrscheinlichsten ausgewählt, bis die Summe ihrer Wahrscheinlichkeiten dem Top-P-Wert entspricht. Haben etwa die Token A, B und C eine Wahrscheinlichkeit von 0.3, 0.2 und 0.1 und der Top-P-Wert ist 0.5, wählt das Modell anhand der Temperature entweder A oder B als nächstes Token und schließt C als Kandidat aus. Geben Sie einen niedrigeren Wert für weniger zufällige Antworten und einen höheren Wert für zufälligere Antworten an.Bereich: `0` bis `1`Format: `float`

safetySettings

object[]

Einstellungen pro Anfrage zum Blockieren unsicherer Inhalte. Durchgesetzt auf GenerateContentResponse.candidates.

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

Anweisungen für das Modell, um es zu besserer Leistung zu lenken. Zum Beispiel “Antworten Sie so knapp wie möglich” oder “Verwenden Sie in Ihrer Antwort keine Fachbegriffe”. Die Textzeichenfolgen zählen zum Token-Limit. Das Feld role von systemInstruction wird ignoriert und beeinflusst die Leistung des Modells nicht. Hinweis: In parts sollte nur Text verwendet werden, und der Inhalt jedes Teils sollte in einem eigenen Absatz stehen.

systemInstruction.parts

object[]

erforderlich

Eine geordnete Liste von Teilen, die eine einzelne Nachricht bilden. Verschiedene Teile können unterschiedliche IANA-MIME-Typen haben. Zu Grenzen der Eingaben, etwa der maximalen Anzahl an Token oder Bildern, siehe die Modellspezifikationen auf der Google-Modelle-Seite.

systemInstruction.parts[].text

string

Ein Text-Prompt oder ein Code-Ausschnitt.

systemInstruction.role

string

Die Identität der Entität, die die Nachricht erzeugt. Unterstützt werden die folgenden Werte: user: Dies zeigt an, dass die Nachricht von einer realen Person stammt, typischerweise eine benutzergenerierte Nachricht. model: Dies zeigt an, dass die Nachricht vom Modell erzeugt wurde. Der Wert model wird verwendet, um in Mehrrunden-Konversationen Nachrichten des Modells in die Konversation einzufügen. Bei Konversationen ohne mehrere Runden kann dieses Feld leer bleiben oder nicht gesetzt werden.Mögliche Werte: `user`, `model`

tools

object[]

Ein Code-Element, mit dem das System mit externen Systemen interagieren kann, um eine Aktion oder eine Reihe von Aktionen außerhalb von Wissen und Umfang des Modells auszuführen. Siehe Function calling.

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

Bei true werden generierte Bilder in den Cloud-Speicher hochgeladen und als signierte URLs statt als Inline-Base64-Daten zurückgegeben. Die URLs laufen nach 24 Stunden ab.

videoMetadata

object

Für Videoeingaben der Start- und End-Offset des Videos im Duration-Format. Um etwa einen 10-Sekunden-Clip ab 1:00 anzugeben, setzen Sie “startOffset”: { “seconds”: 60 } und “endOffset”: { “seconds”: 70 }. Die Metadaten sollten nur angegeben werden, solange die Videodaten in inlineData oder fileData vorliegen.

videoMetadata.endOffset

object

Stellt einen Dauer-Offset für Positionen auf der Video-Zeitleiste dar.

videoMetadata.endOffset.nanos

integer

Signierte Sekundenbruchteile mit Nanosekunden-Auflösung. Negative Sekundenwerte mit Bruchteilen müssen dennoch nicht-negative Nanowerte haben.Bereich: `0` bis `999999999`

videoMetadata.endOffset.seconds

integer

Signierte Sekunden der Zeitdauer. Muss von -315.576.000.000 bis +315.576.000.000 reichen, einschließlich.Bereich: `-315576000000` bis `315576000000`

videoMetadata.startOffset

object

Stellt einen Dauer-Offset für Positionen auf der Video-Zeitleiste dar.

videoMetadata.startOffset.nanos

integer

Signierte Sekundenbruchteile mit Nanosekunden-Auflösung. Negative Sekundenwerte mit Bruchteilen müssen dennoch nicht-negative Nanowerte haben.Bereich: `0` bis `999999999`

videoMetadata.startOffset.seconds

integer

Signierte Sekunden der Zeitdauer. Muss von -315.576.000.000 bis +315.576.000.000 reichen, einschließlich.Bereich: `-315576000000` bis `315576000000`

Generiert aus dem Schema, das Router unter `GET /v2/models/vertexai/gemini-3.5-flash/openapi.json` bereitstellt: dasselbe Dokument, gegen das er einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Output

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

Der Inhalt der aktuellen Konversation mit dem Modell. Bei Einzelabfragen ist dies ein einzelner Eintrag. Bei Mehrrunden-Abfragen ist dies ein wiederholtes Feld, das den Gesprächsverlauf und die letzte Anfrage enthält.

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

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässig sind die folgenden Werte. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie in den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es keine Begrenzung.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].inlineData

object

Inline-Daten als Rohbytes. Für gemini-2.0-flash-lite und gemini-2.0-flash können Sie über inlineData bis zu 3000 Bilder angeben.

candidates[].content.parts[].inlineData.data

string (byte)

Die Base64-Kodierung des Bildes, PDF- oder Videomaterials, das inline in den Prompt aufgenommen werden soll. Bei Inline-Medien müssen Sie zusätzlich den Medientyp (mimeType) der Daten angeben. Größenlimit: 20MBFormat: `byte`

candidates[].content.parts[].inlineData.mimeType

string

Der Medientyp der in den Feldern data oder fileUri angegebenen Datei. Zulässig sind die folgenden Werte. Für gemini-2.0-flash-lite und gemini-2.0-flash beträgt die maximale Länge einer Audiodatei 8,4 Stunden und die maximale Länge einer Videodatei (ohne Audio) eine Stunde. Weitere Informationen finden Sie in den Gemini-Anforderungen für Audio und Video. Textdateien müssen UTF-8-kodiert sein. Der Inhalt der Textdatei zählt zum Token-Limit. Für die Bildauflösung gibt es keine Begrenzung.Mögliche Werte: `application/pdf`, `audio/mpeg`, `audio/mp3`, `audio/wav`, `image/png`, `image/jpeg`, `image/webp`, `text/plain`, `video/mov`, `video/mpeg`, `video/mp4`, `video/mpg`, `video/avi`, `video/wmv`, `video/mpegps`, `video/flv`, `image/heic`, `image/heif`, `audio/flac`, `video/webm`

candidates[].content.parts[].mediaProcessing

string

Wie das Modell das Video in diesem Teil liest. Setzen Sie “AGENTIC”, damit das Modell selbst entscheidet, welche Segmente es prüft, statt einer Frame-Abtastung mit fester Rate. Ohne Angabe gilt die standardmäßige Abtastung mit fester Rate. Unterstützt auf gemini-3.7-flash und neueren Flash-Modellen.

candidates[].content.parts[].text

string

Ein Text-Prompt oder ein Code-Ausschnitt.

candidates[].content.parts[].thought

boolean

Zeigt an, dass dieser Teil ein Denk- bzw. Reasoning-Schritt des Modells ist.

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

Die Wahrscheinlichkeit, dass der Inhalt die angegebene Sicherheitskategorie verletztMögliche Werte: `NEGLIGIBLE`, `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`

createTime

string

Zeitstempel der Erstellung der Antwort.

modelVersion

string

Die zur Erzeugung der Antwort verwendete Modellversion.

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

Die Wahrscheinlichkeit, dass der Inhalt die angegebene Sicherheitskategorie verletztMögliche Werte: `NEGLIGIBLE`, `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`

responseId

string

Eindeutige Kennung der Antwort.

usageMetadata

object

usageMetadata.cachedContentTokenCount

integer

Nur Ausgabe. Anzahl der Token im zwischengespeicherten Teil der Eingabe (der Cache-Inhalt).

usageMetadata.candidatesTokenCount

integer

Anzahl der Token in der bzw. den Antworten.

usageMetadata.candidatesTokensDetails

object[]

Aufschlüsselung der Kandidaten-Token nach Modalität.

usageMetadata.candidatesTokensDetails[].modality

string

Typ der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.candidatesTokensDetails[].tokenCount

integer

Anzahl der Token für die angegebene Modalität.

usageMetadata.promptTokenCount

integer

Anzahl der Token in der Anfrage. Wenn cachedContent gesetzt ist, ist dies weiterhin die gesamte effektive Prompt-Größe, enthält also die Token des zwischengespeicherten Inhalts.

usageMetadata.promptTokensDetails

object[]

Aufschlüsselung der Prompt-Token nach Modalität.

usageMetadata.promptTokensDetails[].modality

string

Typ der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.promptTokensDetails[].tokenCount

integer

Anzahl der Token für die angegebene Modalität.

usageMetadata.thoughtsTokenCount

integer

Anzahl der Token in der Thinking-Ausgabe.

usageMetadata.toolUsePromptTokenCount

integer

Anzahl der Token in Tool-Nutzungs-Prompts.

usageMetadata.toolUsePromptTokensDetails

object[]

Aufschlüsselung der Tool-Nutzungs-Prompt-Token nach Modalität.

usageMetadata.toolUsePromptTokensDetails[].modality

string

Typ der Modalität des Eingabe- oder Ausgabeinhalts.Mögliche Werte: `MODALITY_UNSPECIFIED`, `TEXT`, `IMAGE`, `VIDEO`, `AUDIO`, `DOCUMENT`

usageMetadata.toolUsePromptTokensDetails[].tokenCount

integer

Anzahl der Token für die angegebene Modalität.

usageMetadata.totalTokenCount

integer

Gesamtzahl der Token (Prompt + Kandidaten).

usageMetadata.trafficType

string

Für die Anfrage verwendeter Traffic-Typ (z. B. PROVISIONED_THROUGHPUT).

## Examples

### Input
    
    
    {
      "contents": [
        {
          "role": "user",
          "parts": [
            {
              "text": "Describe a single red maple leaf on a white background in one sentence."
            }
          ]
        }
      ],
      "generationConfig": {
        "temperature": 0.7,
        "maxOutputTokens": 256
      }
    }
    

### Output
    
    
    {
      "candidates": [
        {
          "content": {
            "role": "model",
            "parts": [
              {
                "text": "A single red maple leaf rests on a plain white background, its edges sharp and its color deep."
              }
            ]
          },
          "finishReason": "STOP"
        }
      ],
      "usageMetadata": {
        "promptTokenCount": 18,
        "candidatesTokenCount": 24
      }
    }
    

**Modell-ID:** `vertexai/gemini-2.5-pro`**Endpunkt:** `POST https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "vertexai/gemini-2.5-pro",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const result = await comfy.models.run<Result>("vertexai/gemini-2.5-pro", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erklärt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-2.5-pro",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
            print("request_id:", handle.request_id)  # with the model ID, all another process needs
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const handle = await comfy.models.submit<Result>("vertexai/gemini-2.5-pro", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    console.log("requestId:", handle.requestId); // with the model ID, all another process needs
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-pro/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

 _Die Felder folgen Googles veröffentlichter API-Spezifikation und werden in CI dagegen geprüft. Routers eigenes Schema für dieses Modell ist noch nicht veröffentlicht, daher werden Anfragen unvalidiert an den Anbieter weitergeleitet._

contents

object[]

erforderlich

Die bisherige Konversation, ältestes zuerst. Ein Teil ist `text` oder `inlineData`, um ein Bild, Audio oder Video zusammen mit dem Prompt zu senden.

contents[].role

string

erforderlich

Wer den Turn verfasst hat.Mögliche Werte: `user`, `model`

contents[].parts

object[]

erforderlich

Die Inhaltsteile des Turns.

contents[].parts[].text

string

Ein Textteil.

contents[].parts[].inlineData

object

Ein Inline-Medienteil.

contents[].parts[].inlineData.mimeType

string

Medientyp, zum Beispiel `image/png`.

contents[].parts[].inlineData.data

string

Base64-kodierte Medienbytes.

systemInstruction

object

System-Prompt, der auf die gesamte Konversation angewendet wird.

systemInstruction.parts

object[]

systemInstruction.parts[].text

string

generationConfig

object

Einstellungen für Sampling und Länge.

generationConfig.temperature

number

Zufälligkeit des Samplings. Die Standardwerte sind modellspezifisch.Bereich: `0` bis `2`

generationConfig.topP

number

Schwellenwert für Nucleus-Sampling. Die Standardwerte sind modellspezifisch.

generationConfig.topK

integer

Top-k-Grenze für das Sampling. Die Standardwerte sind modellspezifisch.

generationConfig.maxOutputTokens

integer

Obergrenze für generierte Token.

generationConfig.seed

integer

Seed für reproduzierbares Sampling.

generationConfig.stopSequences

string[]

Zeichenfolgen, die die Generierung beenden, sobald sie erzeugt werden.

generationConfig.thinkingConfig

object

Steuerung des Reasoning-Aufwands bei Modellen, die das unterstützen.

generationConfig.thinkingConfig.thinkingLevel

string

Mögliche Werte: `MINIMAL`, `LOW`, `MEDIUM`, `HIGH`

generationConfig.thinkingConfig.includeThoughts

boolean

Die Begründung des Modells zusammen mit der Antwort zurückgeben.

tools

object[]

Funktionsdeklarationen, die das Modell aufrufen darf.

tools[].functionDeclarations

object[]

tools[].functionDeclarations[].name

string

tools[].functionDeclarations[].description

string

tools[].functionDeclarations[].parameters

object

JSON-Schema für die Argumente der Funktion.

### Output

Router gibt Googles native Antwort unverändert zurück. Der Text steht in `candidates[0].content.parts[0].text`.

candidates

object[]

Generierte Kandidaten; einer, sofern Sie nicht mehr angefordert haben.

candidates[].content

object

candidates[].content.role

string

Mögliche Werte: `model`

candidates[].content.parts

object[]

candidates[].content.parts[].text

string

Der generierte Text.

candidates[].content.parts[].functionCall

object

Vorhanden, wenn das Modell eines Ihrer `tools` aufrufen wollte.

candidates[].content.parts[].functionCall.name

string

candidates[].content.parts[].functionCall.args

object

candidates[].finishReason

string

Warum die Generierung endete: `STOP`, `MAX_TOKENS`, `SAFETY`, …

usageMetadata

object

Token-Abrechnung für den Aufruf.

usageMetadata.promptTokenCount

integer

Token im Prompt.

usageMetadata.candidatesTokenCount

integer

Token in den generierten Kandidaten.

promptFeedback

object

Vorhanden, wenn der Prompt selbst blockiert wurde. Prüfen Sie, ob `candidates` vorhanden ist, bevor Sie das Ergebnis lesen; `usageMetadata` kann auch bei einer blockierten Antwort erscheinen.

promptFeedback.blockReason

string

Warum der Prompt blockiert wurde. Es werden keine Kandidaten zurückgegeben; formulieren Sie den Prompt um und versuchen Sie es erneut.Mögliche Werte: `SAFETY`, `OTHER`, `BLOCKLIST`, `PROHIBITED_CONTENT`, `IMAGE_SAFETY`

## Examples

### Input
    
    
    {
      "contents": [
        {
          "role": "user",
          "parts": [
            {
              "text": "Describe a single red maple leaf on a white background in one sentence."
            }
          ]
        }
      ],
      "generationConfig": {
        "temperature": 0.7,
        "maxOutputTokens": 256
      }
    }
    

### Output
    
    
    {
      "candidates": [
        {
          "content": {
            "role": "model",
            "parts": [
              {
                "text": "A single red maple leaf rests on a plain white background, its edges sharp and its color deep."
              }
            ]
          },
          "finishReason": "STOP"
        }
      ],
      "usageMetadata": {
        "promptTokenCount": 18,
        "candidatesTokenCount": 24
      }
    }
    

**Modell-ID:** `vertexai/gemini-2.5-flash`**Endpunkt:** `POST https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash`

  * Auf das Ergebnis warten

  * In die Warteschlange und später abholen




Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            result = await client.models.run(
                "vertexai/gemini-2.5-flash",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const result = await comfy.models.run<Result>("vertexai/gemini-2.5-flash", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    

Derselbe Body, gesendet an `POST https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird abgeholt, sobald es bereit ist, aus diesem Prozess oder aus einem anderen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) erklärt Status, Abbruch und Abholung im Detail.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "vertexai/gemini-2.5-flash",
                {
                    "contents": [
                        {
                            "role": "user",
                            "parts": [
                                {
                                    "text": "Describe a single red maple leaf on a white background in one sentence.",
                                },
                            ],
                        },
                    ],
                    "generationConfig": {
                        "temperature": 0.7,
                        "maxOutputTokens": 256,
                    },
                },
            )
            print("request_id:", handle.request_id)  # with the model ID, all another process needs
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine fehlgeschlagene oder abgebrochene Anfrage löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print("text:", result["candidates"][0]["content"]["parts"][0]["text"])
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn für automatische Wiederholungsversuche erneut.
    type Result = { candidates: { content: { parts: { text: string }[] } }[] };
    const handle = await comfy.models.submit<Result>("vertexai/gemini-2.5-flash", {
      contents: [
        {
          role: "user",
          parts: [
            {
              text: "Describe a single red maple leaf on a white background in one sentence.",
            },
          ],
        },
      ],
      generationConfig: {
        temperature: 0.7,
        maxOutputTokens: 256,
      },
    });
    console.log("requestId:", handle.requestId); // with the model ID, all another process needs
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei das vom Server genannte Retry-After abwarten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine fehlgeschlagene oder abgebrochene Anfrage wird hier abgelehnt.
    const result = await handle.get();
    if (result.kind !== "json") throw new Error("expected a JSON result");
    
    console.log("text:", result.data.candidates[0].content.parts[0].text);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"contents\": [{\"role\":\"user\",\"parts\":[{\"text\":\"Describe a single red maple leaf on a white background in one sentence.\"}]}], \"generationConfig\": {\"temperature\":0.7,\"maxOutputTokens\":256}}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abholen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/vertexai/gemini-2.5-flash/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

 _Die Felder folgen Googles veröffentlichter API-Spezifikation und werden in CI dagegen geprüft. Routers eigenes Schema für dieses Modell ist noch nicht veröffentlicht, daher werden Anfragen unvalidiert an den Anbieter weitergeleitet._

contents

object[]

erforderlich

Die bisherige Konversation, ältestes zuerst. Ein Teil ist `text` oder `inlineData`, um ein Bild, Audio oder Video zusammen mit dem Prompt zu senden.

contents[].role

string

erforderlich

Wer den Turn verfasst hat.Mögliche Werte: `user`, `model`

contents[].parts

object[]

erforderlich

Die Inhaltsteile des Turns.

contents[].parts[].text

string

Ein Textteil.

contents[].parts[].inlineData

object

Ein Inline-Medienteil.

contents[].parts[].inlineData.mimeType

string

Medientyp, zum Beispiel `image/png`.

contents[].parts[].inlineData.data

string

Base64-kodierte Medienbytes.

systemInstruction

object

System-Prompt, der auf die gesamte Konversation angewendet wird.

systemInstruction.parts

object[]

systemInstruction.parts[].text

string

generationConfig

object

Einstellungen für Sampling und Länge.

generationConfig.temperature

number

Zufälligkeit des Samplings. Die Standardwerte sind modellspezifisch.Bereich: `0` bis `2`

generationConfig.topP

number

Schwellenwert für Nucleus-Sampling. Die Standardwerte sind modellspezifisch.

generationConfig.topK

integer

Top-k-Grenze für das Sampling. Die Standardwerte sind modellspezifisch.

generationConfig.maxOutputTokens

integer

Obergrenze für generierte Token.

generationConfig.seed

integer

Seed für reproduzierbares Sampling.

generationConfig.stopSequences

string[]

Zeichenfolgen, die die Generierung beenden, sobald sie erzeugt werden.

generationConfig.thinkingConfig

object

Steuerung des Reasoning-Aufwands bei Modellen, die das unterstützen.

generationConfig.thinkingConfig.thinkingLevel

string

Mögliche Werte: `MINIMAL`, `LOW`, `MEDIUM`, `HIGH`

generationConfig.thinkingConfig.includeThoughts

boolean

Die Begründung des Modells zusammen mit der Antwort zurückgeben.

tools

object[]

Funktionsdeklarationen, die das Modell aufrufen darf.

tools[].functionDeclarations

object[]

tools[].functionDeclarations[].name

string

tools[].functionDeclarations[].description

string

tools[].functionDeclarations[].parameters

object

JSON-Schema für die Argumente der Funktion.

### Output

Router gibt Googles native Antwort unverändert zurück. Der Text steht in `candidates[0].content.parts[0].text`.

candidates

object[]

Generierte Kandidaten; einer, sofern Sie nicht mehr angefordert haben.

candidates[].content

object

candidates[].content.role

string

Mögliche Werte: `model`

candidates[].content.parts

object[]

candidates[].content.parts[].text

string

Der generierte Text.

candidates[].content.parts[].functionCall

object

Vorhanden, wenn das Modell eines Ihrer `tools` aufrufen wollte.

candidates[].content.parts[].functionCall.name

string

candidates[].content.parts[].functionCall.args

object

candidates[].finishReason

string

Warum die Generierung endete: `STOP`, `MAX_TOKENS`, `SAFETY`, …

usageMetadata

object

Token-Abrechnung für den Aufruf.

usageMetadata.promptTokenCount

integer

Token im Prompt.

usageMetadata.candidatesTokenCount

integer

Token in den generierten Kandidaten.

promptFeedback

object

Vorhanden, wenn der Prompt selbst blockiert wurde. Prüfen Sie, ob `candidates` vorhanden ist, bevor Sie das Ergebnis lesen; `usageMetadata` kann auch bei einer blockierten Antwort erscheinen.

promptFeedback.blockReason

string

Warum der Prompt blockiert wurde. Es werden keine Kandidaten zurückgegeben; formulieren Sie den Prompt um und versuchen Sie es erneut.Mögliche Werte: `SAFETY`, `OTHER`, `BLOCKLIST`, `PROHIBITED_CONTENT`, `IMAGE_SAFETY`

## Examples

### Input
    
    
    {
      "contents": [
        {
          "role": "user",
          "parts": [
            {
              "text": "Describe a single red maple leaf on a white background in one sentence."
            }
          ]
        }
      ],
      "generationConfig": {
        "temperature": 0.7,
        "maxOutputTokens": 256
      }
    }
    

### Output
    
    
    {
      "candidates": [
        {
          "content": {
            "role": "model",
            "parts": [
              {
                "text": "A single red maple leaf rests on a plain white background, its edges sharp and its color deep."
              }
            ]
          },
          "finishReason": "STOP"
        }
      ],
      "usageMetadata": {
        "promptTokenCount": 18,
        "candidatesTokenCount": 24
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/google/gemini/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/google/gemini/code)

[Gemini Nano Banana 2.1](https://docs.comfy.org/de/development/comfy-router/models/google/gemini-nano-banana-2-1/code)[Nano Banana 2 Lite](https://docs.comfy.org/de/development/comfy-router/models/google/nano-banana-2-lite/code)
