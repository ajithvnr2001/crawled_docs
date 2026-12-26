---
url: https://docs.comfy.org/de/agent-tools/in-app-agent-skills/
title: Comfy Agent Skills - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-26T14:00:35.985853+00:00
---

# Comfy Agent Skills - ComfyUI

> Source: https://docs.comfy.org/de/agent-tools/in-app-agent-skills/

## Auf dieser Seite

Nach oben

  * Was ist ein persönlicher Skill?
  * Skill im Chat erstellen
  * Skills im Agent-Panel verwalten
  * Skill-Felder
  * Größenbeschränkungen
  * Skill verwenden
  * Skill aktualisieren oder löschen
  * Vorhandene Skill-Datei speichern
  * Öffentliche Skills verwenden
  * Integrierte Guidance und Coding-Agent-Skills



Comfy Agent

# Comfy Agent Skills

Seite kopierenSeite kopieren

Nutzen Sie persönliche und öffentliche Skills, um Comfy Agent wiederverwendbare Anweisungen für Ihre Arbeit zu geben.

Seite kopierenSeite kopieren

## Was ist ein persönlicher Skill?

Ein persönlicher Skill ist eine wiederverwendbare Sammlung von Anweisungen für Comfy Agent. Er enthält einen Namen, eine einzeilige Beschreibung, wann er verwendet werden soll, und die Anweisungen selbst. Verwenden Sie persönliche Skills, um Anweisungen wie „quadratische Bilder erstellen“, „einen weißen Hintergrund verwenden“ oder „Node-Verbindungen vor dem Ausführen prüfen“ wiederholt zu verwenden. In Comfy Cloud werden persönliche Skills in Ihrem Konto gespeichert. Bei einem lokalen Agent werden sie als Dateien auf dem Rechner gespeichert, auf dem ComfyUI läuft. Cloud- und lokale Skills werden nicht synchronisiert. Der Agent lädt einen Skill, wenn seine Beschreibung zu Ihrer Anfrage passt oder wenn Sie ihn beim Namen nennen.

## Skill im Chat erstellen

Teilen Sie dem Agenten mit, was gespeichert werden soll, wie der Skill heißen soll und wann er verwendet werden soll:

> Speichern Sie dies als Skill namens product-shot: Wenn ich ein Produktbild anfrage, verwenden Sie einen quadratischen Canvas mit 1024 × 1024, einen neutralen grauen Hintergrund und einen Save Image Node. Validieren Sie den Workflow, bevor Sie ihn ausführen.

Der Agent speichert den Skill für zukünftige Nachrichten. Ein neuer oder aktualisierter Skill wird mit Ihrer nächsten Nachricht wirksam.

## Skills im Agent-Panel verwalten

Die Schaltfläche **Skills** in der Werkzeugleiste des Nachrichtenfelds öffnet die Liste direkt: ![Skills-Menü von Comfy Agent, geöffnet über die Schaltfläche Skills in der Werkzeugleiste des Nachrichtenfelds: 1 Schaltfläche Skills, 2 Ihre Skills, 3 Comfy-Skills, 4 Skills verwalten](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_skills_button_menu.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=1bb66c3f4269a775578f70962ff135c9)

  1. **Skills** : die Schaltfläche in der Werkzeugleiste des Nachrichtenfelds. Ihr Menü zeigt Ihre eigenen und die öffentlichen Skills.
  2. **Ihre Skills** : die Skills, die Sie gespeichert haben. Bei einer frischen Installation steht hier **No skills yet**.
  3. **Comfy-Skills** : die öffentlichen Skills, etwa **character-design** und **comfy-director**.
  4. **Skills verwalten** : öffnet die Skills-Ansicht, in der Sie Skills hinzufügen, bearbeiten und löschen können.

Das **+** -Menü im Nachrichtenfeld enthält ein Untermenü **Skills** , das dieselben Skills auflistet: ![+ Menü von Comfy Agent mit geöffnetem Skills-Untermenü: 1 Ihre Skills, 2 Comfy-Skills](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_skills_submenu.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=2ae4ac6726b2f55c1e3a56a397c536d7)

  1. **Ihre Skills** : die Skills, die Sie gespeichert haben. Bei einer frischen Installation steht hier **No skills yet**.
  2. **Comfy-Skills** : die öffentlichen Skills, etwa **character-design** und **comfy-director**.

