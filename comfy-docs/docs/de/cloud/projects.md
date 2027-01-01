---
url: https://docs.comfy.org/de/cloud/projects/
title: Comfy Cloud Projects: Projekte im Editor wechseln und verwalten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-01T15:40:27.494125+00:00
---

# Comfy Cloud Projects: Projekte im Editor wechseln und verwalten - ComfyUI

> Source: https://docs.comfy.org/de/cloud/projects/

## Auf dieser Seite

Nach oben

  * Was ein Projekt ist
  * Projekt wechseln
  * Projekt erstellen
  * Projekt verwalten
  * Was in einem Projekt geschieht
  * FAQ



Cloud-exklusiv

# Comfy Cloud Projects: Projekte im Editor wechseln und verwalten

Seite kopierenSeite kopieren

Projekte in Comfy Cloud wechseln, erstellen und verwalten: Workflows, Läufe und Assets, Rollen, Limits und Grenzen.

Seite kopierenSeite kopieren

Dies ist eine Funktion von **Comfy Cloud** und nur in der Cloud-Version verfügbar. Mehr über Comfy Cloud erfahren Sie unter [Comfy Cloud](https://docs.comfy.org/de/get_started/cloud).

**Vorschau.** Projects erfordert einen Team- oder Enterprise-Plan, bei dem Projects für den Workspace aktiviert ist. Das Verhalten kann sich vor der allgemeinen Verfügbarkeit ändern.

## Was ein Projekt ist

Ein Projekt bündelt die Arbeit, die Sie in einem Workspace erledigen. Seine Workflows, Aufträge, Ausgänge und hochgeladenen Dateien bleiben zusammen, und ein Lauf sieht nur Assets aus dem Projekt, in dem er ausgeführt wird. Jeder Workspace hat ein Standardprojekt, das als **Project** mit dem Badge **Default** angezeigt wird. Arbeit, die Sie erledigt haben, bevor es Projects gab, bleibt dort erhalten. Wenn Sie ein Projekt statt im Editor über die SDKs oder die CLI auswählen möchten, lesen Sie [Projects](https://docs.comfy.org/de/development/api-development/projects).

## Projekt wechseln

Der Projektwechsler befindet sich links neben den Workflow-Tabs. Klicken Sie auf den Projektnamen und wählen Sie dann ein Projekt aus oder tippen Sie, um zu suchen. ![Der geöffnete Projektwechsler mit dem Standardprojekt und einem zweiten Projekt](https://mintcdn.com/dripart/vC-eTCUC23Sr0OEV/images/cloud/projects/project-switcher.png?fit=max&auto=format&n=vC-eTCUC23Sr0OEV&q=85&s=319f41ba09d7badd99aad1206d97f5a5) Wenn geöffnete Workflows ungespeicherte Änderungen enthalten, fragt Comfy Cloud vor dem Wechseln nach: **Speichern und wechseln** behält sie, **Ohne Speichern wechseln** verwirft sie. Geöffnete Tabs bleiben bei jedem Projekt, sodass beim Zurückkehren zu einem Projekt die dort offen gelassenen Tabs wiederhergestellt werden. ![Der Dialog zum Speichern vor dem Wechsel mit Speichern und wechseln und Ohne Speichern wechseln](https://mintcdn.com/dripart/vC-eTCUC23Sr0OEV/images/cloud/projects/switch-unsaved-workflows.png?fit=max&auto=format&n=vC-eTCUC23Sr0OEV&q=85&s=0822eb25d979c68bf62089b4cc11af1c)

## Projekt erstellen

Sie starten über **Create project** unten im Projektwechsler. Im Dialog legen Sie Folgendes fest:

  * **Name** und **Beschreibung**. Lassen Sie den Namen leer, um **Untitled 1** , **Untitled 2** usw. zu erhalten.
  * **Mitglieder** : Wählen Sie Workspace-Mitglieder aus und weisen Sie jedem **Project admin** , **Editor** oder **Viewer** zu. Alle Personen mit Zugriff auf das Projekt können dort hochgeladene oder erzeugte Medien sehen, und Workspace-Inhaber können die Assets des Projekts sehen.
  * **Run on** : **Comfy cloud** nutzt die gemeinsam genutzte Cloud-Infrastruktur, während **Own machines only** die Ausführungen des Projekts auf Ihren eigenen Rechnern belässt.



## Projekt verwalten

Fahren Sie mit der Maus über ein Projekt im Projektwechsler und klicken Sie auf den Pfeil, der erscheint, um es auf der Comfy-Plattform zu öffnen. Projektdetails, Mitglieder und Rollen werden dort verwaltet.

## Was in einem Projekt geschieht

  * Das Veröffentlichen ist in einem Projekt nicht verfügbar. Wechseln Sie zum Standardprojekt, bevor Sie veröffentlichen ([Workflow veröffentlichen](https://docs.comfy.org/de/cloud/publish-workflow)).
  * Um einen Workflow in ein anderes Projekt zu kopieren, verwenden Sie **Copy to project…** im Workflows-Panel. Das Original bleibt, wo es ist.
  * Das Löschen eines Workflows in einem Projekt kann rückgängig gemacht werden: Kontaktieren Sie den Support innerhalb von 30 Tagen, um ihn wiederherzustellen.
  * Ein Projekt ist schreibgeschützt, wenn es eingefroren ist und wenn der Workspace-Plan keine Projekte mehr umfasst. Sie können die Arbeit öffnen, aber nicht bearbeiten oder ausführen.

![Der Dialog zum Löschen eines Workflows in einem Projekt mit dem Hinweis zur Wiederherstellung innerhalb von 30 Tagen](https://mintcdn.com/dripart/vC-eTCUC23Sr0OEV/images/cloud/projects/delete-workflow.png?fit=max&auto=format&n=vC-eTCUC23Sr0OEV&q=85&s=b81bd4792b3fa99ed933f9ee98b5909b)

## FAQ

Warum gibt es keinen Projektwechsler?

Projects erfordert einen Team- oder Enterprise-Tarif und muss für den Workspace aktiviert sein. In anderen Tarifen zeigt der Editor keinen Wechsler an, und jede Ausführung landet im Standardprojekt des Workspace.

Löscht das Wechseln zwischen Projekten irgendetwas?

Nein. Jedes Projekt behält seine eigenen Workflows, Aufträge und Assets. Durch den Wechsel ändert sich nur, welches Projekt Sie sehen.

Kann ich einen Workflow in ein anderes Projekt verschieben?

Ja, mit **Copy to project…** im Workflows-Bereich. Der Workflow wird kopiert, das Original bleibt daher in seinem Projekt.

Warum kann ich kein Projekt erstellen?

Der Tarif legt fest, wie viele Projekte der Workspace aktiv halten kann. Beim Erreichen des Limits bietet der Dialog ein Upgrade an. Ein Workspace, dessen Tarif keine Projekte umfasst, kann keine erstellen.

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/cloud/projects.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/cloud/projects)

[Workspaces](https://docs.comfy.org/de/cloud/workspace)[API-Schlüssel & Secrets](https://docs.comfy.org/de/cloud/api-keys-and-secrets)
