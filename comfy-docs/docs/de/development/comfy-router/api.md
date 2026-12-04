---
url: https://docs.comfy.org/de/development/comfy-router/api/
title: Comfy Router API: \u00dcberblick - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:55.866782+00:00
---

# Comfy Router API: Überblick - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/api/

## Auf dieser Seite

Nach oben

  * Leitfäden
  * Beispiele pro Modell
  * Nächste Schritte



Router API

# Comfy Router API: Überblick

Seite kopierenSeite kopieren

So funktioniert die Comfy Router API: eine Route pro Modell-ID, mit Leitfäden zu Modellen, Schemas, Warteschlange, Fehlern und Abrechnung.

Seite kopierenSeite kopieren

Wählen Sie ein Modell, prüfen Sie dessen Schema und rufen Sie `POST /v2/models/{provider}/{model}` auf. Route und Authentifizierung bleiben über alle Modelle hinweg gleich. Jedes Modell akzeptiert einen eigenen nativen Request-Body und gibt ein eigenes natives Ergebnis zurück.

## Leitfäden

## Modelle entdecken

Listen Sie den Katalog auf, blättern Sie darin und lesen Sie den Eintrag eines Modells.

## Schemas und Ergebnisse

Rufen Sie das Eingabe- und Ausgabeschema eines Modells ab und lesen Sie dessen Ergebnis.

## Anfragen in der Warteschlange

Senden Sie jetzt einen Lauf ab, um ihn später abzufragen, das Ergebnis abzuholen oder ihn abzubrechen.

## Fehler und Wiederholungen

Lesen Sie Fehlerantworten und versuchen Sie es erneut, ohne dass eine zweite Abbuchung erfolgt.

## Abrechnung

Was abgerechnet wird, Abrechnung bei Richtlinienablehnungen und Abgleich der Nutzung.

## Beispiele pro Modell

  * [Google Gemini](https://docs.comfy.org/de/development/comfy-router/models/google/gemini/code)
  * [Nano Banana 2](https://docs.comfy.org/de/development/comfy-router/models/google/nano-banana-2/code)
  * [Nano Banana 2 Lite](https://docs.comfy.org/de/development/comfy-router/models/google/nano-banana-2-lite/code)
  * [Nano Banana Pro](https://docs.comfy.org/de/development/comfy-router/models/google/nano-banana-pro/code)
  * [FLUX 1.1 Pro Ultra](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-1-1-pro-ultra-image/code)
  * [FLUX Kontext](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-1-kontext/code)
  * [FLUX Video Upscale](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-video-upscale/code)
  * [FLUX 3 Video](https://docs.comfy.org/de/development/comfy-router/models/black-forest-labs/flux-3-video/code)
  * [Ideogram 4](https://docs.comfy.org/de/development/comfy-router/models/ideogram/ideogram-v4/code)



## Nächste Schritte

  * [Quickstart](https://docs.comfy.org/de/development/comfy-router/quickstart): Installation, Aufruf und Speichern des Bildes.
  * [Modelle](https://docs.comfy.org/de/development/comfy-router/models): Durchsuchen Sie den Katalog und sehen Sie sich modellspezifische Anfragebeispiele an.
  * [Header](https://docs.comfy.org/de/development/comfy-router/headers): Authentifizierung, Idempotenz, Request-IDs und Zeitabstände für erneute Versuche.
  * [API-Referenz](https://docs.comfy.org/de/development/comfy-router/reference): Endpunktparameter, Schemas und Antwortcodes.
  * [Realtime Voice](https://docs.comfy.org/de/development/comfy-router/realtime): Öffnen Sie eine Grok Voice WebSocket-Sitzung, die sekundengenau abgerechnet wird.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/api.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/api)

[Schnellstart](https://docs.comfy.org/de/development/comfy-router/quickstart)[Modelle entdecken](https://docs.comfy.org/de/development/comfy-router/discover-models)
