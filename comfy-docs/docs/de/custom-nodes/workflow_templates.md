---
url: https://docs.comfy.org/de/custom-nodes/workflow_templates/
title: Workflow-Vorlagen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:54.933213+00:00
---

# Workflow-Vorlagen - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/workflow_templates/

## Auf dieser Seite

Nach oben

  * Beispiel



Verpacken & Veröffentlichen

# Workflow-Vorlagen

Seite kopierenSeite kopieren

Erfahren Sie, wie Sie mit dem Verzeichnis example_workflows Beispiel-Workflows und Thumbnails für den Vorlagen-Browser in Ihre Custom Nodes einbinden.

Seite kopierenSeite kopieren

Wenn Sie Beispiel-Workflow-Dateien für Ihre Custom Nodes haben, kann ComfyUI diese dem Benutzer im Vorlagen-Browser (`Workflow`/`Browse Templates`-Menü) anzeigen. Workflow-Vorlagen sind eine großartige Möglichkeit, Benutzer bei den ersten Schritten mit Ihren Nodes zu unterstützen. Als Node-Entwickler müssen Sie lediglich einen Ordner `example_workflows` erstellen und die `json`-Dateien dort ablegen. Optional können Sie `jpg`-Dateien mit demselben Namen ablegen, die als Thumbnail der Vorlage angezeigt werden. Intern stellt ComfyUI diese Dateien statisch bereit, zusammen mit einem Endpoint (`/api/workflow_templates`), der die Sammlung der Workflow-Vorlagen zurückgibt.

Die folgenden Ordnernamen werden ebenfalls akzeptiert, wir empfehlen jedoch weiterhin `example_workflows`:

  * workflow
  * workflows
  * example
  * examples



## Beispiel

Im Verzeichnis `ComfyUI-MyCustomNodeModule/example_workflows/`:

  * `My_example_workflow_1.json`
  * `My_example_workflow_1.jpg`
  * `My_example_workflow_2.json`

In diesem Beispiel zeigt der Vorlagen-Browser von ComfyUI eine Kategorie namens `ComfyUI-MyCustomNodeModule` mit zwei Einträgen, von denen einer ein Thumbnail hat. Ein Beispiel aus der Praxis finden Sie im [example_workflows-Ordner von ComfyUI-Impact-Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack/tree/Main/example_workflows).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/workflow_templates.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/workflow_templates)

[Node-Dokumentation](https://docs.comfy.org/de/custom-nodes/help_page)[Subgraph-Blueprints](https://docs.comfy.org/de/custom-nodes/subgraph_blueprints)
