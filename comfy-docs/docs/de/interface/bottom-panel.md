---
url: https://docs.comfy.org/de/interface/bottom-panel/
title: Unteres Panel - Tastenk\u00fcrzel, Protokolle und Terminal - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:30.812116+00:00
---

# Unteres Panel - Tastenkürzel, Protokolle und Terminal - ComfyUI

> Source: https://docs.comfy.org/de/interface/bottom-panel/

## Auf dieser Seite

Nach oben

  * Unteres Panel öffnen
  * Shortcuts-Tabs
  * Logs (selbst gehostet und Desktop)
  * Terminal (nur Desktop)
  * Verwandte Seiten



Untere Leiste & Hilfe

# Unteres Panel - Tastenkürzel, Protokolle und Terminal

Seite kopierenSeite kopieren

Das untere Panel zeigt Tastenkürzel (Grundlagen, Ansichtssteuerung), Runtime-Protokolle auf Nicht-Cloud-Builds und ein Terminal nur in der Desktop-App.

Seite kopierenSeite kopieren

Das untere Panel ist eine angedockte Workspace-Leiste unter dem Canvas. Es enthält Tabs mit Tastenkürzel-Referenzen in jedem Build, einen **Logs** -Stream bei selbst gehosteten und Desktop-Builds sowie ein **Terminal** ausschließlich in der Desktop-App. Comfy Cloud registriert keine Terminal-Tabs; Shortcuts funktionieren weiterhin. ![Das untere Panel, geöffnet im Tab Shortcuts, mit der Liste Grundlagen](https://mintcdn.com/dripart/cWths51SAUr51YVL/images/interface/bottom-panel/bottom_panel_shortcuts.png?fit=max&auto=format&n=cWths51SAUr51YVL&q=85&s=9f77fbce04f73687e6be12b1b82a12d9) ![Der Tab Logs, der die Runtime-Ausgabe des ComfyUI-Prozesses bei einer selbst gehosteten Installation streamt](https://mintcdn.com/dripart/cWths51SAUr51YVL/images/interface/bottom-panel/bottom_panel_logs.png?fit=max&auto=format&n=cWths51SAUr51YVL&q=85&s=18ba948694f1bb8e6a75f43bfe657206)

## Unteres Panel öffnen

Sie können das untere Panel auf verschiedene Weise öffnen:

  * **Shortcuts** : Klicken Sie auf das Tastatur-Symbol unten in der linken Seitenleiste (`Workspace.ToggleBottomPanel.Shortcuts`, Standard `Ctrl` \+ `Shift` \+ `K`). Damit wird gezielt das Shortcuts-Panel umgeschaltet.
  * **Konsolen-/Terminal-Panel** (nicht Cloud): Klicken Sie auf das Terminal-Symbol unten in der linken Seitenleiste. Damit wird **Unteres Panel ein-/ausblenden** ausgeführt; bevorzugt wird das Terminal-Panel, wenn Logs-/Terminal-Tabs geladen sind, andernfalls wird auf Shortcuts zurückgegriffen.
  * **View** -Menü: **Unteres Panel** (`Workspace.ToggleBottomPanel`).
  * **Logs-Tastenkürzel** (nicht Cloud): Standard `Ctrl` \+ ``` schaltet den Tab Logs um (`Workspace.ToggleBottomPanelTab.logs-terminal`).

Das Panel ist ausgeblendet, solange der [Fokusmodus](https://docs.comfy.org/de/interface/canvas-controls) aktiv ist.

## Shortcuts-Tabs

Shortcuts registriert zwei Tabs im **Shortcuts** -Panel:

  * **Grundlagen** : gängige Tastenkürzel für Bearbeitung und Warteschlange.
  * **Ansichtssteuerung** : Tastenkürzel für Navigation und Ansicht.

Diese Panels spiegeln dieselben Befehls- und Tastenkürzel-Daten wider, die Sie unter Einstellungen → Tastenkürzel anpassen können. Die vollständige, bearbeitbare Liste finden Sie unter [Shortcuts](https://docs.comfy.org/de/interface/shortcuts).

## Logs (selbst gehostet und Desktop)

Bei Nicht-Cloud-Builds streamt ein Tab **Logs** die Runtime-Protokollausgabe des ComfyUI-Prozesses. Nutzen Sie ihn beim Debuggen von Custom Nodes, Serverfehlern oder Backend-Meldungen, ohne zu einem externen Terminal wechseln zu müssen. Standard-Tastenkürzel: `Ctrl` \+ ```.

## Terminal (nur Desktop)

In der **Desktop** -App wird neben Logs ein Tab **Terminal** (Befehlsterminal) registriert. Er bietet Desktop-Nutzern eine Shell innerhalb der App. Er wird weder in reinen Browser-Sitzungen mit Selbst-Hosting noch in Comfy Cloud registriert. ![Der Tab Terminal in der Desktop-App mit einer Shell innerhalb der App neben Logs](https://mintcdn.com/dripart/cWths51SAUr51YVL/images/interface/bottom-panel/bottom_panel_terminal.png?fit=max&auto=format&n=cWths51SAUr51YVL&q=85&s=90f43833f6f52001db479d6cac56f88e) Cloud-Builds überspringen die Registrierung von Logs und Terminal vollständig; nur Shortcuts bleibt.

## Verwandte Seiten

  * [Shortcuts](https://docs.comfy.org/de/interface/shortcuts)
  * [Canvas-Steuerung](https://docs.comfy.org/de/interface/canvas-controls) (der Fokusmodus blendet dieses Panel aus)
  * [Hilfe-Center](https://docs.comfy.org/de/interface/help-center)
  * [Benutzeroberfläche im Überblick](https://docs.comfy.org/de/interface/overview)



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/bottom-panel.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/bottom-panel)

[Nodes 2.0](https://docs.comfy.org/de/interface/nodes-2)[Hilfe-Center](https://docs.comfy.org/de/interface/help-center)
