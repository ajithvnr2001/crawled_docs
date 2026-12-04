---
url: https://docs.comfy.org/de/development/comfyui-server/comms_overview/
title: ComfyUI Server im \u00dcberblick: REST- und WebSocket-APIs - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:28.305382+00:00
---

# ComfyUI Server im Überblick: REST- und WebSocket-APIs - ComfyUI

> Source: https://docs.comfy.org/de/development/comfyui-server/comms_overview/

## Auf dieser Seite

Nach oben

  * Server starten
  * Wichtige Seiten in diesem Abschnitt
  * Partner-Nodes verwenden
  * So funktioniert der Server



Server API

# ComfyUI Server im Überblick: REST- und WebSocket-APIs

Seite kopierenSeite kopieren

ComfyUI als Headless-HTTP-Server betreiben, Workflows absenden, Dateien hochladen, Ausgaben herunterladen und den Fortschritt per REST/WebSocket-API verfolgen.

Seite kopierenSeite kopieren

ComfyUI läuft standardmäßig als HTTP-Server auf Ihrem Rechner. Sie können ihn programmatisch aufrufen, um Workflows abzusenden, Dateien hochzuladen, Ausgänge herunterzuladen und den Fortschritt zu überwachen, ganz ohne den Browser zu öffnen.

## Server starten

Wenn Sie ComfyUI starten, wird automatisch ein HTTP-Server unter `http://127.0.0.1:8188` gestartet. Um ComfyUI als Headless-Server ohne Browser auszuführen:
    
    
    # Ohne Öffnen des Browsers ausführen
    python main.py --disable-auto-launch
    
    
    
    # Einen benutzerdefinierten Port angeben
    python main.py --port 8288
    
    
    
    # Auf allen Netzwerkschnittstellen lauschen (für Fernzugriff)
    python main.py --listen 0.0.0.0
    

Eine vollständige Liste der Startparameter finden Sie mit `python main.py --help` oder in der [Referenz zu den Startparametern](https://docs.comfy.org/de/development/comfyui-server/startup-flags).

## Wichtige Seiten in diesem Abschnitt

## Startup-Flags

Vollständige Referenz für alle Kommandozeilenargumente von main.py.

## API-Routen

Verfügbare HTTP-Endpunkte zum Einreichen von Workflows, Hochladen von Dateien und Abfragen des Status.

## API-Beispiele

Codebeispiele für den Aufruf der API: nur HTTP, WebSocket + History und SaveImageWebsocket.

## Server-Nachrichten

WebSocket-Nachrichtentypen, die der Server während der Ausführung an den Client sendet.

## Inversion des Ausführungsmodells

Erweitert: Ausführung für benutzerdefinierte Kontrollflüsse invertieren.

## Partner-Nodes verwenden

Wenn Ihr Workflow kostenpflichtige Partner-Nodes enthält, können Sie Ihren API-Schlüssel in die Payload aufnehmen. Details finden Sie in der Anleitung [Partner Node API Integration](https://docs.comfy.org/de/development/comfyui-server/api-key-integration).

* * *

## So funktioniert der Server

Der Comfy-Server läuft auf dem [aiohttp-Framework](https://docs.aiohttp.org/), das wiederum [asyncio](https://pypi.org/project/asyncio/) verwendet. Nachrichten vom Server an den Client werden als Socket-Nachrichten über die Methode `send_sync` des Servers gesendet, der eine Instanz von `PromptServer` ist (definiert in `server.py`). Sie werden von einem Socket-Event-Listener verarbeitet, der in `api.js` registriert ist. Siehe [Nachrichten](https://docs.comfy.org/de/development/comfyui-server/comms_messages). Nachrichten vom Client an den Server werden mit der in `api.js` definierten Methode `api.fetchApi()` gesendet und von HTTP-Routen verarbeitet, die der Server bereitstellt. Siehe [Routen](https://docs.comfy.org/de/development/comfyui-server/comms_routes).

Der Client übermittelt den gesamten Workflow (inklusive aller Widget-Werte), wenn Sie eine Anfrage in die Warteschlange einreihen. Änderungen, die Sie nach dem Senden einer Anfrage an die Warteschlange vornehmen, erhält der Server nicht. Wenn Sie das Verhalten des Servers während der Ausführung ändern möchten, benötigen Sie Routen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/comfyui-server/comms_overview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/comfyui-server/comms_overview)

[Hosting-Optionen](https://docs.comfy.org/de/development/deploy/self-hosting)[API-Beispiele](https://docs.comfy.org/de/development/comfyui-server/api-examples)
