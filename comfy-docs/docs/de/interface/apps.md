---
url: https://docs.comfy.org/de/interface/apps/
title: Apps-Seitenleiste: Paketierte Workflow-Apps - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:04.597296+00:00
---

# Apps-Seitenleiste: Paketierte Workflow-Apps - ComfyUI

> Source: https://docs.comfy.org/de/interface/apps/

## Auf dieser Seite

Nach oben

  * Apps-Panel öffnen
  * Leerzustand und Create
  * Mit Apps arbeiten
  * Wie Apps mit Workflows und Vorlagen zusammenhängen
  * Verwandte Seiten



Linke Seitenleiste

# Apps-Seitenleiste: Paketierte Workflow-Apps

Seite kopierenSeite kopieren

Die Seitenleiste „Apps“ listet paketierte Workflow-Apps (.app.json). Die lineare Ausführung finden Sie im App-Modus.

Seite kopierenSeite kopieren

Der Eintrag **Apps** wird in der linken Seitenleiste nach Assets, Node Library, Model Library und Workflows registriert. Er listet paketierte Workflow-Apps auf: gespeicherte Workflows, deren Dateiendung `.app.json` ist. Der Titel des Tabs enthält ein **Beta** -Badge. Dieser Katalog in der Seitenleiste ist nicht mit dem [App-Modus](https://docs.comfy.org/de/interface/app-mode) identisch. Der App-Modus ist die lineare, vereinfachte Ausführungsoberfläche für einen Workflow. In der Seitenleiste Apps finden und öffnen Sie paketierte Apps, erstellen einen leeren Workflow, um eine neue App zu beginnen, und verwalten diese `.app.json`-Dateien genauso wie gewöhnliche Workflows. Sie ist auch nicht die Seite **Apps** in Comfy Desktop, die fertige Tools von Comfy auflistet: siehe [Comfy Desktop Apps](https://docs.comfy.org/de/installation/desktop/usage/apps). ![Das Apps-Panel mit dem Beta-Badge, der Schaltfläche Create und den gespeicherten Apps unter Browse](https://mintcdn.com/dripart/mi41w2vL9wsVl4A1/images/desktop/usage/comfy-desktop-apps-page.png?fit=max&auto=format&n=mi41w2vL9wsVl4A1&q=85&s=607129dd81a93e1bca39fdd667965866)

## Apps-Panel öffnen

Klicken Sie auf das Symbol **Apps** in der linken Seitenleiste. Das Panel verwendet dasselbe Layout wie [Workflows](https://docs.comfy.org/de/interface/workflows): Suche, optionaler Bereich **Open** (wenn geöffnete Workflows auf Sidebar eingestellt sind), **Bookmarks** und **Browse** , aber jede Liste ist auf `.app.json`-Dateien beschränkt.

## Leerzustand und Create

Wenn noch keine Apps gespeichert sind, zeigt der Bereich Browse einen Leerzustand mit einer kurzen Meldung und einer Schaltfläche **Create app**. Wenn die Browse-Liste Ergebnisse enthält, erscheint außerdem eine Schaltfläche **Create** in der Kopfzeile des Panels. Beide Aktionen führen **New Blank Workflow** (`Comfy.NewBlankWorkflow`) aus, wodurch ein leerer Graph geöffnet wird, den Sie für den App-Modus konfigurieren und als App speichern können.

## Mit Apps arbeiten

Die Aktionen entsprechen denen des Panels Workflows für die gefilterte Liste:

  * Klicken Sie auf eine App, um sie zu öffnen.
  * Das Setzen von Lesezeichen, Umbenennen, Löschen, Duplizieren und Ziehen von Blättern funktioniert genauso wie bei gewöhnlichen Workflows.
  * Im Kontextmenü ist **Duplicate** immer verfügbar. **Insert** ist außerhalb des App-Modus verfügbar.

Um eine App tatsächlich in der vereinfachten linearen Oberfläche auszuführen, öffnen Sie sie und starten den App-Modus. Unter [App-Modus](https://docs.comfy.org/de/interface/app-mode) erfahren Sie, wie Sie Eingaben und Ausgaben erstellen, das Layout in der Vorschau anzeigen und zwischen der Graphbearbeitung und der Ansicht im App-Stil wechseln.

## Wie Apps mit Workflows und Vorlagen zusammenhängen

Bereich| Was er auflistet  
---|---  
[Workflows](https://docs.comfy.org/de/interface/workflows)| Gewöhnliche gespeicherte Graphen (und geöffnete Tabs), normalerweise `.json`  
**Apps** (diese Seite)| Paketierte Apps mit der Endung `.app.json`  
[Vorlagen](https://docs.comfy.org/de/interface/features/template)| Offizielle und Community-Startgraphen aus **Browse Templates** , nicht Ihre lokale App-Bibliothek  
  
## Verwandte Seiten

  * [App-Modus](https://docs.comfy.org/de/interface/app-mode)
  * [Workflows](https://docs.comfy.org/de/interface/workflows)
  * [Vorlagen](https://docs.comfy.org/de/interface/features/template)
  * [Benutzeroberfläche im Überblick](https://docs.comfy.org/de/interface/overview)



Zuletzt geändert am 4. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/apps.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/apps)

[Workflows](https://docs.comfy.org/de/interface/workflows)[Auftragshistorie](https://docs.comfy.org/de/interface/job-history)
