---
url: https://docs.comfy.org/de/custom-nodes/subgraph_blueprints/
title: Subgraph-Blueprints - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:54.896415+00:00
---

# Subgraph-Blueprints - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/subgraph_blueprints/

## Auf dieser Seite

Nach oben

  * Beispiel
  * Eine Subgraph-JSON-Datei erstellen
  * Siehe auch



Verpacken & Veröffentlichen

# Subgraph-Blueprints

Seite kopierenSeite kopieren

Bündeln Sie wiederverwendbare Node-Gruppen als Subgraph-Blueprints für Ihre Custom Nodes, damit Benutzer sie über das Subgraph-Menü hinzufügen können.

Seite kopierenSeite kopieren

Wenn Sie wiederverwendbare Subgraph-Komponenten besitzen, die zu Ihren Custom Nodes gehören, kann ComfyUI diese Benutzern als globale Subgraph-Blueprints zur Verfügung stellen. Mit Subgraph-Blueprints können Benutzer vorgefertigte Node-Gruppen schnell über das Subgraph-Menü hinzufügen. Als Node-Entwickler müssen Sie lediglich einen Ordner `subgraphs` in Ihrem Custom-Node-Verzeichnis anlegen und die `.json`-Dateien dort ablegen. Im Hintergrund durchsucht ComfyUI alle Custom-Node-Verzeichnisse nach Subgraph-Dateien und stellt sie über den API-Endpunkt `/global_subgraphs` bereit.

## Beispiel

Im Verzeichnis `ComfyUI-MyCustomNodeModule/subgraphs/`:

  * `My_upscale_subgraph.json`
  * `My_effects_subgraph.json`

In diesem Beispiel zeigt der Subgraph-Browser von ComfyUI Blueprints aus `ComfyUI-MyCustomNodeModule` an, die Benutzer ihren Workflows hinzufügen können.

## Eine Subgraph-JSON-Datei erstellen

Subgraph-JSON-Dateien verwenden dasselbe Format wie Workflow-JSON-Dateien. Der einfachste Weg, eine zu erstellen:

  1. Bauen Sie Ihren Subgraph in ComfyUI
  2. Wählen Sie die Nodes aus, die Sie einbeziehen möchten
  3. Wandeln Sie sie in einen Subgraph um
  4. Exportieren Sie den Subgraph als JSON
  5. Legen Sie die JSON-Datei in Ihrem Ordner `subgraphs/` ab



## Siehe auch

  * [Subgraphs (Benutzerhandbuch)](https://docs.comfy.org/de/interface/features/subgraph) – Wie Benutzer mit Subgraphs arbeiten
  * [Subgraph-Entwicklerhandbuch](https://docs.comfy.org/de/custom-nodes/js/subgraphs) – Entwicklung von Frontend-Erweiterungen für Subgraphs
  * [Workflow-Vorlagen](https://docs.comfy.org/de/custom-nodes/workflow_templates) – Beispiel-Workflows zu Ihren Custom Nodes hinzufügen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/subgraph_blueprints.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/subgraph_blueprints)

[Workflow-Vorlagen](https://docs.comfy.org/de/custom-nodes/workflow_templates)[Registry-Übersicht](https://docs.comfy.org/de/registry/overview)
