---
url: https://docs.comfy.org/de/registry/cicd/
title: Custom Node CI/CD - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:36.523276+00:00
---

# Custom Node CI/CD - ComfyUI

> Source: https://docs.comfy.org/de/registry/cicd/

## Auf dieser Seite

Nach oben

  * Einleitung
    * Comfy-Workflows mit GitHub Actions ausführen
    * Ergebnisse
    * Versionen über GitHub Actions veröffentlichen



Verpacken & Veröffentlichen

# Custom Node CI/CD

Seite kopierenSeite kopieren

Testen Sie ComfyUI Custom Nodes vor der Veröffentlichung: Workflows mit Comfy-Action auf GitHub Actions ausführen und Ergebnisse im CI/CD-Dashboard ansehen.

Seite kopierenSeite kopieren

## Einleitung

Wenn Sie Änderungen an Custom Nodes vornehmen, kommt es nicht selten vor, dass in Comfy oder in anderen Custom Nodes etwas kaputtgeht. Oft ist es unrealistisch, auf jedem Betriebssystem und mit unterschiedlichen PyTorch-Konfigurationen zu testen.

### Comfy-Workflows mit GitHub Actions ausführen

[Comfy-Action](https://github.com/Comfy-Org/comfy-action) ermöglicht es Ihnen, eine Comfy workflow.json-Datei auf GitHub Actions auszuführen. Es unterstützt das Herunterladen von Modellen und Custom Nodes und läuft unter Linux/Mac/Windows.

### Ergebnisse

Die Ausgabedateien werden in das [CI/CD-Dashboard](https://ci.comfy.org/) hochgeladen und können dort als letzter Schritt vor dem Commit neuer Änderungen oder der Veröffentlichung neuer Versionen des Custom Node eingesehen werden. ![ComfyCI](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/comfyci.png?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=443608968123247168b89b026ed2ae0e)

### Versionen über GitHub Actions veröffentlichen

[Publish Node Action](https://github.com/Comfy-Org/node-publish-action) veröffentlicht die Version aus Ihrer `pyproject.toml` in der Registry. Es genügt also, die Version zu erhöhen, um eine neue Veröffentlichung auszulösen. Fügen Sie Ihren Registry-Zugriffstoken als Repository-Secret mit dem Namen `REGISTRY_ACCESS_TOKEN` unter **Settings** > **Secrets and variables** > **Actions** hinzu und fügen Sie dann diesen Workflow hinzu:
    
    
    name: Publish to Comfy registry
    on:
      workflow_dispatch:
      push:
        branches:
          - main
        paths:
          - "pyproject.toml"
    
    jobs:
      publish-node:
        name: Publish Custom Node to registry
        runs-on: ubuntu-latest
        steps:
          - name: Check out code
            uses: actions/checkout@v4
          - name: Publish Custom Node
            uses: Comfy-Org/publish-node-action@main
            with:
              personal_access_token: ${{ secrets.REGISTRY_ACCESS_TOKEN }}
    

Die veröffentlichte Version ist das Feld `version` in `pyproject.toml`. Aktualisieren Sie es, bevor der Workflow läuft.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/registry/cicd.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/registry/cicd)

[Qualität & Sicherheit](https://docs.comfy.org/de/registry/standards)[pyproject.toml](https://docs.comfy.org/de/registry/specifications)
