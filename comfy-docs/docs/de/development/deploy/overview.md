---
url: https://docs.comfy.org/de/development/deploy/overview/
title: ComfyUI bereitstellen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:28.558005+00:00
---

# ComfyUI bereitstellen - ComfyUI

> Source: https://docs.comfy.org/de/development/deploy/overview/

## Auf dieser Seite

Nach oben

  * Aus der ComfyUI-App bereitstellen
  * Deployment aus dem Cloud-Editor ausführen
    * Standard-Deployment für einen Workspace festlegen
  * Workflows aus Ihrer Anwendung ausführen



ComfyUI bereitstellen

# ComfyUI bereitstellen

Seite kopierenSeite kopieren

Vergleichen Sie Comfy Cloud, verwaltete Comfy API-Bereitstellungen und Self-Hosting und wählen Sie so, wie Sie ComfyUI ausführen.

Seite kopierenSeite kopieren

Sie können Ihre ComfyUI Workflows auf Comfy Cloud, in Ihrer eigenen Comfy API-Bereitstellung oder auf einem Server ausführen, den Sie selbst verwalten. Comfy Cloud und Comfy API laufen auf Comfy GPUs und benötigen daher keine GPU auf Ihrem Computer. Wählen Sie die Option, die zu Ihrem Workflow passt, und beginnen Sie mit der zugehörigen Karte.

## Auf Comfy Cloud bereitstellen

Führen Sie Workflows aus Ihrem Code auf dem Standard-Build von Comfy Cloud aus oder auf einem benutzerdefinierten Build.

## Benutzerdefinierte Builds auf Comfy Cloud

Führen Sie Workflows, die eigene Custom Nodes und Modelle benötigen, im Editor von Comfy Cloud aus, mit einem Build, den Sie in Ihrem Browser erstellen.

## Deployments verwalten

Veröffentlichen Sie Build-Versionen, ändern Sie GPUs und Worker und rufen Sie ein Deployment aus Ihrer Anwendung auf.

## Selbst hosten

Führen Sie ComfyUI auf einer Maschine aus, die Sie selbst verwalten, und stellen Sie es mit `--listen` in Ihrem Netzwerk bereit.

