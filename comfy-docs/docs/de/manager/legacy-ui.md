---
url: https://docs.comfy.org/de/manager/legacy-ui/
title: Custom Nodes mit ComfyUI-Manager verwalten (Legacy-UI) - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:32.375788+00:00
---

# Custom Nodes mit ComfyUI-Manager verwalten (Legacy-UI) - ComfyUI

> Source: https://docs.comfy.org/de/manager/legacy-ui/

## Auf dieser Seite

Nach oben

  * ComfyUI Custom Nodes verwalten
    * Nodes installieren
    * Fehlende Nodes installieren
    * Nodes aktualisieren
    * Nodes deinstallieren
  * Snapshot-Manager



Node-Verwaltung

# Custom Nodes mit ComfyUI-Manager verwalten (Legacy-UI)

Seite kopierenSeite kopieren

Legacy-Oberfläche des ComfyUI-Manager: Custom Nodes installieren, aktualisieren und deinstallieren, fehlende Nodes ergänzen, Snapshots wiederherstellen.

Seite kopierenSeite kopieren

## ComfyUI Custom Nodes verwalten

Erfahren Sie, wie Sie Custom Nodes über den Manager installieren

### Nodes installieren

1

Klicken Sie in der ComfyUI-Oberfläche auf die Schaltfläche Manager

