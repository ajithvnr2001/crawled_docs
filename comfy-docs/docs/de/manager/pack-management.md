---
url: https://docs.comfy.org/de/manager/pack-management/
title: Custom Nodes mit ComfyUI-Manager verwalten (neue UI) - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:32.620811+00:00
---

# Custom Nodes mit ComfyUI-Manager verwalten (neue UI) - ComfyUI

> Source: https://docs.comfy.org/de/manager/pack-management/

## Auf dieser Seite

Nach oben

  * Überblick über die neue UI
  * Node-Verwaltung
    * Nodes durchsuchen
    * Nodes installieren
    * Nodes aktualisieren
    * Fehlende Nodes finden
    * Nodes deinstallieren
  * Häufige Fragen



Node-Verwaltung

# Custom Nodes mit ComfyUI-Manager verwalten (neue UI)

Seite kopierenSeite kopieren

Neue ComfyUI-Manager-Oberfläche: Node-Pakete filtern, Custom Nodes installieren, aktualisieren, deinstallieren und fehlende Nodes finden.

Seite kopierenSeite kopieren

Wenn Sie die neue UI nicht verwenden, lesen Sie den Abschnitt [Zwischen neuer und alter UI wechseln](https://docs.comfy.org/de/manager/install), um zu erfahren, wie Sie wechseln.

## Überblick über die neue UI

![Neue UI](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_labeled.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=b169a5dbcb0607bf29e499278a901dc2)

  1. **Linke Seitenleiste (Filter)** : Installierte Nodes, Nodes im Workflow, fehlende Nodes, aktualisierbare Nodes usw. filtern.
  2. **Obere Suchleiste** : Node-Pakete (Node Pack) oder einzelne Nodes (Node) durchsuchen; den Suchtyp über das Dropdown „Filter“ wechseln
  3. **Rechtes Detailfenster** : Klicken Sie auf einen Node, um detaillierte Informationen wie Beschreibung, Aktivierungsstatus, Versionsinformationen usw. anzuzeigen. Der Tab „Description“ enthält Informationen zum Repository, und der Tab „Nodes“ zeigt eine Vorschau aller Nodes



## Node-Verwaltung

Erfahren Sie, wie Sie mit dem neuen ComfyUI Manager Custom Nodes verwalten

### Nodes durchsuchen

![Filter](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_filter.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=39b734a9514bce3d14ec83ff053f2c99) Der Manager unterstützt die getrennte Suche nach Node-Paketen und einzelnen Nodes. Wie oben gezeigt, können Sie den Suchtyp wechseln, indem Sie den Filter umschalten.

  * Node Pack: Ein vollständiges Custom-Node-Paket
  * Individual Node: Einzelne Nodes innerhalb von Node-Paketen durchsuchen



### Nodes installieren

![Nodes installieren](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_install_pack.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=7968ebd2eb538909882c4b2f2efdf83d)

  1. Wählen Sie die entsprechende Node-Karte aus
  2. Klicken Sie in den aufgeklappten Node-Informationen auf **Install**
  3. Oder wählen Sie in **Version** eine bestimmte Version aus, um sie zu installieren



### Nodes aktualisieren

Unter dem Filter **Update available** können Sie in der aktuellen Node-Liste Nodes herausfiltern, für die Updates verfügbar sind ![Nodes aktualisieren](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_update_pack.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=439f256ae789bbfee69e81ff0a87dfb9)

  1. Aktualisierbare Nodes zeigen einen Pfeil als Update-Indikator an
  2. Wählen Sie in **Version** eine bestimmte Version aus
  3. Klicken Sie nach der Versionsauswahl auf die Schaltfläche **Update** , um zu aktualisieren



### Fehlende Nodes finden

![Fehlende Nodes finden](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_missing_packs_prompt.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=48daeed1ac09b0f725dc311be5c60871) Wenn Ihr ComfyUI Manager korrekt installiert ist, erscheint beim Laden eines Workflows mit fehlenden Nodes ein Prompt

  1. Sie können **Install All** wählen, um alle Nodes auf einmal zu installieren
  2. Oder Sie wählen **Manager öffnen** , um den Manager zu öffnen und die Details vor der Installation zu prüfen

![Fehlende Nodes finden](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_missing_pack.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=c800b0999e45d8f3f45ceead054a9dbc) Um fehlende Nodes in einem Workflow zu finden, wählen Sie den entsprechenden Node aus und klicken Sie dann im Vorschaufenster auf die Schaltfläche **Missing** , um fehlende Nodes zu finden

### Nodes deinstallieren

![Nodes deinstallieren](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/new_ui_uninstall_pack.jpg?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=f40ab0c5454f6646566c887db41d2559) Um einen installierten Node zu deinstallieren, wählen Sie den entsprechenden Node aus und klicken Sie dann im Vorschaufenster auf die Schaltfläche **Uninstall**

## Häufige Fragen

  1. Warum finde ich den benötigten Node nicht? Der neue Manager unterstützt nur die Installation von Nodes aus der [Registry](https://docs.comfy.org/de/registry/overview). Wenn Ihr Node nicht in der Registry registriert ist, registrieren Sie ihn bitte zuerst im Manager.
  2. Warum finde ich keine Option zur Installation über git? Aus Gründen der Sicherheit und Stabilität des ComfyUI-Nutzersystems unterstützt die neue UI die Installation von Nodes über git nicht. Wie Sie Custom Nodes manuell installieren, erfahren Sie unter [Custom Nodes manuell installieren](https://docs.comfy.org/de/installation/install_custom_node).



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/manager/pack-management.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/manager/pack-management)

[Installieren](https://docs.comfy.org/de/manager/install)[legacy UI](https://docs.comfy.org/de/manager/legacy-ui)
