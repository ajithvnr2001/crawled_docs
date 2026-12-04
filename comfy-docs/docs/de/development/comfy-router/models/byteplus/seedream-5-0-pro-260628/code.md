---
url: https://docs.comfy.org/de/development/comfy-router/models/byteplus/seedream-5-0-pro-260628/code/
title: Seedream 5.0 Pro 260628 mit Comfy Router verwenden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:02.903008+00:00
---

# Seedream 5.0 Pro 260628 mit Comfy Router verwenden - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/byteplus/seedream-5-0-pro-260628/code/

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

# Seedream 5.0 Pro 260628 mit Comfy Router verwenden

Seite kopierenSeite kopieren

Rufen Sie byteplus/seedream-5-0-pro-260628 über Comfy Router auf: Endpunkt, Anfrageform und die zurückgegebene Antwort.

Seite kopierenSeite kopieren

API-Referenz für `byteplus/seedream-5-0-pro-260628`, bereitgestellt von Comfy Router von BytePlus. **Eingabe:** Text, Bild · **Ausgabe:** Bild

## Schnellstart

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Die Python- und TypeScript-Snippets verwenden die Comfy SDKs (`pip install comfy-sdk` und `npm install @comfyorg/sdk`); das cURL-Snippet ist derselbe Aufruf über reines HTTP. **Modell-ID:** `byteplus/seedream-5-0-pro-260628` **Endpunkt:** `POST https://api.comfy.org/v2/models/byteplus/seedream-5-0-pro-260628`

  * Auf das Ergebnis warten

  * In die Warteschlange stellen und später abrufen




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Liest COMFY_API_KEY aus der Umgebung.
    # Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    with Comfy() as client:
        result = client.models.run(
            "byteplus/seedream-5-0-pro-260628",
            {
                "prompt": "A red fox trotting through a snowy pine forest, cinematic lighting",
                "response_format": "url",
                "watermark": False,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Das SDK erstellt automatisch einen Idempotenzschlüssel und verwendet ihn bei automatischen Wiederholungen erneut.
    const { data } = await comfy.models.run("byteplus/seedream-5-0-pro-260628", {
      prompt: "A red fox trotting through a snowy pine forest, cinematic lighting",
      response_format: "url",
      watermark: false,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/seedream-5-0-pro-260628 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A red fox trotting through a snowy pine forest, cinematic lighting\", \"response_format\": \"url\", \"watermark\": false}"
    

Derselbe Anfragekörper, gesendet an `POST https://api.comfy.org/v2/models/byteplus/seedream-5-0-pro-260628/requests`. Router antwortet mit `201` und einer `request_id`, sobald der Lauf angenommen ist, und das Ergebnis wird, sobald es bereit ist, aus diesem Prozess oder einem anderen abgerufen. [Zustellung über die Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) beschreibt Status, Abbruch und Abruf.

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
                "byteplus/seedream-5-0-pro-260628",
                {
                    "prompt": "A red fox trotting through a snowy pine forest, cinematic lighting",
                    "response_format": "url",
                    "watermark": False,
                },
            )
            print("request_id:", handle.request_id)  # mit der Modell-ID alles, was ein anderer Prozess benötigt
    
            # Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Wartezeit einhalten.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # Die eigene Payload des Anbieters, derselbe Wert, den models.run() zurückgibt.
            # Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, löst hier den typisierten Router-Fehler aus.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Liest COMFY_API_KEY aus der Umgebung.
    // Jeder submit()-Aufruf erzeugt seinen eigenen Idempotency-Key und verwendet ihn bei automatischen Wiederholungen erneut.
    const handle = await comfy.models.submit("byteplus/seedream-5-0-pro-260628", {
      prompt: "A red fox trotting through a snowy pine forest, cinematic lighting",
      response_format: "url",
      watermark: false,
    });
    console.log("requestId:", handle.requestId); // mit der Modell-ID alles, was ein anderer Prozess benötigt
    
    // Abfragen, bis die Anfrage abgeschlossen ist, und dabei die vom Server angegebene Retry-After-Wartezeit einhalten.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // Dasselbe Ergebnis, das models.run() zurückgibt. Eine Anfrage, die fehlgeschlagen oder abgebrochen wurde, wird hier abgelehnt.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Absenden. Router antwortet mit 201 und request_id, status_url, response_url und cancel_url.
    curl https://api.comfy.org/v2/models/byteplus/seedream-5-0-pro-260628/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"A red fox trotting through a snowy pine forest, cinematic lighting\", \"response_format\": \"url\", \"watermark\": false}"
    
    # 2. Abfragen, bis der Status COMPLETED ist, und dabei die in jeder Antwort genannten Retry-After-Sekunden abwarten.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/seedream-5-0-pro-260628/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Abrufen. 200 mit der nativen Ausgabe des Modells, 202 mit dem Status-Body, solange es noch läuft.
    curl https://api.comfy.org/v2/models/byteplus/seedream-5-0-pro-260628/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Eingaben

background

string

Steuert, ob das generierte Bild einen transparenten Hintergrund (Alpha-Kanal) hat. Unterstützt von seedream-5.0-pro, 5.0-flash und den neueren Seedream-Modellen, deren eigenes Schema dies dokumentiert. auto: Das Modell entscheidet anhand des Prompts und von output_format. Mit output_format jpeg ist die Ausgabe immer opak. transparent: Gibt ein RGBA-Bild mit transparentem Hintergrund aus. output_format jpeg liefert einen Fehler. opaque: Gibt ein RGB-Bild mit opakem Hintergrund aus. Der Standardwert von seedream-5.0-pro. seedream-5.0-pro unterstützt transparente Ausgaben nur für Bild zu Bild, und zwar mit einem png-Eingabebild, das einen Alpha-Kanal hat. Im Szenario der Ebenentrennung nicht unterstützt: Wird der Parameter zusammen mit aktiviertem layer_decomposition übergeben, wird ein Fehler zurückgegeben.Mögliche Werte: `auto`, `transparent`, `opaque`

guidance_scale

number

Steuert, wie stark sich das Ausgabebild am Eingabe-Prompt orientiert. Bereich [1, 10]. Höhere Werte führen zu einer stärkeren Prompt-Treue. Nicht unterstützt von seedream-5.0-pro, 5.0-lite, 4.5 und 4.0.Bereich: `1` bis `10`Format: `float`

image

string | string[]

Das Bild oder die Bilder, die bearbeitet werden sollen, als erreichbare URL oder als Base64-Nutzlast mit data-URI-Präfix. Identisch zum gemeinsamen Seedream-Feld, mit Ausnahme der Obergrenze für Referenzbilder, die bei diesem Modell 10 statt 14 beträgt.

layer_decomposition

boolean

Standard:"false"

Steuert, ob die Ebenentrennung aktiviert ist. Nur seedream-5.0-pro, 5.0-flash und 5.5 unterstützen diesen Parameter. true: Ebenentrennungsmodus. Das Modell zerlegt das einzelne Eingabebild in ein Basisbild plus mehrere Ebenen (bis zu 16; bis zu 99 bei seedream-5.5) und gibt die Positions- und Inhaltsinformationen jeder erzeugten Ebene zurück, einschließlich der Stapelreihenfolge (z_index), des Rechtecks (bounding_box), des Namens (name) und der Beschreibung (description). false: Standardmodus zur Bilderzeugung; es wird keine Ebenentrennung durchgeführt. Hinweise zum Ebenentrennungsmodus: Es wird nur ein einzelnes Eingabebild unterstützt (werden mehrere Bilder übergeben, wird ein Fehler zurückgegeben); schlägt eine einzelne Ebene fehl, schlägt die gesamte Anfrage fehl, teilweiser Erfolg wird nicht unterstützt; es werden höchstens 17 Bilder zurückgegeben (1 Basisbild + 16 Ebenen). seedream-5.5 gibt höchstens layer_decomposition_options.max_images Bilder zurück (1 Basisbild + bis zu 99 Ebenen). sequential_image_generation, sequential_image_generation_options, tools und stream geben einen Fehler zurück, wenn sie übergeben werden.

layer_decomposition_options

object

Optionen für den Ebenentrennungsmodus. Nur seedream-5.5 unterstützt diesen Parameter, und er gilt nur, wenn layer_decomposition true ist.

layer_decomposition_options.max_images

integer

Standard:"30"

Die maximale Gesamtzahl der Bilder, die diese Anfrage zurückgibt, Basisbild und Ebenen zusammen. Bereich: [2, 100]. Wenn der Prompt nicht vorgibt, wie das Bild aufgeteilt werden soll, plant das Modell die Ebenen anhand von max_images und der Komplexität des Eingabebilds; ein größerer Wert ergibt in der Regel feinere Ebenen.Bereich: `2` bis `100`

model

string

Modellkennung. Unterstützte Modelle: seedream-4-0-250828, seedream-4-5-251128, seedream-5-0-260128, seedream-5-0-pro-260628, seedream-5-0-flash-260915 und seedream-5-5-261028. Ein direkter v1-Aufruf von POST /proxy/byteplus/api/v3/images/generations MUSS ihn angeben: Der Proxy lehnt jeden anderen Wert und auch einen fehlenden Wert mit einem 400 ab. Er steht NICHT in der Liste `required` dieses Schemas, weil Comfy Router ihn aus dem Pfadsegment `{model}` von /v2/models/byteplus/{model} füllt; ein Router-Aufrufer lässt ihn daher weg.

optimize_prompt_options

object

Konfiguration für die Prompt-Optimierung. Nur seedream-5.0-pro/5.0-lite/4.5/5.5 (unterstützt nur den Modus standard; seedream-5.5 gibt für fast einen Fehler zurück) und seedream-4.0 unterstützen diesen Parameter.

optimize_prompt_options.mode

string

Standard:"\"standard\""

Legt den Modus für die Prompt-Optimierung fest. standard = Höhere Qualität, längere Generierungszeit. fast = Schneller, aber mit eher durchschnittlicher Qualität.Mögliche Werte: `standard`, `fast`

output_format

string

Standard:"\"jpeg\""

Gibt das Format des Ausgabebilds an. Nur seedream-5.0-pro, 5.0-flash, 5.0-lite und 5.5 unterstützen diesen Parameter. seedream-5.5 verwendet standardmäßig png. Im Szenario der Ebenentrennung steuert output_format nur das Format des Basisbilds; jede Ebene wird immer als png ausgegeben.Mögliche Werte: `png`, `jpeg`

prompt

string

Textbeschreibung für die Bilderzeugung oder -umwandlung. Optional im Szenario der Ebenentrennung (seedream-5.0-pro, 5.0-flash oder 5.5 mit aktiviertem layer_decomposition): Wird ein Prompt angegeben, erkennt und trennt das Modell die von Ihnen genannten Elemente gemäß der Absicht des Prompts; wird kein Prompt angegeben, erkennt das Modell automatisch alle wesentlichen Elemente im Bild und trennt sie in eigenständige Ebenen.

response_format

string

Standard:"\"url\""

Gibt das Format des generierten Bilds an, das in der Antwort zurückgegeben wird. b64_json wird auf dieser Route zusammen mit layer_decomposition abgelehnt (400 auf v1, 422 bei response_format in Comfy Router), weil die inline eingebetteten Base64-Ebenen das Ergebnisgrößenlimit von Comfy Router überschreiten können und dann fehlschlagen, nachdem das Bild bereits gerendert und abgerechnet wurde; verwenden Sie für Anfragen zur Ebenentrennung url (den Standard).Mögliche Werte: `url`, `b64_json`

seed

integer

Standard:"-1"

Zufälliger Seed zur Steuerung der Stochastizität der Bilderzeugung. Bereich: [-1, 2147483647]. Wird kein Seed angegeben, wird automatisch einer generiert. Um dieselbe Ausgabe zu reproduzieren, verwenden Sie denselben Seed-Wert.Bereich: `-1` bis `2147483647`

sequential_image_generation

string

Steuert, ob die Batch-Generierung deaktiviert wird. Dieser Parameter wird nur von seedream-5.0-lite, 4.5 und 4.0 unterstützt (nicht unterstützt von seedream-5.0-pro, 5.0-flash oder 5.5). Gültige Werte: auto: Im automatischen Modus entscheidet das Modell anhand Ihres Prompts selbst, ob mehrere Bilder zurückgegeben werden und wie viele Bilder enthalten sind. disabled: Deaktiviert die Batch-Generierung. Das Modell generiert nur ein Bild.Mögliche Werte: `auto`, `disabled`

sequential_image_generation_options

object

Nur seedream-5.0-lite, 4.5 und 4.0 unterstützen diesen Parameter (nicht unterstützt von seedream-5.0-pro, 5.0-flash oder 5.5). Konfiguration für die Batch-Bildgenerierung. Dieser Parameter wirkt nur, wenn sequential_image_generation auf auto gesetzt ist.

sequential_image_generation_options.max_images

integer

Standard:"15"

Legt die maximale Anzahl der in dieser Anfrage zu generierenden Bilder fest. Anzahl der Eingabe-Referenzbilder + Anzahl der generierten Bilder ≤ 15.Bereich: `1` bis `15`

size

string

“seedream-4-0-250828”: Legt die Spezifikation für das generierte Bild fest. Es stehen zwei Methoden zur Verfügung, die jedoch nicht zusammen verwendet werden können. Methode 1 | Auflösung angeben. Optionale Werte: 1K, 2K, 4K Methode 2 | Breite und Höhe in Pixeln angeben. Standard: 2048x2048, Gesamtpixel: [1024x1024, 4096x4096], Seitenverhältnis: [1/16, 16] “seedream-4-5-251128”: Zwei Methoden verfügbar. Methode 1 | Auflösung angeben. Optionale Werte: 2K, 4K Methode 2 | Breite und Höhe in Pixeln angeben. Standard: 2048x2048, Gesamtpixel: [2560x1440, 4096x4096], Seitenverhältnis: [1/16, 16] “seedream-5-0-260128”: Zwei Methoden verfügbar. Methode 1 | Auflösung angeben. Optionale Werte: 2K, 3K Methode 2 | Breite und Höhe in Pixeln angeben. Standard: 2048x2048, Gesamtpixel: [2560x1440, ~3072x3072], Seitenverhältnis: [1/16, 16] “seedream-5-0-pro-260628”: Zwei Methoden verfügbar (nicht zusammen verwendbar). Methode 1 | Auflösung angeben und das Seitenverhältnis, die Form oder den Zweck des Bildes im Prompt beschreiben; das Modell entscheidet über die endgültige Größe. Optionale Werte: 1K, 2K Methode 2 | Breite und Höhe in Pixeln angeben. Standard: 1024x1024, Gesamtpixel: [1024x1024 (1048576), 2048x2048 (4194304)], Seitenverhältnis: [1/16, 16] “seedream-5-0-flash-260915”: Zwei Methoden verfügbar (nicht zusammen verwendbar). Methode 1 | Auflösung angeben und das Seitenverhältnis, die Form oder den Zweck des Bildes im Prompt beschreiben; das Modell entscheidet über die endgültige Größe. Optionale Werte: 1K, 1.5K, 2K. Standard: 2K Methode 2 | Breite und Höhe in Pixeln angeben. Gesamtpixel: [1280x720 (921600), 2048x2048x1.1025 (4624220)], Seitenverhältnis: [1/16, 16] “seedream-5-5-261028”: Zwei Methoden verfügbar (nicht zusammen verwendbar). Methode 1 | Auflösung angeben. Optionale Werte: 1K, 1.5K, 2K. Standard: 2K Methode 2 | Breite und Höhe in Pixeln angeben. Gesamtpixel: [1280x720 (921600), 2048x2048x1.1025 (4624220)], Seitenverhältnis: [1/16, 16] “seedream-5-0-pro-260628”, “seedream-5-0-flash-260915” und “seedream-5-5-261028” mit aktivierter layer_decomposition: Nur die Methode über die Auflösung wird unterstützt. Optionale Werte: 1K, 1.5K, 2K, auto. Standard: auto. Das Basisbild wird in der angegebenen Auflösung mit dem Seitenverhältnis des ursprünglichen Eingabebildes ausgegeben; jede Ebene wird nahe der angegebenen Auflösung ausgegeben und behält dabei das Seitenverhältnis aus dem Originalbild. auto: Die Ausgabe richtet sich nach Größe und Seitenverhältnis des Eingabebildes. Eingaben innerhalb von [1280x720, ~2048x2048] werden in der ursprünglichen Eingabegröße ausgegeben; Eingaben kleiner als 1K werden in 1K ausgegeben; Eingaben größer als 2K werden in 2K ausgegeben.

stream

boolean

Standard:"false"

Comfy Router setzt ein explizit übergebenes stream-Flag auf false, da es ein vollständiges JSON-Ergebnis erfasst. Auf dem v1-Proxy steuert dieses Feld, ob der Streaming-Ausgabemodus aktiviert wird. Nur seedream-5.0-lite, 4.5 und 4.0 unterstützen diesen Parameter (nicht unterstützt von seedream-5.0-pro, 5.0-flash oder 5.5). false = Alle Ausgabebilder werden auf einmal zurückgegeben. true = Jedes Ausgabebild wird sofort nach der Generierung zurückgegeben.

watermark

boolean

Standard:"true"

Legt fest, ob dem generierten Bild ein Wasserzeichen hinzugefügt wird. false = Kein Wasserzeichen, true = Fügt ein Wasserzeichen mit der Kennzeichnung „AI generated“ hinzu

Generiert aus dem Schema, das der Router unter `GET /v2/models/byteplus/seedream-5-0-pro-260628/openapi.json` bereitstellt, demselben Dokument, gegen das ein Aufruf validiert wird, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

created

integer

Unix-Zeitstempel (in Sekunden), der angibt, wann die Anfrage erstellt wurde

data

object[]

Enthält Informationen zu den generierten Bildern. Im Szenario der Ebenentrennung ist das erste Element des Arrays das Basisbild (z_index=0) und die folgenden Elemente sind die Ebenen, geordnet nach aufsteigendem z_index.

data[].b64_json

string

Base64-kodierte Bilddaten (wenn response_format „b64_json“ ist)

data[].background

string

Der Hintergrundtyp, den das Bild tatsächlich hat: transparent oder opaque. Im Szenario der Ebenentrennung ist das Basisbild immer opaque und jede Ebene ist transparent. Nur seedream-5.5 gibt dieses Feld zurück.

data[].bounding_box

object

Die Rechteck-Informationen des Bereichs, den die aktuelle Ebene innerhalb des Basisbilds einnimmt. Nur Ebenen geben dieses Feld zurück; das Basisbild bedeckt den gesamten Canvas und gibt kein bounding_box zurück. Wird nur zurückgegeben, wenn layer_decomposition true ist.

data[].bounding_box.absolute

integer[]

Die absoluten Pixelkoordinaten des Rechtecks der Ebene, im Koordinatensystem des ausgegebenen Basisbilds mit der linken oberen Ecke bei (0, 0). Koordinatenformat: [left, top, right, bottom].

data[].bounding_box.normalized

integer[]

Die per Mille quantisierten (normalisierten) Koordinaten des Rechtecks der Ebene, proportional auf einen diskreten Integer-Bereich von [0, 1000] basierend auf der Größe des Basisbilds abgebildet und bei maximal 1000 abgeschnitten. Koordinatenformat: [left, top, right, bottom].

data[].description

string

Eine detaillierte Beschreibung des aktuell getrennten Elements, die reichere Ebeneneigenschaften (etwa Farbe, Zustand, Material) als name liefert. Nur Ebenen geben dieses Feld zurück; das Basisbild nicht. Wird nur zurückgegeben, wenn layer_decomposition true ist.

data[].name

string

Der Name bzw. die Bezeichnung des aktuell getrennten Elements, automatisch vom Modell aus den Eigenschaften des getrennten Motivs erzeugt. Nur Ebenen geben dieses Feld zurück; das Basisbild nicht. Wird nur zurückgegeben, wenn layer_decomposition true ist.

data[].output_format

string

Das Dateiformat des Ausgabebilds. Nur seedream-5.0-pro und 5.5 unterstützen dieses Feld.

data[].size

string

Die Breite und Höhe des Bilds in Pixeln, im Format <width>x<height>. Nur seedream-5.0-pro, 5.0-lite, 5.5, 4.5 und 4.0 unterstützen diesen Parameter.

data[].url

string (uri)

URL zum Herunterladen des Bilds (wenn response_format „url“ ist)Format: `uri`

data[].z_index

integer

Die Stapelreihenfolge der Ebene, von unten nach oben zunehmend: 0 ist die unterste Ebene (das Basisbild); größere Werte liegen weiter oben. Verwenden Sie sie, um die Ebenen in der korrekten Stapelreihenfolge wieder zum vollständigen Bild zusammenzusetzen. Wird nur zurückgegeben, wenn layer_decomposition true ist.

error

object

Fehlerinformationen (falls vorhanden)

error.code

string

Fehlercode des vorgelagerten ModelArk. SensitiveContentDetected, InputTextSensitiveContentDetected, InputImageSensitiveContentDetected, InputVideoSensitiveContentDetected, InputAudioSensitiveContentDetected, OutputTextSensitiveContentDetected, OutputImageSensitiveContentDetected, OutputVideoSensitiveContentDetected und OutputAudioSensitiveContentDetected kennzeichnen Ablehnungen durch die Inhaltsrichtlinie. Eine Familie kann einen durch Punkte getrennten Grund enthalten, etwa InputImageSensitiveContentDetected.PrivacyInformation, OutputVideoSensitiveContentDetected.PolicyViolation oder OutputImageSensitiveContentDetected.DeepFake. Dies ist ein offener String, kein Enum: andere Codes beschreiben Validierungs- und Anbieterfehler. Router erkennt Richtlinienfamilien in HTTP-400-Fehlerantworten und in HTTP-200-Antworten auf fehlgeschlagene Aufgaben, ohne Transportfehler zu überschreiben.

error.message

string

Fehlermeldung

model

string

Die Modell-ID, die für die Anfrage verwendet wurde

usage

object

usage.generated_images

integer

Anzahl der vom Modell generierten Bilder

usage.input_images

integer

Die Anzahl der in das Modell eingegebenen Bilder. Nur seedream-5.0-pro und 5.5 unterstützen dieses Feld.

usage.output_tokens

integer

Die Anzahl der Tokens, die für das vom Modell generierte Bild verwendet wurden.

usage.total_tokens

integer

Die Gesamtzahl der Tokens, die diese Anfrage verbraucht hat.

## Beispiele

### Eingaben
    
    
    {
      "prompt": "A red fox trotting through a snowy pine forest, cinematic lighting",
      "response_format": "url",
      "watermark": false
    }
    

### Ausgaben
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "size": "1024x1024",
          "url": "https://example.invalid/byteplus/seedream-4-0-250828/generated.png"
        }
      ],
      "model": "seedream-5-0-pro-260628",
      "usage": {
        "generated_images": 1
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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/byteplus/seedream-5-0-pro-260628/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/byteplus/seedream-5-0-pro-260628/code)

[Seedream 5.0 Flash 260915](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seedream-5-0-flash-260915/code)[Seedream 5.5 261028](https://docs.comfy.org/de/development/comfy-router/models/byteplus/seedream-5-5-261028/code)
