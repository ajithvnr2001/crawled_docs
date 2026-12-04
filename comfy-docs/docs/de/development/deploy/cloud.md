---
url: https://docs.comfy.org/de/development/deploy/cloud/
title: Auf Comfy Cloud bereitstellen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:28.884578+00:00
---

# Auf Comfy Cloud bereitstellen - ComfyUI

> Source: https://docs.comfy.org/de/development/deploy/cloud/

## Auf dieser Seite

Nach oben

  * Bevor Sie beginnen
  * Einen Workflow im Standard-Build ausführen
  * Einen Workflow auf einem benutzerdefinierten Build ausführen
  * Nächste Schritte



Comfy Cloud

# Auf Comfy Cloud bereitstellen

Seite kopierenSeite kopieren

Workflows mit dem Comfy SDK aus Ihrer App auf Comfy Cloud ausführen: im Standard-Build oder in einem eigenen Build mit Custom Nodes.

Seite kopierenSeite kopieren

Sie können einen Workflow, den Sie im Comfy Cloud-Editor erstellt haben, mit den [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks) aus Ihrer eigenen Anwendung heraus ausführen, etwa aus einem Backend-Dienst oder einem Batch-Skript. Comfy Cloud führt Workflows auf einem Standard-Build mit einem Standardsatz an Custom Nodes aus. Wenn ein Workflow Custom Nodes oder Modelle benötigt, die im Standard-Build nicht enthalten sind, erstellen Sie einen benutzerdefinierten Build: ein Paket Ihrer eigenen Custom Nodes und Modelle, das Comfy Cloud für Sie ausführt. Diese Seite zeigt, wie Sie einen Workflow über die API auf dem Standard-Build ausführen und anschließend denselben Code auf einen benutzerdefinierten Build ausrichten.

## Bevor Sie beginnen