Wählen Sie einen Eintrag, um diesen Skill an Ihre Nachricht anzuhängen. **Skills verwalten** am Ende des Untermenüs öffnet die Skills-Ansicht, in der Sie Skills hinzufügen, bearbeiten und löschen können. ![Skills-Ansicht im Agent-Panel](https://mintcdn.com/dripart/yuSpbuOUO2BIWleS/images/agent_tools/agent_skills_panel.png?fit=max&auto=format&n=yuSpbuOUO2BIWleS&q=85&s=0cb6a93d510174c2435056ccbbf1fffc) Der Name eines Skills kann nach dem Speichern nicht mehr geändert werden. Um einen Skill umzubenennen, löschen Sie ihn und fügen ihn erneut hinzu. Wenn Sie das Formular verlassen, ohne zu speichern, bleibt Ihre Eingabe auf diesem Gerät als Entwurf erhalten, bis Sie sie speichern oder verwerfen.

## Skill-Felder

Feld| Zweck| Regeln  
---|---|---  
**Name**|  Der Bezeichner, unter dem der Agent den Skill lädt.| Bis zu 64 Zeichen aus ASCII-Buchstaben, Ziffern, `.`, `_` und `-`. Der Name muss eindeutig sein, und die Namen der integrierten Skills, die immer geladen werden, sind reserviert.  
**Wann verwenden**|  Eine Zeile, die angibt, wann der Skill geladen werden soll. Sie wird mit jeder Nachricht übertragen, unabhängig davon, ob der Skill verwendet wird.| Eine einzelne Zeile mit bis zu 1.024 Zeichen. Halten Sie sie kurz.  
**Anweisungen**|  Was der Agent befolgt, sobald der Skill geladen ist.| Erforderlich.  
  
## Größenbeschränkungen

Die Liste zeigt die Größe jedes Skills in Byte. Persönliche Skills teilen sich ein Größenbudget, und das Formular lehnt einen Speichervorgang ab, der dieses überschreiten würde, und fordert Sie auf, zuerst einen Skill zu entfernen.

## Skill verwenden

Fragen Sie einen Skill über seinen Namen an:

> Verwenden Sie meinen Product-Shot-Skill, um einen Studiofoto-Workflow für einen roten Sneaker zu erstellen.

Der Agent kann außerdem automatisch einen Skill auswählen, wenn Ihre Anfrage seiner Beschreibung entspricht. Um einen Skill selbst auszuwählen, geben Sie `/` im Nachrichtenfeld ein und wählen Sie ihn im Abschnitt **Ihre Skills** oder **Comfy-Skills** des Menüs aus. ![Comfy Agent / Menü: 1 Comfy-Skills, 2 character-design](https://mintcdn.com/dripart/v88Xazxcam8csYfZ/images/agent_tools/agent_skill_slash_menu.png?fit=max&auto=format&n=v88Xazxcam8csYfZ&q=85&s=9d3975fd30de792e9908cad3f15d6bea)

  1. **Comfy-Skills** : öffentliche Skills, die Sie mit `/` anhängen können.
  2. **character-design** : Wählen Sie einen Eintrag, um diesen Skill an Ihre Nachricht anzuhängen.



## Skill aktualisieren oder löschen

Verwenden Sie denselben Skill-Namen, um seine Anweisungen zu ersetzen:

> Aktualisieren Sie meinen product-shot Skill, um einen weißen Hintergrund und einen 1536 × 1536 großen Canvas zu verwenden.

Löschen Sie einen Skill nach Namen:

> Löschen Sie meinen product-shot Skill.

## Vorhandene Skill-Datei speichern

Fügen Sie den Inhalt Ihrer `SKILL.md`-Datei in den Chat ein und bitten Sie den Agent, ihn als persönlichen Skill zu speichern. Der Agent liest den Namen und die Beschreibung aus dem Header oben in der Datei. Der gespeicherte Skill ist ab Ihrer nächsten Nachricht verfügbar.

## Öffentliche Skills verwenden

Öffentliche Skills sind geteilte Skills, die jeder verwenden kann, nicht nur die, die Sie selbst erstellt haben. Fragen Sie einen öffentlichen Skill über seinen Namen an oder beschreiben Sie, was Sie tun möchten, und der Agent verwendet ihn genauso wie einen Ihrer eigenen:

> Verwenden Sie den öffentlichen Skill product-shot für einen roten Sneaker auf einem neutralen grauen Hintergrund.

## Integrierte Guidance und Coding-Agent-Skills

Comfy Agent enthält Guidance zum Erstellen von Workflows und zur Auswahl von Modellen. Persönliche und öffentliche Skills ergänzen diese Guidance um Anweisungen für wiederkehrende Aufgaben. [Skills für Coding-Agenten](https://docs.comfy.org/de/agent-tools/skills) werden separat in Tools wie Claude Code installiert. Wenn Sie dort einen Skill installieren, wird dieser dadurch nicht zu Comfy Agent hinzugefügt. Halten Sie API-Schlüssel, Passwörter und Zugriffstoken aus Skill-Anweisungen heraus. Informationen zum Umgang mit Daten finden Sie unter [Daten und Datenschutz](https://docs.comfy.org/de/agent-tools/in-app-agent-data-privacy#skills-und-guidance).

Zuletzt geändert am 25. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/agent-tools/in-app-agent-skills.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/agent-tools/in-app-agent-skills)

[Loslegen](https://docs.comfy.org/de/agent-tools/in-app-agent-installation)[Daten und Datenschutz](https://docs.comfy.org/de/agent-tools/in-app-agent-data-privacy)
