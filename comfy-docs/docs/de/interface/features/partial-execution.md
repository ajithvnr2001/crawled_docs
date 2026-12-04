---
url: https://docs.comfy.org/de/interface/features/partial-execution/
title: Teilweise Ausf\u00fchrung: Nur einen Teil Ihres Workflows in ComfyUI ausf\u00fchren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:31.160787+00:00
---

# Teilweise Ausführung: Nur einen Teil Ihres Workflows in ComfyUI ausführen - ComfyUI

> Source: https://docs.comfy.org/de/interface/features/partial-execution/

## Auf dieser Seite

Nach oben

  * Was ist teilweise Ausführung?
  * Teilweise Ausführung verwenden
  * Häufige Probleme



Funktionskomponenten

# Teilweise Ausführung: Nur einen Teil Ihres Workflows in ComfyUI ausführen

Seite kopierenSeite kopieren

Führen Sie in ComfyUI nur die benötigte Verzweigung aus: Output-Node auswählen und in der Auswahl-Toolbox auf das blaue Dreieck klicken.

Seite kopierenSeite kopieren

![Funktion Teilweise Ausführung](https://mintcdn.com/dripart/TKAcLTByYOWti7x2/images/interface/features/partial-execution/partial-execution-icon.jpg?fit=max&auto=format&n=TKAcLTByYOWti7x2&q=85&s=db3858609dd08ed7e0eb044f4cc52506) Die Funktion Teilweise Ausführung befindet sich in der Node-Auswahl-Toolbox von ComfyUI. Sie erlaubt es Ihnen, nur einen Teil Ihres Workflows auszuführen, statt alle Nodes auszuführen. Diese Funktion ist nur verfügbar, wenn der ausgewählte Node ein Output-Node ist, und erscheint, sofern verfügbar, als blaues Dreiecksymbol.

## Was ist teilweise Ausführung?

Die teilweise Ausführung lässt Sie, wie der Name schon sagt, nur einen Teil Ihres Workflows ausführen, statt alle Nodes im Workflow auszuführen. ![Teilweise Ausführung](https://mintcdn.com/dripart/TKAcLTByYOWti7x2/images/interface/features/partial-execution/partial-execution-vs-run-workflow.jpg?fit=max&auto=format&n=TKAcLTByYOWti7x2&q=85&s=ff5bc603635a642425b52527bce9b2a0) Das obige Diagramm vergleicht die teilweise Ausführung mit dem Ausführen des gesamten Workflows:

  1. Teilweise Ausführung (links): Führt nur die Verzweigung des Workflows vom Start-Node bis zum Output-Node aus.
  2. Run Workflow (rechts): Führt alle Nodes im Workflow aus.

Mit dieser Funktion können Sie gezielt bestimmte Teile Ihres Workflows ausführen, anstatt jedes Mal den gesamten Workflow laufen zu lassen.

## Teilweise Ausführung verwenden

![Anforderungen für die teilweise Ausführung](https://mintcdn.com/dripart/TKAcLTByYOWti7x2/images/interface/features/partial-execution/requirement.jpg?fit=max&auto=format&n=TKAcLTByYOWti7x2&q=85&s=3f92c45fa7c03f44af25c6b876e83069) Um die teilweise Ausführung zu nutzen, muss der aktuell ausgewählte Node ein Output-Node sein, etwa ein Preview- oder Save-Node. Erfüllt der entsprechende Node diese Bedingung, wird die Schaltfläche in der Toolbox nach der Auswahl des Nodes als blaues Dreiecksymbol angezeigt. Klicken Sie auf dieses Symbol, um den Teil des Workflows auszuführen.

## Häufige Probleme

Wenn die teilweise Ausführung den gesamten Graphen auszuführen scheint, prüfen Sie zuerst die Frontend-Version:

Warum werden alle Nodes ausgeführt, wenn Sie diese Funktion verwenden?

Stellen Sie sicher, dass Ihre ComfyUI Frontend-Version neuer als v1.23.4 ist, möglicherweise ist v1.24.x erforderlich. Der entsprechende Fehler wurde etwa mit Version 1.24.x behoben. Aktualisieren Sie ComfyUI auf die neueste Version, damit das Frontend die Anforderung erfüllt.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/features/partial-execution.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/features/partial-execution)

[Subgraph](https://docs.comfy.org/de/interface/features/subgraph)[Node-Dokumentation](https://docs.comfy.org/de/interface/features/node-docs)