Um Comfy Cloud aus Ihrem Code aufzurufen, stellen Sie sicher, dass Folgendes vorhanden ist:

  * **Ein kostenpflichtiges Comfy Cloud-Abonnement**
  * **Ein Workflow, der im Comfy Cloud-Editor ausgeführt wird** : Testen Sie ihn im Editor, bevor Sie ihn aus Ihrem Code ausführen. Wenn er Custom Nodes oder Modelle benötigt, die in der Standardversion nicht enthalten sind, [erstellen Sie zuerst einen benutzerdefinierten Build](https://docs.comfy.org/de/development/deploy/cloud-custom-builds).
  * **Python 3.10 oder neuer bzw. Node 22 oder neuer** : Das SDK, das Sie installieren, benötigt eine dieser Versionen.

Wenn Sie Comfy Cloud noch nicht verwendet haben, beginnen Sie mit [Comfy Cloud](https://docs.comfy.org/de/get_started/cloud).

## Einen Workflow im Standard-Build ausführen

Der Standard-Build führt jeden Workflow aus, der ausschließlich Custom Nodes verwendet, die Comfy Cloud unterstützt. Um einen Workflow aus Ihrem Code heraus auszuführen, erstellen Sie einen API-Schlüssel, installieren das SDK und exportieren den Workflow im API-Format.

1

API-Schlüssel erstellen

Ihre Anwendung sendet den Schlüssel bei jeder Anfrage mit. Erstellen Sie daher einen Schlüssel für Ihre Anwendung auf der Developer Platform.

  1. Melden Sie sich bei [platform.comfy.org](https://platform.comfy.org) an und klicken Sie anschließend auf **API Keys**.
  2. Klicken Sie auf **New API key** , geben Sie einen Namen ein und klicken Sie dann auf **Generate key**.
  3. Kopieren Sie den Schlüssel und bewahren Sie ihn an einem sicheren Ort auf. Die Developer Platform zeigt ihn nur einmal an.

Der Schlüssel beginnt mit `comfyui-`. Wie Sie Schlüssel verwalten, erfahren Sie unter [API-Schlüssel erhalten](https://docs.comfy.org/de/development/api-development/getting-an-api-key).

2

SDK installieren

Python

TypeScript
    
    
    pip install comfy-sdk
    
    
    
    npm i @comfyorg/sdk
    

3

Workflow im API-Format exportieren

Das SDK sendet das API-Format eines Workflows, nicht die Datei, die der Editor speichert.

  * Öffnen Sie den Workflow im Comfy Cloud Editor, wählen Sie **File** > **Export (API)** und speichern Sie die Datei als `workflow_api.json`.

Was die Datei enthält, erfahren Sie unter [Workflow-API-Format](https://docs.comfy.org/de/development/api-development/workflow-api-format).

4

Workflow ausführen

Das SDK sendet Anfragen an Comfy Cloud, sofern Sie keine andere Basis-URL festlegen. Übergeben Sie daher nur Ihren API-Schlüssel:

Python

TypeScript
    
    
    from comfy_sdk import Comfy
    
    client = Comfy(api_key="comfyui-...")
    
    wf = client.workflows.from_file("workflow_api.json")
    
    job = client.run(wf)
    for output in job.get_outputs("9"):
        output.to_file(output.name)
    
    
    
    import { Comfy } from "@comfyorg/sdk";
    
    const client = new Comfy({ apiKey: "comfyui-..." });
    
    const wf = await client.workflows.fromFile("workflow_api.json");
    
    const job = await client.run(wf);
    await job.getOutputs("9")[0].toFile("out.png");
    

  * Ersetzen Sie `"9"` durch die ID des Ausgabe-Nodes in Ihrer `workflow_api.json`.
  * `run()` wartet, bis die Aufgabe abgeschlossen ist, und anschließend schreibt der Code die Ausgaben auf die Festplatte.

Wie Sie Eingänge festlegen, den Fortschritt verfolgen und Fehler behandeln, erfahren Sie unter [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks).

## Einen Workflow auf einem benutzerdefinierten Build ausführen

Wenn Sie einen benutzerdefinierten Build bereitstellen, erhalten Sie ein Deployment mit eigener URL. Ihr Code aus dem vorherigen Abschnitt läuft auf dem Deployment, sobald Sie die Basis-URL ändern.

Ein Deployment verursacht GPU-Zeit, solange seine Worker laufen, und Speicherkosten, bis Sie es löschen. Wenn Sie mit den Tests fertig sind, stoppen oder löschen Sie es. Siehe [Bereinigen](https://docs.comfy.org/de/development/serverless/overview#clean-up).

1

Build erstellen und bereitstellen

Folgen Sie [Benutzerdefinierte Builds](https://docs.comfy.org/de/development/deploy/cloud-custom-builds), um einen Build aus Ihrem Workflow zu erstellen und bereitzustellen.

2

Deployment-URL kopieren

  1. Öffnen Sie auf der Developer Platform die Seite des Deployments.
  2. Warten Sie, bis der Status des Deployments **Bereit** lautet.
  3. Kopieren Sie unter **Run via API** die **Deployment URL**.

Eine Deployment-URL hat die Form `https://dep-<id>.run.comfy.app`.

3

Basis-URL festlegen

Legen Sie `COMFY_BASE_URL` auf die Deployment-URL fest:
    
    
    export COMFY_BASE_URL="https://dep-<id>.run.comfy.app"
    

4

Workflow ausführen

Führen Sie den Code aus Einen Workflow auf dem Standard-Build ausführen mit Ihrem API-Schlüssel aus. Das SDK sendet die Aufgabe nun an Ihr Deployment.

Um das Deployment zuerst in einem Terminal zu testen, führen Sie aus:
    
    
    comfy deploy run --deployment <deployment-id> --workflow workflow_api.json
    

## Nächste Schritte

Sobald Ihr Workflow aus Code heraus läuft, helfen Ihnen diese Seiten dabei, Eingänge und Fortschritt zu behandeln, Deployments zu verwalten und Ihre Limits zu prüfen.

## Comfy SDKs

Laden Sie Eingänge hoch, verfolgen Sie den Fortschritt von Aufträgen und senden Sie Übermittlungen sicher erneut.

## Deployments verwalten

Veröffentlichen Sie Build-Versionen, skalieren Sie Worker und rufen Sie Ihr Deployment auf.

## Nutzung und Limits

Prüfen Sie, wie Comfy Credits und parallele Aufträge in Comfy Cloud funktionieren.

## Workflows ausführen

Führen Sie denselben SDK-Code gegen selbst gehostetes ComfyUI aus.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/deploy/cloud.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/deploy/cloud)

[Übersicht](https://docs.comfy.org/de/development/deploy/overview)[Auf Comfy Cloud bereitstellen](https://docs.comfy.org/de/development/deploy/cloud)
