---
url: https://docs.comfy.org/de/development/comfy-router/api/
title: So funktioniert Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:52:06.388421+00:00
---

# So funktioniert Comfy Router - ComfyUI

> Source: https://docs.comfy.org/de/development/comfy-router/api/

## Auf dieser Seite

Nach oben

  * Ein Modell über seine Modell-ID aufrufen
  * Den nativen Request-Body des Modells senden
  * Mit einem API-Schlüssel authentifizieren
  * Synchrone oder Warteschlangenzustellung wählen
  * Verstehen, was passiert, wenn ein Anbieter ausfällt
  * Eine Anfrage an einen Anbieter anheften
  * Läufe mit Comfy Credits bezahlen
  * Nach einem fehlgeschlagenen Aufruf wiederherstellen
  * Router-Anleitungen entdecken
    * Anleitungen
    * Abrechnung und Ausgaben
    * Modelle
    * Referenz



# So funktioniert Comfy Router

Seite kopierenSeite kopieren

Comfy Router: Modelle per ID aufrufen, native Anfragen, synchrone und Zustellung per Warteschlange, Authentifizierung, Anbieter-Fallback, Abrechnung.

Seite kopierenSeite kopieren

Mit Comfy Router können Sie gehostete Bild-, Video-, Audio-, 3D- und Textmodelle aus Ihrem eigenen Code aufrufen, etwa ein Bild von `bfl/flux-2-pro` oder ein Video von einem Seedance-Modell. Jedes Modell behält sein eigenes Anfrageformat. Die Modelle laufen auf den Anbietern von Comfy, sodass Sie weder eine ComfyUI-Instanz noch eine GPU benötigen. Durchsuchen Sie die Modelle, Ranglisten und Preise auf [router.comfy.org](https://router.comfy.org/). Diese Seite erläutert, wie eine Router-Anfrage aufgebaut ist, wie Sie sich authentifizieren, welchen Zustellmodus Sie verwenden, wie Router mit einem fehlgeschlagenen Anbieter umgeht und wie Läufe abgerechnet werden.

## Ein Modell über seine Modell-ID aufrufen

Jedes Router-Modell hat eine Modell-ID der Form `{provider}/{model}`, zum Beispiel `bfl/flux-2-pro`. Beide Teile sind kleingeschrieben. Der Anbieterteil bezeichnet das Unternehmen, dessen Modell es ist, und kann daher vom Anbieternamen in einer Dokumentations-URL abweichen: Die Dokumentationsseite für `bfl/flux-2-pro` liegt unter `black-forest-labs`. Die Modell-ID ist die Route. Um ein Modell auszuführen, senden Sie eine Anfrage an:
    
    
    POST https://api.comfy.org/v2/models/{provider}/{model}
    

Zum Beispiel führt `POST https://api.comfy.org/v2/models/bfl/flux-2-pro` das Modell `bfl/flux-2-pro` aus. Kopieren Sie eine Modell-ID aus dem Feld `id` des Katalogs, `GET /v2/models`, oder von der Seite des Modells unter [Modelle](https://docs.comfy.org/de/development/comfy-router/models). Realtime-Modelle sind die Ausnahme: Ein Katalogeintrag mit einem `realtime`-Block öffnet stattdessen eine Live-Sitzung, wie [Realtime](https://docs.comfy.org/de/development/comfy-router/realtime) erläutert. Sie wissen jetzt, wohin jeder Modellaufruf geht: ein Host und eine Route pro Modell-ID.

## Den nativen Request-Body des Modells senden

Router verpackt Modelle nicht in ein gemeinsames Format. Der Request-Body ist das JSON, das der eigene Anbieter des Modells akzeptiert, und eine erfolgreiche Antwort ist das eigene Ergebnis dieses Anbieters. Zwei Modelle können ihre Ausgabe an unterschiedlichen Stellen zurückgeben. Lesen Sie daher die Ergebnisform jedes Modells, bevor Sie es parsen. Jedes Modell veröffentlicht seine Eingabe- und Ausgabe-Schemas als OpenAPI-Dokument. Fügen Sie `/openapi.json` zur Route des Modells hinzu, um es abzurufen, zum Beispiel `GET https://api.comfy.org/v2/models/bfl/flux-2-pro/openapi.json`. Router prüft Ihren Request-Body gegen dasselbe Eingabe-Schema, bevor er den Anbieter aufruft. Die meisten Modelle antworten mit JSON. Ein Modell, dessen Anbieter mit einer Datei antwortet, etwa ein Audio-Modell, das `audio/mpeg` zurückgibt, antwortet mit diesen Bytes und dem eigenen `Content-Type` des Anbieters. Prüfen Sie den `Content-Type` der Antwort, bevor Sie den Body als JSON decodieren. Wenn die API des Anbieters das Modell im Request-Body angibt, setzt Router dieses Feld auf das Modell in der Route. Ein Body, der ein anderes Modell nennt, wird mit `invalid_input` abgelehnt. Sie wissen jetzt, was Sie senden müssen und was zurückkommt. [Schemas und Ergebnisse](https://docs.comfy.org/de/development/comfy-router/schemas) zeigt, wie Sie ein Schema und ein Ergebnis lesen.

## Mit einem API-Schlüssel authentifizieren

Router authentifiziert jede Anfrage mit einem Comfy API-Schlüssel aus Ihrem Comfy Workspace. [Erstellen Sie einen API-Schlüssel](https://docs.comfy.org/de/development/comfy-router/quickstart#api-schl%C3%BCssel-erstellen), wie im Schnellstart gezeigt. Der Schlüssel beginnt mit `comfyui-`. Senden Sie ihn im Header `X-API-Key`:
    
    
    X-API-Key: comfyui-...
    

Router akzeptiert den Schlüssel auch als `Authorization: Bearer comfyui-...`. Wenn eine Anfrage beide Header sendet, verwendet Router `X-API-Key`. Um zu prüfen, ob ein Schlüssel funktioniert, bevor Sie Credits verbrauchen, führen Sie den kostenlosen Aufruf in [Schlüssel prüfen](https://docs.comfy.org/de/development/comfy-router/quickstart#schl%C3%BCssel-%C3%BCberpr%C3%BCfen) aus.

## Synchrone oder Warteschlangenzustellung wählen

Jedes Modell akzeptiert dieselbe Modell-ID und denselben Request-Body auf zwei Routen. Die Wahl bestimmt, wie lange Ihr Code auf das Ergebnis wartet.

| Synchron| In Warteschlange  
---|---|---  
Route| `POST /v2/models/{provider}/{model}`| `POST /v2/models/{provider}/{model}/requests`  
Antwort| Das Ergebnis des Modells auf derselben Verbindung| `201` mit einer `request_id` und URLs zum Abfragen, Abholen und Abbrechen des Laufs  
Wann sie antwortet| Wenn der Lauf abgeschlossen ist oder standardmäßig nach 10 Minuten mit `504` und `deadline_exceeded`| Sobald Router den Lauf annimmt  
  
Führen Sie ein Modell synchron aus, wenn es innerhalb der Zeitgrenze fertig wird und Ihr Code auf die Verbindung warten kann. Router führt das Modell aus und antwortet mit dem Ergebnis. Stellen Sie eine Anfrage in die Warteschlange, wenn:

  * Ein Lauf länger dauern kann, als die synchrone Route eine Verbindung offen hält.
  * Ihr Code nicht auf die Verbindung warten kann.
  * Ein Prozess den Lauf absendet und ein anderer ihn abholt.

Einige Modelle laufen nur über die Warteschlangenroute. Ein synchroner Aufruf eines dieser Modelle wird mit `403` und `not_enabled` abgelehnt, und das `detail` des Fehlers nennt die Warteschlangenroute, an die derselbe Body gesendet werden muss.

Die Warteschlangenroute erfordert einen API-Schlüssel, der zu einem Comfy-Workspace gehört, denn jeder Workspace hat eine eigene Warteschlange. Ein Schlüssel ohne Workspace erhält auf der Warteschlangenroute `403` mit `not_enabled`.

Senden Sie auf beiden Routen einen Header `Idempotency-Key` mit einem von Ihnen generierten Wert, etwa einer UUID. Ein erneuter Versuch mit demselben Schlüssel innerhalb von 24 Stunden wird nicht erneut berechnet. Router antwortet aus der Aufzeichnung des ersten Aufrufs, und eine wiedergegebene Antwort enthält `Idempotent-Replayed: true`. Sie wissen jetzt, welche Route für Ihren Aufruf passt. [Anfragen in der Warteschlange](https://docs.comfy.org/de/development/comfy-router/queue) zeigt, wie Sie einen Lauf in der Warteschlange absenden, abfragen, abholen und abbrechen.

## Verstehen, was passiert, wenn ein Anbieter ausfällt

Einige Modelle können von mehr als einem Anbieter bereitgestellt werden. Wenn Sie keinen Anbieter nennen, wählt Router aus, welcher Ihren Aufruf bedient. Auf der synchronen Route versucht Router einen fehlgeschlagenen Aufruf standardmäßig auch bei einem anderen Anbieter erneut. Dieser erneute Versuch heißt Anbieter-Fallback. Router versucht einen Aufruf höchstens einmal erneut, und nur bei bestimmten Fehlern:

  * **Erneut versucht** : ein Fehler auf der Seite des Anbieters oder von Router, etwa ein Anbieterfehler, ein Timeout des Anbieters oder das eigene Rate-Limit des Anbieters.
  * **Nie erneut versucht** : ein Fehler, der durch Ihre Anfrage oder Ihr Konto verursacht wurde, etwa `invalid_input`, `content_policy_violation` oder `insufficient_credits`, sowie eine Generierung, die einen Anbieter möglicherweise bereits erreicht hat.

Um zu erkennen, welcher Anbieter einen erfolgreichen synchronen Aufruf bedient hat, lesen Sie diese Antwort-Header:

  * **`X-Comfy-Router-Provider`** : der Anbieter, der den Aufruf bedient hat. Wenn Sie keinen Anbieter genannt haben, kann er `comfy` lauten, was bedeutet, dass Router den Anbieter ausgewählt hat.
  * **`X-Comfy-Router-Fallback-Provider`** : nur vorhanden, wenn eine Fallback-Wiederholung den Aufruf bedient hat. Er nennt den Anbieter, der den Aufruf bedient hat.

Der Anbieter-Fallback ist in diesen Fällen deaktiviert:

  * Sie senden `fallback_provider=false` als Query-Parameter.
  * Der Aufruf läuft mit Ihrem eigenen Anbieter-Key.
  * Der Request-Body ist eine Bearbeitung mit Medien, etwa einem Eingabebild.
  * Sie senden `strict_mode=true`.
  * Sie verwenden die Route in der Warteschlange.

Wenn der Fallback deaktiviert ist, gibt ein fehlgeschlagener Aufruf den eigenen Fehler des ersten Versuchs zurück.

## Eine Anfrage an einen Anbieter anheften

Um festzulegen, welcher Anbieter einen Aufruf bedient, fügen Sie den Query-Parameter `model_provider` hinzu. Er funktioniert sowohl auf der synchronen Route als auch auf der Route für die Warteschlange. Die Modell-ID in der Route bleibt gleich, und der Body bleibt standardmäßig der native Body des Modells.
    
    
    POST https://api.comfy.org/v2/models/{provider}/{model}?model_provider={provider_name}
    

[Anbieter für die Ausführung](https://docs.comfy.org/de/development/comfy-router/providers) listet auf, welche Anbieter jedes Modell bedienen. Ein `model_provider`-Wert, der das Modell nicht bedient, wird mit `400` und `invalid_input` abgelehnt. Die Werte `default`, `comfy` und `comfyui` fordern den eigenen Anbieter des Modells an. `model_provider` legt den Anbieter des ersten Versuchs fest. Auf der synchronen Route kann bei einem fehlgeschlagenen Versuch weiterhin auf einen anderen Anbieter zurückgegriffen werden. Um den Aufruf bei einem Anbieter zu behalten, senden Sie zusätzlich `fallback_provider=false`:
    
    
    POST https://api.comfy.org/v2/models/{provider}/{model}?model_provider={provider_name}&fallback_provider=false
    

Der Query-Parameter `strict_mode` entscheidet, welchen Body der von Ihnen benannte Anbieter erhält:

  * **`strict_mode=false` (Standard)**: Senden Sie den nativen Body des Modells. Router übersetzt ihn in das Format dieses Anbieters und übersetzt das Ergebnis zurück in die native Form des Modells, wenn dies möglich ist. Wenn ein Feld nicht exakt übersetzt werden kann, verwirft Router es und nennt es im Response-Header `X-Comfy-Router-Dropped-Params`.
  * **`strict_mode=true`** : Senden Sie den Body im eigenen Format dieses Anbieters. Router leitet ihn unverändert weiter und gibt die Antwort des Anbieters unverändert zurück.



Ein Aufruf, der von einem anderen Anbieter bedient wird, sei es über `model_provider` oder einen erneuten Versuch als Fallback, kann zu den eigenen Tarifen dieses Anbieters abgerechnet werden und kann die Ergebnisform sowie die Datei-URLs dieses Anbieters zurückgeben.

Sie wissen jetzt, wie Sie Router den Anbieter auswählen lassen, wie Sie einen Anbieter benennen und wie Sie einen Aufruf bei diesem Anbieter behalten.

## Läufe mit Comfy Credits bezahlen

Router berechnet jeden Lauf in Comfy Credits aus dem Workspace, zu dem Ihr API-Schlüssel gehört, zum Preis des Modells. Sie benötigen kein Comfy-Abonnement: Fügen Sie Credits hinzu und bezahlen Sie nur, was Sie ausführen. Wenn der Workspace ein Abonnement hat, decken seine monatlichen Credits auch Router-Läufe ab. Ein Workspace, der einen Lauf nicht finanzieren kann, erhält `402` mit `insufficient_credits`, und es wird nichts ausgeführt. Um Credits hinzuzufügen, öffnen Sie die Seite [**Billing**](https://platform.comfy.org/settings/billing), wählen Sie eine Menge unter **Add credits** und klicken Sie auf **Continue to Stripe**. Nur der Inhaber des Workspace kann Credits hinzufügen. Ein Aufruf, der mit Ihrem eigenen Anbieter-Schlüssel ausgeführt wird, überspringt die Credit-Prüfung.

## Credits hinzufügen

Laden Sie die Credits Ihres Workspace auf der Seite Billing auf.

[Comfy Router billing](https://docs.comfy.org/de/development/comfy-router/billing) erklärt, welche fehlgeschlagenen Aufrufe berechnet werden, wie Sie einen Lauf schätzen, bevor Sie ihn senden, und wie Sie ablesen, was ein Lauf gekostet hat. Die Preise pro Modell finden Sie auf [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Nach einem fehlgeschlagenen Aufruf wiederherstellen

Jede Router-Antwort enthält eine Anfrage-ID im Header `X-Comfy-Request-Id`, und jede Fehlerantwort enthält eine Fehlerkategorie im Header `X-Comfy-Error-Type`. Behalten Sie beides und behalten Sie den von Ihnen gesendeten `Idempotency-Key`, bevor Sie entscheiden, ob Sie es erneut versuchen. [Fehler und erneute Versuche](https://docs.comfy.org/de/development/comfy-router/errors) erklärt jede Kategorie und wie Sie ohne eine zweite Abbuchung erneut versuchen.

## Router-Anleitungen entdecken

Beginnen Sie mit dem Schnellstart und nutzen Sie dann diese Seiten für jeden Bereich der Arbeit mit Router.

## Schnellstart

Erstellen Sie einen API-Schlüssel, prüfen Sie ihn kostenlos und führen Sie Ihre ersten Bild- und Videoaufrufe aus.

### Anleitungen

## Modelle entdecken

Rufen Sie den Katalog ab, filtern Sie ihn und prüfen Sie, welche Eingänge und Ausgänge ein Modell akzeptiert.

## Schemas und Ergebnisse

Rufen Sie das Eingabe- und Ausgabeschema eines Modells ab und lesen Sie URL-, base64- oder binäre Ergebnisse.

## Anfragen in der Warteschlange

Senden Sie einen Lauf ab und fragen Sie dann seinen Status ab, holen Sie das Ergebnis oder brechen Sie ihn ab.

## Ausgaben speichern

Behalten Sie die Dateien eines Laufs in der Warteschlange in Ihrem Workspace und sehen Sie, wie lange Ergebnis-URLs gültig bleiben.

## Fehler und erneute Versuche

Erfahren Sie, bei welchen Fehlern Sie es erneut versuchen sollten, und versuchen Sie es mit demselben `Idempotency-Key` erneut, ohne ein zweites Mal belastet zu werden.

### Abrechnung und Ausgaben

## Abrechnung

Sehen Sie, wann ein Lauf abgerechnet wird, schätzen Sie einen Lauf und lesen Sie, was ein Lauf gekostet hat.

## LiteLLM

Betreiben Sie Router hinter LiteLLM Proxy und erfassen Sie die USD-Kosten jedes Laufs.

## Preise

Preise für jedes Modell auf router.comfy.org.

### Modelle

## Alle Modelle

Finden Sie die ID jedes Modells mit einer funktionierenden Anfrage für jedes einzelne.

## Serving-Anbieter

Sehen Sie, welche Anbieter welches Modell bereitstellen.

## Seedance-Videoeingänge

Senden Sie erste Frames, Referenzbilder, Video und Audio an Seedance 2.0 und 2.5.

## Kling 4.0: Elemente und Stimmen

Senden Sie Elemente und Stimmen in einer `kling/kling-4.0`-Anfrage.

## Realtime-Modelle

Öffnen Sie Live-Sitzungen mit Realtime-Modellen über WebSocket oder WebRTC.

## Von der Stability API migrieren

Migrieren Sie Stability-API-Aufrufe zu Comfy, über den Kompatibilitätsdienst oder Router.

### Referenz

## API-Referenz

Alle Endpunkte, Parameter, Antwortinhalte und Fehlerkategorien.

## Header

Schlagen Sie die Anfrage- und Antwort-Header nach, die sich alle Router-Modelle teilen.

## Fähigkeiten und Grenzen

Prüfen Sie Zeitgrenzen, Anfragegröße und Rate Limits, bevor Sie entwickeln.

Zuletzt geändert am 19. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfy-router/api.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfy-router/api)

[Schnellstart](https://docs.comfy.org/de/development/comfy-router/quickstart)[Nativer Pass-through](https://docs.comfy.org/de/development/comfy-router/native-passthrough)
