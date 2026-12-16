---
url: https://docs.comfy.org/de/development/comfy-router/models/fishaudio/s3-pro/code/
title: S3 Pro mit Comfy Router nutzen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:28.201643+00:00
---

# S3 Pro mit Comfy Router nutzen - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/models/fishaudio/s3-pro/code/

## Auf dieser Seite

Nach oben

  * Anfrage einrichten
  * Schema
    * Eingaben
    * Ausgaben
  * Beispiele
    * Ausgaben
  * Bevor Sie live gehen



Fishaudio

# S3 Pro mit Comfy Router nutzen

Seite kopierenSeite kopieren

fishaudio/s3-pro über Comfy Router aufrufen: Endpunkt, Anfrageform und die Antwort, die Router zurückgibt.

Seite kopierenSeite kopieren

API-Referenz für `fishaudio/s3-pro`, bereitgestellt von Comfy Router von Fishaudio. **Eingabe:** Text · **Ausgabe:** Audio

## Anfrage einrichten

Erstellen Sie einen Schlüssel in [Ihrem Comfy Workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) und exportieren Sie ihn als `COMFY_API_KEY`. Für Python führen Sie `pip install comfy-sdk` aus. Für TypeScript führen Sie `npm install @comfyorg/sdk` aus. cURL verwendet reines HTTP. **Modell-ID:** `fishaudio/s3-pro` **Endpunkt:** `POST https://api.comfy.org/v2/models/fishaudio/s3-pro`

Für dieses Modell gibt es kein ausführbares Anfragebeispiel. Stellen Sie den Body anhand der unten stehenden Eingabedokumentation zusammen und verwenden Sie ihn dann mit dem [Router-Schnellstart](https://docs.comfy.org/de/development/comfy-router/quickstart).

## Schema

### Eingaben

chunk_length

integer

Größe des Textsegments für die Verarbeitung. Bereich 100-300, Standard: 300.

condition_on_previous_chunks

boolean

Vorheriges Audio als Kontext für die Stimmkonsistenz verwenden. Standard: true.

early_stop_threshold

number

Schwellenwert für frühes Beenden bei der Batch-Verarbeitung. Bereich 0-1, Standard: 1.

features

string[]

Optionale anfragebezogene TTS-Feature-Flags, die unverändert an das Inferenz-Backend weitergeleitet werden.

format

string

Ausgabe-Audioformat: wav, pcm, mp3 oder opus. Standard: mp3.

latency

string

Kompromiss zwischen Latenz und Qualität: normal (beste Qualität), balanced (geringere Latenz) oder low (niedrigste Latenz). Standard: normal.

max_new_tokens

integer

Maximale Anzahl an Audio-Tokens, die pro Textsegment generiert werden. Standard: 1024.

min_chunk_length

integer

Mindestanzahl an Zeichen, bevor in ein neues Textsegment aufgeteilt wird. Bereich 0-100, Standard: 50.

mp3_bitrate

integer

MP3-Bitrate in kbps: 64, 128 oder 192. Gilt nur, wenn das Format mp3 ist. Standard: 128.

normalize

boolean

Normalisiert Text für Englisch und Chinesisch und verbessert die Stabilität bei Zahlen. Standard: true.

opus_bitrate

integer

Opus-Bitrate in bps: -1000 (automatisch), 24000, 32000, 48000 oder 64000. Gilt nur, wenn das Format opus ist. Standard: -1000.

prosody

object

Geschwindigkeits- und Lautstärkeanpassungen für die Fish Audio TTS-Ausgabe.

prosody.normalize_loudness

boolean

Normalisiert die Ausgangslautstärke für eine gleichmäßigere wahrgenommene Lautstärke. Standard: true.

prosody.speed

number

Multiplikator für die Sprechgeschwindigkeit. Bereich 0.5-2.0, Standard: 1.0.

prosody.volume

number

Lautstärkeanpassung in Dezibel. 0 = keine Änderung. Standard: 0.

reference_id

string | string[]

Stimmmodell-ID(s) aus der Fish Audio-Bibliothek oder benutzerdefinierte Modelle. Ein String für Einzelsprecher-Synthese; ein Array von Modell-IDs für Mehrsprecher-Dialoge (nur S2- und Drama-3-Familien), wobei `<|speaker:N|>`-Tags im Text Sprecherwechsel markieren.

repetition_penalty

number

Strafe für die Wiederholung von Audiomustern. Werte über 1.0 reduzieren Wiederholungen. Standard: 1.2.

sample_rate

integer

Audio-Abtastrate in Hz. Bei null wird der Standard des Formats verwendet (44100 Hz für die meisten Formate, 48000 Hz für opus).

temperature

number

Steuert die Ausdrucksstärke. Höhere Werte sind variabler, niedrigere konsistenter. Bereich 0-1, Standard: 0.7.

text

string

erforderlich

Der Text, der in Sprache umgewandelt werden soll.

top_p

number

Steuert die Vielfalt über Nucleus-Sampling. Bereich 0-1, Standard: 0.7.

Generiert aus dem Schema, das Router unter `GET /v2/models/fishaudio/s3-pro/openapi.json` bereitstellt; dasselbe Dokument, gegen das Router einen Aufruf validiert, bevor die Anfrage den Anbieter erreicht.

### Ausgaben

*/*

string (binary)

Rohe Audio-Bytes. Der Content-Type und die Kodierung folgen dem angeforderten Format und werden von Fish Audio weitergeleitet. Das Beispiel ist ein Platzhalter für den binären Body, nicht JSON oder base64.

## Beispiele

### Ausgaben

Binärer Body: Rohbytes statt eines JSON-Dokuments, zurückgegeben als `*/*`, daher gibt es kein JSON-Beispiel zu zeigen. Der `Content-Type` der Antwort und die Kodierung richten sich nach der Anfrage, wie das Ausgaben-Schema oben beschreibt.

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

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/models/fishaudio/s3-pro/code.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/models/fishaudio/s3-pro/code)

[S2.1 Pro](https://docs.comfy.org/de/development/comfy-router/models/fishaudio/s2-1-pro/code)[AI Image Relight](https://docs.comfy.org/de/development/comfy-router/models/freepik/ai-image-relight/code)
