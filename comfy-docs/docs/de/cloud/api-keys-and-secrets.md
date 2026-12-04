---
url: https://docs.comfy.org/de/cloud/api-keys-and-secrets/
title: Comfy Cloud API-Schl\u00fcssel & Secrets: BYOK-Anbieterschl\u00fcssel - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:52.112574+00:00
---

# Comfy Cloud API-Schlüssel & Secrets: BYOK-Anbieterschlüssel - ComfyUI

> Source: https://docs.comfy.org/de/cloud/api-keys-and-secrets/

## Auf dieser Seite

Nach oben

  * Übersicht
  * Panel „Geheimnisse“ öffnen
  * Geheimnis hinzufügen
  * Geheimnisse verwalten
  * BYOK-Anbieterschlüssel
  * Zugangsdaten für private Modelle
  * FAQ



Cloud-exklusiv

# Comfy Cloud API-Schlüssel & Secrets: BYOK-Anbieterschlüssel

Seite kopierenSeite kopieren

Anbieter-API-Schlüssel in Comfy Cloud Secrets verwalten: BYOK-Schlüssel für Runway und Google Gemini für Partner-Nodes sowie Tokens für private Modelle.

Seite kopierenSeite kopieren

Dies ist eine Funktion von **Comfy Cloud** und nur in der Cloud-Version verfügbar. Mehr über Comfy Cloud erfahren Sie unter [Comfy Cloud](https://docs.comfy.org/de/get_started/cloud).

## Übersicht

**API-Schlüssel & Secrets** ist der Einstellungsbereich von Comfy Cloud, in dem Sie die Anbieter-API-Schlüssel speichern, die Comfy Cloud in Ihrem Auftrag verwendet. Geheimniswerte werden beim Speichern verschlüsselt, und der Wert selbst wird nie wieder angezeigt. Der Bereich enthält zwei Arten von Zugangsdaten:

  * **Zugangsdaten für Modellanbieter** : ein Hugging Face- oder Civitai-Token, mit dem private und gated Modelle beim Import heruntergeladen werden. Den vollständigen Importablauf finden Sie unter [Modelle importieren](https://docs.comfy.org/de/cloud/import-models).
  * **BYOK-Anbieterschlüssel** : ein Runway- oder Google Gemini-Schlüssel, damit Aufrufe von Partner-Nodes über Ihr eigenes Anbieterkonto laufen. Siehe BYOK-Anbieterschlüssel.



## Panel „Geheimnisse“ öffnen

  1. Melden Sie sich bei [Comfy Cloud](https://cloud.comfy.org) an.
  2. Öffnen Sie den Einstellungsdialog mit `Ctrl + ,` (unter macOS `Cmd + ,`) oder klicken Sie im Menü von Comfy Cloud auf **Einstellungen**.
  3. Wählen Sie in der Seitenleiste der Einstellungen **Geheimnisse** aus.

Das Panel wird für angemeldete Konten angezeigt, wenn Geheimnisse aktiviert sind. ![Der Bereich Geheimnisse im Einstellungsdialog von Comfy Cloud](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/setting_secerts-1.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=15ea8a8aeeb50da9bedc00429c9c05b1) Die Liste zeigt jedes gespeicherte Geheimnis mit seinem Namen, Anbieter, Erstellungsdatum und, sofern verfügbar, dem Datum der letzten Verwendung.

## Geheimnis hinzufügen

1

Neues Secret starten

Klicken Sie auf **Add Secret**.

2

Anbieter auswählen

Wählen Sie den Anbieter aus der Dropdown-Liste **Provider** aus. Die Liste wird von Comfy Cloud geladen, sodass später hinzugefügte Anbieter hier automatisch erscheinen. Wenn Sie einen Anbieter auswählen, wird dessen eigene Guidance angezeigt, zum Beispiel wo Sie Ihren Runway-API-Schlüssel finden oder wie Sie einen Google-Gemini-Schlüssel in Google AI Studio generieren.

3

Anmeldedatentyp auswählen

Anbieter, die mehr als eine Art von Anmeldedaten akzeptieren, zeigen eine Auswahl **Credential Type**. Die meisten Anbieter erwarten einen einzelnen API-Schlüssel als Text. Einige akzeptieren stattdessen JSON-Anmeldedaten: Fügen Sie das JSON ein oder laden Sie die Datei hoch. Diese muss ein JSON-Objekt mit bis zu 1 MB sein.

4

Secret benennen

Geben Sie einen Namen Ihrer Wahl mit bis zu 255 Zeichen ein. Namen müssen eindeutig sein, und jeder Anbieter kann jeweils ein Secret speichern.

5

Wert eingeben

Fügen Sie den Schlüssel oder die Anmeldedaten ein. Der Wert wird beim Speichern verschlüsselt und kann danach nicht mehr angezeigt werden. Behalten Sie daher eine eigene Kopie.

6

Speichern

Klicken Sie auf **Save**. Comfy Cloud kann die Anmeldedaten sofort verwenden.

![Der Dialog „Add Secret“ mit Feldern für Name, Anbieter und Secret-Wert](https://mintcdn.com/dripart/dkKbceCnXIcxFyjM/images/cloud/import_model/setting_secerts-2.png?fit=max&auto=format&n=dkKbceCnXIcxFyjM&q=85&s=b87a3c87203a4e3929ae41295281a823)

## Geheimnisse verwalten

  * **Bearbeiten** : Klicken Sie auf das Bearbeiten-Symbol eines Geheimnisses, um es umzubenennen oder seinen Wert zu ersetzen. Wenn Sie den Wert leer lassen, bleibt der aktuelle Wert erhalten. Weder der Anbieter noch der Anmeldedatentyp können nach dem Erstellen des Geheimnisses geändert werden. Um Anmeldedaten zu einem anderen Anbieter zu verschieben, löschen Sie das Geheimnis und fügen ein neues hinzu.
  * **Löschen** : Klicken Sie auf das Löschen-Symbol und bestätigen Sie. Das Löschen eines Geheimnisses ist dauerhaft und kann nicht rückgängig gemacht werden.



## BYOK-Anbieterschlüssel

Bring your own key (BYOK) führt Partner-Nodes über Ihr eigenes Anbieterkonto statt über Comfy Credits aus.

  * Für Partner-Nodes in Comfy Cloud unterstützt Comfy BYOK derzeit für **Runway** und **Google Gemini**. Weitere Anbieter können für Enterprise-Kunden auf Anfrage hinzugefügt werden.
  * BYOK wird pro Workspace aktiviert. Aufrufe von Partner-Nodes, die über Ihren eigenen Schlüssel laufen, werden direkt von dem jeweiligen Anbieter abgerechnet, statt Ihre Comfy Credits zu verbrauchen.
  * Um BYOK für einen Workspace zu aktivieren, [senden Sie eine Enterprise-Anfrage ab](https://www.comfy.org/contact).

Sobald BYOK für einen Workspace aktiviert ist, fügen Sie den API-Schlüssel des Anbieters im Secrets-Panel hinzu. Aufrufe von Partner-Nodes dieses Anbieters im Workspace laufen dann über Ihren Schlüssel.

## Zugangsdaten für private Modelle

Ein Hugging Face- oder Civitai-Token, der unter Geheimnisse gespeichert ist, wird beim Importieren eines Modells automatisch verwendet. So werden private und zugriffsbeschränkte Repositories heruntergeladen. Der Token benötigt Lesezugriff auf das Repository, aus dem Sie importieren, und es können nur `.safetensors`-Dateien importiert werden. Den schrittweisen Ablauf, die unterstützten Modellordner und die Importlimits finden Sie unter [Modelle importieren](https://docs.comfy.org/de/cloud/import-models).

Das Panel Geheimnisse speichert Zugangsdaten für Drittanbieter. Es ist von Ihrem Comfy API-Schlüssel getrennt, der Aufrufe der Comfy Cloud API authentifiziert. Siehe [API-Schlüssel erhalten](https://docs.comfy.org/de/development/api-development/getting-an-api-key).

## FAQ

Verbraucht die Verwendung meines eigenen Schlüssels trotzdem Comfy-Credits?

Nein. Aufrufe von Partner-Nodes, die mit Ihrem eigenen BYOK-Schlüssel laufen, werden direkt von diesem Anbieter abgerechnet und verbrauchen daher keine Comfy-Credits.

Welche Anbieter kann ich mit BYOK nutzen?

Für Partner-Nodes in Comfy Cloud derzeit Runway und Google Gemini. Weitere Anbieter können für Enterprise-Kunden auf Anfrage über das [Formular für Enterprise-Anfragen](https://www.comfy.org/contact) hinzugefügt werden.

Wie aktiviere ich BYOK für meinen Workspace?

BYOK wird pro Workspace aktiviert. [Senden Sie eine Enterprise-Anfrage ab](https://www.comfy.org/contact), wir richten es für Sie ein; anschließend fügen Sie Ihren Anbieter-Schlüssel im Secrets-Panel hinzu.

Kann ich einen Secret-Wert nach dem Speichern lesen?

Nein. Secrets werden verschlüsselt, und der gespeicherte Wert wird nie an die Oberfläche zurückgegeben. Speichern Sie daher Ihre eigene Kopie des Schlüssels. Sie können den Wert jederzeit mit **Edit** ersetzen oder das Secret löschen und ein neues hinzufügen.

Warum kann ich keinen zweiten Schlüssel für denselben Anbieter hinzufügen?

Jeder Anbieter hat genau ein Secret. Fügen Sie den neuen Schlüssel hinzu, indem Sie das vorhandene Secret für diesen Anbieter bearbeiten, oder löschen Sie es zuerst, wenn Sie einen separaten Eintrag wünschen.

Warum lässt sich mein Credential nicht speichern?

Häufige Ursachen sind ein fehlender Name, ein Name mit mehr als 255 Zeichen, ein Name, der bereits verwendet wird, oder ein Anbieter, der schon ein Secret hat. Bei einem JSON-Credential muss der Inhalt als JSON-Objekt parsbar sein und innerhalb von 1 MB bleiben.

Mein Token ist gespeichert, aber der Import des privaten Modells schlägt weiterhin fehl. Was nun?

Prüfen Sie, ob das Token Lesezugriff auf genau das Repository hat, aus dem Sie importieren. Ein Token ohne Zugriff auf ein privates oder geschütztes Repository kann dieses nicht herunterladen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/cloud/api-keys-and-secrets.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/cloud/api-keys-and-secrets)

[Workspaces](https://docs.comfy.org/de/cloud/workspace)[Workflows teilen](https://docs.comfy.org/de/cloud/share-workflow)