Um eine dieser Optionen aus Ihrem eigenen Code aufzurufen, senden Sie den Workflow im [API-Format](https://docs.comfy.org/de/development/api-development/workflow-api-format).

## Aus der ComfyUI-App bereitstellen

In ComfyUI auf Ihrem Computer oder in Comfy Desktop startet die Karte **In Comfy API bereitstellen** einen Build aus dem geöffneten Workflow.

Das Veröffentlichen einer Version ist kostenlos. Wenn der Build abgeschlossen ist, zeigt die Zeile **Serverless-Build** eine Schaltfläche **Bereitstellen**. Das Bereitstellen kostet Speicher ab dem Zeitpunkt der Bereitstellung sowie GPU-Zeit, solange ein Worker läuft. Der Bereitstellungsdialog zeigt die geschätzten Kosten an, bevor Sie bestätigen.

1

Menü „Workflow-Aktionen“ öffnen

Klicken Sie in der **oberen Leiste** mit der rechten Maustaste auf den Tab des Workflows. Sie können auch auf die Schaltfläche **Workflow-Aktionen** oben links auf dem **Canvas** klicken.![Geöffnetes Menü „Workflow-Aktionen“ von einem Workflow-Tab aus, mit „In Comfy API bereitstellen“ und dem NEW-Badge unterhalb von Export \(API\)](https://mintcdn.com/dripart/oPsov_e3HUhk_xUX/images/development/deploy/deploy-to-comfy-api.png?fit=max&auto=format&n=oPsov_e3HUhk_xUX&q=85&s=8ad6bb82f3d9d29016e1cb51addbfdf3)

2

„In Comfy API bereitstellen“ auswählen

Wählen Sie **In Comfy API bereitstellen** aus. Der Eintrag ist mit **NEW** markiert. Die Karte **In Comfy API bereitstellen** wird geöffnet und zählt die Node-Pakete, Modelle und Node-Klassen, die der Workflow verwendet.![Karte „In Comfy API bereitstellen“ mit einem Produktvideo, den Anzahlen von Node-Paketen, Modellen und Node-Klassen sowie der Schaltfläche „Auf der Plattform bereitstellen“](https://mintcdn.com/dripart/oPsov_e3HUhk_xUX/images/development/deploy/deploy-api-ui.png?fit=max&auto=format&n=oPsov_e3HUhk_xUX&q=85&s=ec4345b0864c7777b8b8c11afb17ae75)

3

Auf der Developer Platform fortfahren

Klicken Sie auf **Auf der Plattform bereitstellen**. Die Developer Platform unter [platform.comfy.org](https://platform.comfy.org) wird in einem neuen Tab geöffnet.

Auf der Developer Platform erstellen Sie einen Build aus dem Workflow, veröffentlichen eine Version und stellen sie bereit. [Einen Build starten](https://docs.comfy.org/de/development/serverless/overview#einen-build-aus-comfy-desktop-einer-workflow-datei-oder-comfyui-starten) behandelt das Starten eines Builds aus einer Workflow-Datei, und [Auf Comfy Cloud bereitstellen](https://docs.comfy.org/de/development/deploy/cloud#einen-workflow-auf-einem-benutzerdefinierten-build-ausf%C3%BChren) behandelt das Aufrufen der Bereitstellung aus Ihrem Code.

## Deployment aus dem Cloud-Editor ausführen

Wie Sie ein Deployment aus dem Editor von Comfy Cloud erstellen, Ihre Workflows darauf ausführen und es stoppen oder löschen, erfahren Sie unter [Benutzerdefinierte Builds zu Comfy Cloud hinzufügen](https://docs.comfy.org/de/development/deploy/cloud-custom-builds). Der Editor von Comfy Cloud kann eines der Deployments Ihres Workspace ausführen, sodass Sie gegen dieselbe ComfyUI-Version, dieselben Custom Nodes und dieselben Modelle bauen wie der Endpunkt. Diesen Umschalter gibt es nur in Comfy Cloud; die lokale App und die Desktop-App haben ihn nicht. Der Umschalter ist die Schaltfläche in der [Run-Leiste](https://docs.comfy.org/de/interface/overview#run-leiste), links neben **Run**. Er zeigt ein Statussymbol, und sein Tooltip nennt, was dieser Browser ausführt: **Läuft auf Comfy Cloud** oder das von Ihnen gewählte Deployment. Wählen Sie ihn aus, um das Menü **Run on** zu öffnen.

  * **Comfy Cloud** verwendet den Node-Satz von Comfy und ist der Ausgangspunkt des Editors, sofern der Workspace kein Standard-Deployment hat.
  * Jede weitere Zeile ist ein Deployment im aktuellen Workspace. Die erste Zeile ist der Name des Builds oder, wenn kein Build vorhanden ist, der eigene Name des Deployments; die zweite Zeile enthält den Namen oder die Kurz-ID des Deployments mit dem Release, das es gerade ausführt. Eine Zeile, die nicht bereit ist, zeigt **Gestoppt** oder **Wird gestartet** , und jede Zeile meldet außerdem, ob dieses Deployment den geöffneten Workflow ausführen kann: **Führt diesen Workflow aus** , **Fehlende N Nodes** oder **Nicht geprüft**.
  * **Workspace-Standard verwenden** erscheint, wenn der Workspace ein Standard-Deployment hat und dieser Browser eine eigene Auswahl getroffen hat. Damit verwerfen Sie die Auswahl und laden den Workspace-Standard neu.
  * **Benutzerdefiniertes Deployment erstellen** öffnet die Developer Platform, auf der Sie ein Deployment mit Ihren eigenen Custom Nodes und Modellen einrichten.

Ein gestopptes Deployment führt keine Aufträge aus, bis es auf der Developer Platform gestartet wird, und ein startendes Deployment führt keine aus, bis es bereit ist. Der Tooltip der Schaltfläche sagt das aus. Wenn Sie ein Deployment auswählen, wird der Editor neu geladen, weil der Node-Katalog und das JavaScript der Custom Nodes beim Start des Editors festgelegt werden. Ihre geöffneten Tabs kehren nach dem Neuladen zurück, und wenn ein Workflow ungespeicherte Änderungen hat, fragt der Editor vor dem Wechsel, ob gespeichert werden soll. Workflows, die Sie danach in die Warteschlange stellen, laufen auf diesem Deployment. Ein Deployment behält seine Adresse, während sein Inhaber es auf neuere Releases umstellt, und der Umschalter bietet dann **Neu laden** an, damit der Editor die neuen Nodes übernimmt. Existiert eine Auswahl nicht mehr, fällt der Umschalter auf Comfy Cloud zurück. Um den Editor über einen Link auf einem Deployment zu öffnen, verwenden Sie `https://cloud.comfy.org/?workspace=<workspace id>&deployment=<deployment id>`. Der Link wechselt bei Bedarf zuerst zu diesem Workspace und lädt dann den Editor für das Deployment. Ein Link wird abgelehnt, wenn der Workspace keiner ist, den Sie öffnen können, oder wenn das Deployment nicht mehr existiert oder zu einem anderen Workspace gehört; der Editor führt dann weiter aus, was er zuvor ausgeführt hat. Die Schaltfläche erscheint, sobald die Deployment-Liste Ihres Workspace geladen ist, und Comfy Cloud bietet sie nur an, wenn Sie mit Ihrem Konto und nicht mit einem API-Schlüssel angemeldet sind. Ohne sie läuft der Editor auf Comfy Cloud, und Deployment-Links werden abgelehnt. Ein Workspace ohne Deployments zeigt im Menü **Dieser Workspace hat noch keine Deployments.** an.

### Standard-Deployment für einen Workspace festlegen

Workspace-Inhaber legen fest, wo Mitglieder starten:

  * **Als Workspace-Standard festlegen** erscheint, nachdem Sie ein Deployment ausgewählt haben, das noch nicht der Standard ist. Es macht dieses Deployment zum Ausgangspunkt für alle Mitglieder, die noch keines ausgewählt haben.
  * **Workspace-Standard aufheben** erscheint, solange ein Standard gesetzt ist, und führt Mitglieder ohne eigene Auswahl zurück zu Comfy Cloud.



## Workflows aus Ihrer Anwendung ausführen

Wenn ein Deployment **Bereit** ist, lesen Sie [Workflows ausführen](https://docs.comfy.org/de/development/run-workflows/overview), um es aus Ihrer Anwendung aufzurufen. Die [Comfy SDKs](https://docs.comfy.org/de/development/api-development/sdks) funktionieren mit Comfy Cloud und mit Ihren Deployments. Ein selbst gehostetes ComfyUI benötigt den [API-Proxy](https://docs.comfy.org/de/development/comfyui-server/api-proxy), um Comfy API v2 bereitzustellen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/development/deploy/overview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/development/deploy/overview)

[Beispiele](https://docs.comfy.org/de/development/examples)[Auf Comfy Cloud bereitstellen](https://docs.comfy.org/de/development/deploy/cloud)
