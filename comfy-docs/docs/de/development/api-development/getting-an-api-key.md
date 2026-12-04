---
url: https://docs.comfy.org/de/development/api-development/getting-an-api-key/
title: API-Schl\u00fcssel erhalten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:54.846713+00:00
---

# API-Schlüssel erhalten - ComfyUI

> Source: https://docs.comfy.org/de/development/api-development/getting-an-api-key/

## Auf dieser Seite

Nach oben

  * API-Schlüssel erstellen
  * Ihre API-Schlüssel verwalten
  * Ihren API-Schlüssel verwenden



Mit Comfy entwickeln

# API-Schlüssel erhalten

Seite kopierenSeite kopieren

Erfahren Sie, wie Sie Ihren Comfy Platform API-Schlüssel für Cloud-APIs, Partner-Nodes und mehr erstellen und verwalten.

Seite kopierenSeite kopieren

Ein API-Schlüssel ist Ihr Zugangsnachweis für die Dienste von Comfy Platform, darunter:

  * [Cloud API](https://docs.comfy.org/de/development/cloud/overview): Comfy Cloud-Endpunkte programmatisch aufrufen
  * [Partner Node API Integration](https://docs.comfy.org/de/development/comfyui-server/api-key-integration): kostenpflichtige Partner-Nodes in Ihren lokalen Workflows verwenden
  * [Agent Tools / MCP](https://docs.comfy.org/de/agent-tools): über MCP eine Verbindung zu Comfy herstellen
  * [Lokal bei ComfyUI anmelden](https://docs.comfy.org/de/interface/user#logging-in-with-an-api-key): sich mit einem API-Schlüssel statt per E-Mail authentifizieren



## API-Schlüssel erstellen

1

Comfy Platform aufrufen und anmelden

Bitte rufen Sie die [Anmeldeseite der Comfy Platform](https://platform.comfy.org/login) auf und melden Sie sich mit dem entsprechenden Konto an.![Anmeldeseite der Platform aufrufen](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-1.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=c9516c73148a20ac2de9fcd5f56860c9)

2

Im Bereich API Keys auf `+ New` klicken, um einen API-Schlüssel zu erstellen

Klicken Sie im Bereich API Keys auf `+ New`, um einen API-Schlüssel zu erstellen.![API-Schlüssel erstellen](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-2.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=9e1f6dc2a5a28fbbe5074f4267dd8d14)

3

Namen für den API-Schlüssel eingeben

![Namen für den API-Schlüssel eingeben](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-3.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=112f28de30c52898bca15513706c70f2)

  1. (Erforderlich) Geben Sie den Namen des API-Schlüssels ein.
  2. Klicken Sie auf `Generate`, um ihn zu erstellen.



4

Erstellten API-Schlüssel speichern

![API-Schlüssel abrufen](https://mintcdn.com/dripart/iA0B1fSEOunjmr8W/images/interface/setting/user/user-login-api-key-4.jpg?fit=max&auto=format&n=iA0B1fSEOunjmr8W&q=85&s=223b5d1941d0d9a2f2644807b08a676f)

Da der API-Schlüssel nur direkt nach der Erstellung sichtbar ist, speichern Sie ihn bitte sofort nach dem Erstellen. Später kann er nicht mehr angezeigt werden, bewahren Sie ihn also sicher auf. Bitte geben Sie Ihren API-Schlüssel nicht an andere weiter. Sollte er einmal offengelegt worden sein, können Sie ihn löschen und einen neuen erstellen.

## Ihre API-Schlüssel verwalten

Nach der Anmeldung können Sie alle Ihre API-Schlüssel auf [platform.comfy.org](https://platform.comfy.org) anzeigen und verwalten.

  * **Vorhandene Schlüssel anzeigen** : Name und Erstellungsdatum jedes Schlüssels sehen
  * **Einen Schlüssel löschen** : Wenn ein Schlüssel kompromittiert ist oder nicht mehr benötigt wird, löschen Sie ihn sofort
  * **Weitere Schlüssel erstellen** : Sie können mehrere API-Schlüssel für verschiedene Anwendungen haben



API-Schlüssel werden bei der Erstellung nur einmal angezeigt. Speichern Sie ihn sofort an einem sicheren Ort. Wenn Sie einen Schlüssel verlieren, löschen Sie ihn und erstellen Sie einen neuen.

## Ihren API-Schlüssel verwenden

Sobald Sie einen API-Schlüssel besitzen, können Sie:

  1. **Lokal bei ComfyUI anmelden** : Gehen Sie zu **Einstellungen → Benutzer** und wählen Sie die Anmeldung „Comfy API Key“
  2. **Partner-Node-APIs aufrufen** : Fügen Sie den Schlüssel beim Senden von Workflows in `extra_data.api_key_comfy_org` ein
  3. **Cloud API nutzen** : Fügen Sie den Schlüssel in den Request-Headern für Cloud API-Endpunkte ein

Teilen Sie Ihren API-Schlüssel aus Sicherheitsgründen niemals und checken Sie ihn nicht in die Versionsverwaltung ein.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/api-development/getting-an-api-key.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/api-development/getting-an-api-key)

[Entwicklerübersicht](https://docs.comfy.org/de/development/overview)[Beispiele](https://docs.comfy.org/de/development/examples)
