---
url: https://docs.comfy.org/de/interface/user/
title: Kontoverwaltung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:32.541265+00:00
---

# Kontoverwaltung - ComfyUI

> Source: https://docs.comfy.org/de/interface/user/

## Auf dieser Seite

Nach oben

  * Anforderungen an die ComfyUI-Version
  * Netzwerkanforderungen
  * Anmelden
  * Anmeldemethoden
  * Status nach der Anmeldung
  * Häufig gestellte Fragen



Konto & Credits

# Kontoverwaltung

Seite kopierenSeite kopieren

Anmelden bei ComfyUI unter Einstellungen → Benutzer per E-Mail, Google, GitHub oder API-Schlüssel. Danach erscheint Tarif & Credits unter Workspace.

Seite kopierenSeite kopieren

Die auf dieser Seite beschriebenen Einstellungen befinden sich im **In-App-Einstellungsmenü von ComfyUI**. Sie können es öffnen, indem Sie zu **Einstellungen** (Zahnrad-Symbol) navigieren oder das Tastenkürzel `Ctrl + ,` verwenden und dann die entsprechende Kategorie auswählen, um diese Optionen anzuzeigen und zu konfigurieren.

Partner-Nodes und die Cloud-Abrechnung erfordern ein angemeldetes ComfyUI-Konto. Melden Sie sich unter **Einstellungen → Benutzer** an (in der Gruppe **Allgemein**). Nach der Anmeldung erscheint **Einstellungen → Workspace → Tarif & Credits** für Guthaben und Aufladen. Siehe [Tarif & Credits](https://docs.comfy.org/de/interface/credits). Derzeit unterstützen wir die folgenden Anmeldemethoden:

  * E-Mail-Anmeldung
  * Google-Anmeldung
  * GitHub-Anmeldung
  * API-Schlüssel-Anmeldung (für die Autorisierung von Websites, die nicht auf der Whitelist stehen)

Die relevanten Anforderungen an die Anmeldung und die zugehörigen Erläuterungen finden Sie in diesem Dokument.

## Anforderungen an die ComfyUI-Version

Möglicherweise benötigen Sie mindestens [ComfyUI v0.3.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.3.30), um das Kontosystem zu verwenden. Stellen Sie sicher, dass die entsprechende Frontend-Version mindestens `1.17.11` beträgt. Manchmal schlägt die Installation des Frontends fehl und es fällt auf eine ältere Version zurück. Prüfen Sie deshalb bitte unter `Settings` -> `About`, ob die Frontend-Version größer als `1.17.11` ist. In einigen Regionen können Netzwerkbeschränkungen den normalen Zugriff auf die Login-API verhindern, was zu Timeouts oder Fehlern führt. **Stellen Sie vor der Anmeldung sicher, dass Ihr Netzwerkumfeld den Zugriff auf die entsprechende API nicht einschränkt** , und vergewissern Sie sich, dass Sie auf Seiten wie Google oder GitHub zugreifen können.

Da wir uns weiterhin in einer Phase schneller iterativer Updates befinden, können sich die zugehörigen Funktionen ändern. Sofern keine besonderen Umstände vorliegen, aktualisieren Sie bitte auf die neueste Version, um Support für die entsprechenden Funktionen zu erhalten.

## Netzwerkanforderungen

Um sich bei Ihrem ComfyUI-Konto anzumelden, müssen Sie sich in einer sicheren Netzwerkumgebung befinden:

  * Erlauben Sie den Zugriff ausschließlich von `127.0.0.1` oder `localhost` aus.
  * Die Verwendung des Parameters `--listen` für den Zugriff auf den Partner Node über ein lokales Netzwerk wird nicht unterstützt.
  * Wenn Sie ein Nicht-SSL-Zertifikat oder eine Website verwenden, die nicht mit `https` beginnt, können Sie sich möglicherweise nicht erfolgreich anmelden.
  * Auf einer Website, die nicht in unserer Whitelist aufgeführt ist, können Sie sich möglicherweise nicht anmelden (mit einem API-Schlüssel ist die Anmeldung jetzt jedoch möglich).
  * Stellen Sie sicher, dass Sie eine normale Verbindung zu unserem Dienst herstellen können (in einigen Regionen ist möglicherweise ein Proxy erforderlich).



## Anmelden

Melden Sie sich über **Einstellungen → Benutzer** an: ![ComfyUI Benutzeroberfläche](https://mintcdn.com/dripart/kl0baiKht4v1pyjS/images/interface/setting/user.jpg?fit=max&auto=format&n=kl0baiKht4v1pyjS&q=85&s=4aacfc636460e073d16ef1fdaccb0888)

## Anmeldemethoden

![user-login](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/interface/setting/user-login.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=70d1bb2128baed57bcd3d87d0744eb46) Wenn Sie sich zum ersten Mal anmelden, erstellen Sie bitte zuerst ein Konto.

## Anmelden mit einem API-Schlüssel

Für nicht auf der Whitelist stehende Websites oder LAN-Umgebungen können Sie die Anmeldung per API-Schlüssel verwenden. Eine ausführliche Anleitung finden Sie in der Dokumentation zur Kontoanmeldung.

## Status nach der Anmeldung

Nach dem Anmelden zeigt das obere Menü die Steuerung Ihres Kontos. Von dort aus können Sie das Benutzerpanel erneut öffnen, sich abmelden und in Cloud **Manage plan** öffnen (dasselbe Panel **Tarif & Credits** wie unter **Einstellungen → Workspace → Tarif & Credits**). ![user-logged](https://mintcdn.com/dripart/svxMC8DHZXobTT5E/images/interface/setting/user-logged.jpg?fit=max&auto=format&n=svxMC8DHZXobTT5E&q=85&s=82fd894f75b3cdcf9c6e029bdab62b7c) ![menu-user-logged](https://mintcdn.com/dripart/svxMC8DHZXobTT5E/images/interface/setting/menu-user-logged.jpg?fit=max&auto=format&n=svxMC8DHZXobTT5E&q=85&s=949118faed113120dd12b35bb4536075)

## Häufig gestellte Fragen

Wie ändere ich meinen Anzeigenamen oder meine E-Mail-Adresse?

Die Zeilen **Name** , **Email** und **Provider** unter **Einstellungen → Benutzer** sind schreibgeschützt. Sie zeigen die Daten an, die Ihr angemeldetes Konto zurückliefert, und das Panel bietet kein Feld, um sie zu bearbeiten.

  * **Anmeldung über Google oder GitHub** : Name und E-Mail-Adresse stammen aus dem Profil des jeweiligen Anbieters. Aktualisieren Sie sie dort und melden Sie sich anschließend ab und erneut an, damit das Panel die neuen Werte anzeigt.
  * **Registrierung per E-Mail** : Für das Konto ist kein Name hinterlegt, daher zeigt **Name** den Wert **Not set** an. Das Panel bietet derzeit keine Möglichkeit, einen Namen hinzuzufügen oder zu ändern.
  * **E-Mail-Adresse** : Sie bleibt die Adresse, mit der Sie sich registriert haben, oder die Adresse, die der Anbieter zurückliefert. Sie kann innerhalb der App nicht geändert werden.



Gibt es Einschränkungen bei den Geräten für die Anmeldung?

Wir schränken die Geräte für die Anmeldung nicht ein. Sie können sich bei Ihrem Konto auf jedem Gerät anmelden. Beachten Sie jedoch, dass andere Geräte auf Ihre Kontoinformationen zugreifen können; melden Sie sich deshalb nicht auf öffentlichen Geräten bei Ihrem Konto an.

Wie melde ich mich in einer LAN-Umgebung an?

Derzeit wird in einer LAN-Umgebung nur die Anmeldung mit API-Schlüssel unterstützt. Wenn Sie über ein LAN auf ComfyUI-Dienste zugreifen, melden Sie sich bitte mit einem API-Schlüssel an.

Warum kann ich mich auf manchen Websites nicht anmelden?

Unser Anmeldedienst verwendet eine Whitelist, daher ist eine Anmeldung bei ComfyUI, das auf manchen Servern bereitgestellt ist, möglicherweise nicht möglich. In diesem Fall hilft Ihnen die Anmeldung mit API-Schlüssel weiter.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/user.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/user)

[Über](https://docs.comfy.org/de/interface/settings/about)[Credits](https://docs.comfy.org/de/interface/credits)