Klicken Sie in der oberen Menüleiste auf die Schaltfläche **Manager**.![Manager button](https://mintcdn.com/dripart/H4QqpI0-Odea2uWk/images/manager/manager_button.jpg?fit=max&auto=format&n=H4QqpI0-Odea2uWk&q=85&s=e93af1b2171591cc6713a5dabdb4ea6a)

2

Wählen Sie Install Nodes aus

![Manager entry](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manager_entry.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=a278016fa7a36ed7ea6d2911c98fa0cc)

3

Durchsuchen oder suchen Sie den Node, den Sie installieren möchten

![Manager list](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manager_list.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=4dd474636f9f44bc951ee7acb69055d9)

4

Klicken Sie auf Installieren, um den Node zu installieren

![Dialog zur Node-Installation](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manager_install_node.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=b70fd2859daa7effb3f82dc29565c0cc)

  1. Bevorzugen Sie die Version **latest** , wenn verfügbar
  2. Klicken Sie auf **Select** , um den Node zu installieren



  * Versionsnummern mit Ziffern sind Versionen, die Autoren in der [Registry](https://registry.comfy.org/) veröffentlicht haben, gleichbedeutend mit stabilen Releases
  * nightly ist die neueste Version, die Autoren auf GitHub veröffentlichen, gleichbedeutend mit einer Entwicklungsversion, in der Regel nicht sicherheitsgescannt und mit instabilen Faktoren

Die Standard-Sicherheitseinstellungen von ComfyUI erlauben keine direkte Installation von **nightly** -Versionen. Details finden Sie in der [Security Policy](https://docs.comfy.org/de/manager/troubleshooting#sicherheitsrichtlinie)

5

Warten Sie, bis die Installation der Abhängigkeiten abgeschlossen ist, und starten Sie ComfyUI neu

Nach dem Klick auf Installieren übernimmt der Manager die Installation der Abhängigkeiten automatisch und fordert Sie nach Abschluss der Installation auf, ComfyUI neu zu starten![ComfyUI nach der Installation neu starten und den Browser aktualisieren](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/installation/custom_nodes/install-custom-nodes-by-manager-7.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=0d0a41967984241d0cd9f91718142abc)![ComfyUI nach der Installation neu starten und den Browser aktualisieren](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/installation/custom_nodes/install-custom-nodes-by-manager-8.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=4fabdae56e5d3dc110b9bc69a0dc78f8)

6

Prüfen Sie, ob das Plugin erfolgreich installiert wurde

Prüfen Sie nach dem Neustart im ComfyUI Manager, ob das entsprechende Plugin erfolgreich installiert wurde und ob `import failed`-Fehlermeldungen vorliegen![Prüfen, ob das Plugin erfolgreich installiert wurde](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/installation/custom_nodes/install-custom-nodes-by-manager-9.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=c1d9fa38bbfe862ae661177e2948599c)

### Fehlende Nodes installieren

Fehlende Nodes sind eine häufige Situation beim Laden von Workflows. In der Regel gibt es zwei Arten von fehlenden Nodes:

  1. Fehlender Core-Node: Die ComfyUI-Version ist nicht die neueste Version. Informationen zum Aktualisieren finden Sie unter [ComfyUI aktualisieren](https://docs.comfy.org/de/installation/update_comfyui)
  2. Fehlender Custom Node: Es fehlen Custom Nodes von Drittanbietern. Zur Installation können Sie diese Anleitung verwenden

Wenn ComfyUI-Manager installiert ist und beim Importieren von Workflows Custom Nodes fehlen, werden Sie über die Informationen zu den fehlenden Nodes benachrichtigt ![Hinweis auf fehlende Nodes](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_missing_nodes-1.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=276f807577062ba0cd5017a20d2f1e69)

  1. Klicken Sie auf **Manager öffnen** , um die entsprechende Option zu aktivieren

![Hinweis auf fehlende Nodes](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_missing_nodes-2.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=4913285ef58667257877dbc51f308334) 2\. Klicken Sie im Manager-Menü auf **Fehlende Custom Nodes installieren** , um die Liste der fehlenden Nodes zu öffnen ![Hinweis auf fehlende Nodes](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_missing_nodes-3.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=6b95d711cbbb211de0d9025b4fe75eba) 3\. Sehen Sie sich die entsprechenden Nodes in der Node-Liste an und installieren Sie sie

Wenn Sie feststellen, dass die Liste der fehlenden Nodes den entsprechenden Node nicht findet, gibt es in der Regel mehrere Situationen:

  1. Der Autor des Nodes hat den Custom Node nicht in der [Registry](https://docs.comfy.org/de/registry/overview) eingereicht und registriert
  2. Der entsprechende Node ist nicht Open Source, es kann sich um einen eingeschränkten Node bestimmter Autoren oder Plattformen handeln
  3. Der ursprüngliche Autor hat die Version geändert und den entsprechenden Node gelöscht



### Nodes aktualisieren

![Node version](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_node_version.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=cd663ba4db2aa4477a2784935317b8e8)

  1. Wechseln Sie den Filter auf **Update** , um Nodes zu filtern, die in der aktuellen Node-Liste aktualisiert werden können
  2. Klicken Sie auf die Schaltfläche **Update** , um den Node zu aktualisieren



### Nodes deinstallieren

![Uninstall nodes](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manger_remove_nodes.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=5bbc0ba5314820111faa0d366cedeafc)

  1. Wählen Sie in der Node-Liste den Filter „Installiert“, um installierte Nodes in der aktuellen Node-Liste zu filtern
  2. Klicken Sie mit der rechten Maustaste auf den entsprechenden Node und wählen Sie **Deinstallieren** , um ihn zu deinstallieren



> Durch die Deinstallation des entsprechenden Nodes wird die zugehörige Installation der Abhängigkeiten nicht entfernt

Weitere Methoden zum Installieren von Plugins finden Sie im folgenden Artikel

## Custom Nodes installieren

Erfahren Sie, wie Sie Custom Nodes manuell installieren

## Snapshot-Manager

Snapshots speichern Ihren aktuellen Installationsstatus und ermöglichen die Wiederherstellung eines früheren Zustands. ![Snapshot-Manager](https://raw.githubusercontent.com/ltdrdata/ComfyUI-extension-tutorials/Main/ComfyUI-Manager/images/snapshot.jpg) Snapshots werden automatisch gespeichert, wenn Sie **Save snapshot** drücken oder **Update All** verwenden. Snapshot-Dateien werden hier gespeichert: `<USER_DIRECTORY>/default/ComfyUI-Manager/snapshots` Zum Wiederherstellen: Öffnen Sie den Snapshot-Manager, wählen Sie einen Snapshot aus und drücken Sie **Restore**.

Die Wiederherstellung wird beim nächsten Start von ComfyUI wirksam. Für Custom Nodes, die nicht über Git verwaltet werden, ist die Snapshot-Unterstützung unvollständig.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/manager/legacy-ui.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/manager/legacy-ui)

[Neue UI](https://docs.comfy.org/de/manager/pack-management)[Konfiguration](https://docs.comfy.org/de/manager/configuration)
