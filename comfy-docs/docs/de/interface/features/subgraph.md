---
url: https://docs.comfy.org/de/interface/features/subgraph/
title: Subgraph: Workflows vereinfachen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:31.222875+00:00
---

# Subgraph: Workflows vereinfachen - ComfyUI

> Source: https://docs.comfy.org/de/interface/features/subgraph/

## Auf dieser Seite

Nach oben

  * Subgraph erstellen
  * Mit Subgraphs arbeiten
    * Grundlegende Operationen
    * Subgraphs bearbeiten
    * Eingabe- und Ausgabeports neu anordnen
    * Parameterbereich
    * Eingabewerte in einem Subgraph bearbeiten
    * Verschachtelte Subgraphs
    * Subgraph verlassen
  * Subgraphs in Nodes entpacken
  * Subgraph-Blueprint
    * Subgraph in der Node-Bibliothek veröffentlichen
    * Subgraph-Blueprint bearbeiten



Funktionskomponenten

# Subgraph: Workflows vereinfachen

Seite kopierenSeite kopieren

Einführung in das Subgraph-Feature in ComfyUI: Subgraphs erstellen, navigieren und verwalten.

Seite kopierenSeite kopieren

Die Subgraph-Funktion erfordert ComfyUI Frontend-Version 1.24.3 oder höher. Wenn Sie diese Funktion nicht sehen, lesen Sie bitte unter [ComfyUI aktualisieren](https://docs.comfy.org/de/installation/update_comfyui) nach.

  * Die Bilder in diesem Dokument wurden mit der Nightly-Version des Frontends erstellt; bitte orientieren Sie sich an der tatsächlichen Benutzeroberfläche.



Entwicklerdokumentation zur programmatischen Arbeit mit Subgraphs finden Sie im [Subgraph-Entwicklerhandbuch](https://docs.comfy.org/de/custom-nodes/js/subgraphs).

Ein Subgraph ist eine leistungsstarke ComfyUI-Funktion, mit der Sie komplexe Workflows in einem einzigen wiederverwendbaren Subgraph-Node bündeln können, sodass sie sich leichter verwalten und teilen lassen. ![Subgraph](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=83b3c5bf6e698d015bc63c608f88376e) Betrachten Sie ein Subgraph als einen „Ordner“ für Ihren Workflow: Sie können zusammengehörige Nodes gruppieren und die gesamte Sammlung als einen einheitlichen Subgraph-Node verwenden. **Mit Subgraphs können Sie:**

  * Komplexe Workflows vereinfachen
  * Häufige Node-Kombinationen wiederverwenden
  * Effizientere Workflows mit modularen Komponenten erstellen



## Subgraph erstellen

1

Wählen Sie Nodes aus

Wählen Sie die Nodes aus, die Sie in ComfyUI gruppieren möchten.

2

Klicken Sie auf das Subgraph-Symbol

![Subgraph-Symbol](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_icon.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=3b0cf3b8160ef5408ef02a339685f460)Das Subgraph-Symbol finden Sie in der Symbolleiste.

3

Subgraph erstellt

![Workflow mit Subgraph](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/workflow_using_subgraph.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=ceab1312d0e599aa036d91e9adbb7335)ComfyUI erstellt automatisch einen Subgraph basierend auf den Eingängen und Ausgängen Ihrer ausgewählten Nodes.

4

Passen Sie Ihren Subgraph an

Unter Subgraphs bearbeiten erfahren Sie, wie Sie den Subgraph bearbeiten und organisieren, um einen voll funktionsfähigen Node zu erstellen.![Workflow mit Subgraph](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/interface/features/subgraph/subgraph_after_edited.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=091d4223d6fb2cd2d44009cfee191bab)

## Mit Subgraphs arbeiten

### Grundlegende Operationen

Subgraphs funktionieren genau wie normale Nodes. Sie können:

  * Farben und Namen ändern
  * Umgehen verwenden, um sie zu deaktivieren
  * Alle Standard-Operationen für Nodes anwenden



### Subgraphs bearbeiten

**So wechseln Sie in den Bearbeitungsmodus:**

  * Doppelklicken Sie auf den leeren Bereich innerhalb des Subgraphs (nicht auf Widgets), oder
  * Klicken Sie auf die Schaltfläche zum Bearbeiten des Subgraphs

![Subgraph-Bearbeitungsmodus](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/editing_subgraph.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=da969844db24259fc6af4e58abe047df) **Im Bearbeitungsmodus sehen Sie:**

  1. **Navigationsleiste** : Verlassen Sie den aktuellen Subgraph und kehren Sie zur übergeordneten Ebene zurück
  2. **Eingabe-Slots** : Interne Node-Eingänge, die nach außen sichtbar gemacht werden 
     * Verbinden Sie Ausgänge wie bei normalen Nodes mit den Slots
     * **Klicken Sie mit der rechten Maustaste** auf Verbindungspunkte, um sichtbar gemachte Slots umzubenennen oder zu löschen
  3. **Ausgabe-Slots** : Nach außen sichtbar gemachte Ausgänge (gleiche Funktionalität wie Eingabe-Slots)

![Subgraph-Slots](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/interface/features/subgraph/subgraph_slot.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=5f4cdd87ea46007d9bf35921576f12cb) **Mit Slots arbeiten:**

  1. **Standard-Slot** (mit 1 beschriftet): Verwenden Sie diesen, um neue Eingabe-/Ausgabe-Verbindungen hinzuzufügen
  2. **Klicken Sie mit der rechten Maustaste** auf vorhandene Slots, um sie umzubenennen, zu löschen oder von den ursprünglichen Nodes zu trennen



> Hinweis: Slot-Verbindungen folgen den standardmäßigen Regeln zur Validierung von Datentypen

### Eingabe- und Ausgabeports neu anordnen

Jede Eingabe- und Ausgabezeile innerhalb eines Subgraphs hat einen Ziehgriff. Ziehen Sie den Griff, oder fokussieren Sie ihn und drücken Sie **Alt + Up/Down** , um den Port zu verschieben. Die Reihenfolge wird im Subgraph selbst gespeichert, sodass jede Instanz davon übernommen wird und die Verbindungen an ihren Ports erhalten bleiben. Rückgängig stellt die vorherige Reihenfolge wieder her.

### Parameterbereich

Mit ComfyUI v0.3.66 oder später können Sie die Subgraph-Parameter direkt im Parameterbereich bearbeiten, ohne den Subgraph zu betreten. Sie können einen beliebigen Subgraph auswählen und über die Schaltfläche „Subgraph-Widgets bearbeiten“ den Parameterbereich öffnen. ![Parameterbereich öffnen](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/parameters_panel_open.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=30157b83417245ba715cb58e8b68717a) Nach dem Öffnen können Sie die Reihenfolge und Sichtbarkeit der Subgraph-Widgets direkt im Parameterbereich bearbeiten. ![Parameterbereich öffnen](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/parameters_panel_edit.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=710bcf6bced65bab02112c3ac699c086)

  1. Neu anordnen: Klicken Sie mit der rechten Maustaste auf das Widget und halten Sie die Taste gedrückt, um es an die gewünschte Position zu ziehen
  2. Sichtbarkeit: Sie können die Sichtbarkeit des Widgets prüfen, indem Sie auf das Augensymbol klicken



### Eingabewerte in einem Subgraph bearbeiten

Innerhalb eines Subgraphs listet der Eingabebereich die Widgets auf, die im Subgraph-Node sichtbar gemacht wurden, über den Sie hineingegangen sind, gefüllt mit den Werten dieser Instanz. Wenn Sie dort einen Wert bearbeiten, ändert sich nur diese Instanz: Die anderen Subgraph-Nodes, die denselben Subgraph verwenden, und die im Subgraph gespeicherten Werte behalten ihre eigenen Werte.

  * Wird ein Eingang von einem Primitive-Node außerhalb des Subgraphs gespeist, bearbeiten Sie damit dieses Primitive. Speist dieselbe Quelle weitere Eingänge, zeigt die Zeile **Gemeinsame Quelle** an, und die Änderung erreicht jeden damit verbundenen Eingang.
  * Ein Feld, das von einem anderen Node gespeist wird, ist schreibgeschützt und mit **Verknüpfter Wert · schreibgeschützt** markiert, auch wenn die Quelle ein berechneter Node, ein stummgeschalteter Node oder ein umgangener Node ist. Eine Quelle, die nicht aufgelöst werden kann, zeigt **Wert nicht verfügbar** an.
  * Ziehen Sie vom letzten leeren Port, um einen weiteren Eingang zu erstellen. Ctrl+Alt+Klick auf einen Port (Cmd+Alt+Klick unter macOS) trennt alle seine Verbindungen.
  * Der Bereich lässt sich wie ein Node in der Größe ändern, und seine Größe wird mit dem Workflow gespeichert.



### Verschachtelte Subgraphs

Erstellen Sie noch komplexere Workflows, indem Sie Subgraphs in Subgraphs verschachteln. ![Verschachtelter Subgraph](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/interface/features/subgraph/subgraph_nested.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=7e92ac585c91b067ab2527da1b5c521c) Die Navigationsleiste zeigt Ihre aktuelle Ebene und ermöglicht Ihnen, sich einfach zwischen verschachtelten Subgraphs zu bewegen. ![Navigation in verschachtelten Subgraphs](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_navigation.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=bad6ce874c9e68e4f537f657fd44d564)

### Subgraph verlassen

So verlassen Sie einen Subgraph und kehren zur übergeordneten Ebene zurück:

  * Verwenden Sie die **Navigationsleiste** (im Bild mit 1 beschriftet) oben auf dem Canvas, oder
  * Drücken Sie die Taste **Esc**

![Subgraph-Bearbeitungsmodus](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/editing_subgraph.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=da969844db24259fc6af4e58abe047df) Klicken Sie auf die Navigationsleiste oder drücken Sie Esc, um den aktuellen Subgraph zu verlassen und zum übergeordneten Workflow zurückzukehren.

## Subgraphs in Nodes entpacken

Wenn Sie mit dem Erstellen eines Subgraphs fertig sind, können Sie ihn bei Bedarf wieder in Nodes umwandeln. ![Subgraph zu Node](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_to_nodes.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=fa9b87c2b097d3131d065829b0c09864)

  1. Sie können den Subgraph-Node auswählen und dann im Rechtsklick-Menü „Subgraph entpacken“ verwenden, um ihn wieder in Nodes umzuwandeln.
  2. Klicken Sie in der Auswahl-Toolbox auf die Schaltfläche „Subgraph entpacken“, um ihn wieder in Nodes umzuwandeln.



## Subgraph-Blueprint

Mit ComfyUI Frontend-Version 1.27.7 oder höher können Sie Ihr Subgraph in der Node-Bibliothek veröffentlichen. Diese Funktion ermöglicht es Ihnen, ein Subgraph in einen `Subgraph Blueprints`-Node umzuwandeln, das heißt in einen wiederverwendbaren Subgraph-Node.

### Subgraph in der Node-Bibliothek veröffentlichen

![Subgraph veröffentlichen](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_publishing.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=8a94ff214584859eb09e7149fa313f4a) Derzeit gibt es zwei Wege, ein Subgraph in der Node-Bibliothek zu veröffentlichen; beide befinden sich in der Auswahl-Toolbox:

  1. Klicken Sie in der Auswahl-Toolbox auf das Symbol `book(publish)`.
  2. Öffnen Sie das Menü der Auswahl-Toolbox und verwenden Sie den Menüeintrag `Add Subgraph to Library`, um das Subgraph zu veröffentlichen.

Nachdem Sie auf das Symbol `book(publish)` oder den Menüeintrag `Add Subgraph to Library` geklickt haben, sehen Sie den folgenden Dialog: ![Subgraph benennen](https://mintcdn.com/dripart/7xbDXwziA_DEy9eI/images/interface/features/subgraph/subgraph_naming.jpg?fit=max&auto=format&n=7xbDXwziA_DEy9eI&q=85&s=0578432c55fd791c59c483e768fe02f3) Standardmäßig verwendet das Subgraph den Namen des Subgraph-Nodes als Namen für den Subgraph-Blueprint. Nach dem Veröffentlichen sehen Sie den Subgraph-Blueprint-Node in der Node-Bibliothek. ![Subgraph-Blueprint-Node](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_blueprints.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=e5c08a91ace167af1d100833c04f5768) Jetzt können Sie das Subgraph genau wie einen normalen Node ziehen oder suchen. Ein neuer Subgraph-Node, der aus den Subgraph-Blueprints hinzugefügt wurde, ist weiterhin isoliert: Nachdem Sie ihn zum Workflow hinzugefügt haben, können Sie ihn unabhängig bearbeiten, und sie beeinflussen sich nicht gegenseitig.

### Subgraph-Blueprint bearbeiten

Wenn Sie den Subgraph-Blueprint bearbeiten möchten, können Sie wie im folgenden Bild auf die Schaltfläche zum Bearbeiten klicken; Sie können ihn ebenso löschen. ![Subgraph-Blueprint bearbeiten](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/edit_subgraph_blueprints.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=e89a0e1bbf452688543d960bbef02288) Dadurch wird der Bearbeitungsmodus für Subgraphs aktiviert. ![Bearbeitungsmodus für Subgraphs](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/subgraph_editing_mode.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=5d7ef14271c50660175ea05d33392458) Nachdem Sie den Subgraph-Blueprint bearbeitet haben, können Sie zur übergeordneten Ebene wechseln, um das Subgraph in der Vorschau anzuzeigen. ![Subgraph-Blueprint aktualisieren](https://mintcdn.com/dripart/jFNtIXZORf-YQyR0/images/interface/features/subgraph/save_updated_subgraph.jpg?fit=max&auto=format&n=jFNtIXZORf-YQyR0&q=85&s=5b7d2d527099a7b065acd7e16cde9a7f) Wenn Sie den aktualisierten Subgraph-Blueprint speichern möchten, klicken Sie auf die Schaltfläche zum Speichern oder verwenden Sie die Tastenkombination Ctrl + S.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/features/subgraph.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/features/subgraph)

[App-Modus](https://docs.comfy.org/de/interface/app-mode)[Teilweise Ausführung](https://docs.comfy.org/de/interface/features/partial-execution)
