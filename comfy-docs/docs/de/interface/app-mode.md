---
url: https://docs.comfy.org/de/interface/app-mode/
title: ComfyUI App-Modus: Benutzerdefinierte Ein- und Ausgabeschnittstellen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:30.707510+00:00
---

# ComfyUI App-Modus: Benutzerdefinierte Ein- und Ausgabeschnittstellen - ComfyUI

> Source: https://docs.comfy.org/de/interface/app-mode/

## Auf dieser Seite

Nach oben

  * App-Modus starten
  * Workflow für den App-Modus erstellen
    * Schritt 1: Eingaben auswählen
    * Schritt 2: Ausgaben auswählen
    * Schritt 3: Vorschau
    * Schritt 4: Standardansicht festlegen
  * App-Modus verwenden
  * Workflow speichern und teilen
    * Workflow speichern
    * Workflow teilen



Funktionskomponenten

# ComfyUI App-Modus: Benutzerdefinierte Ein- und Ausgabeschnittstellen

Seite kopierenSeite kopieren

Machen Sie aus einem ComfyUI-Workflow ein Formular: Ein- und Ausgaben festlegen, Vorschau prüfen, Standardansicht speichern und den Workflow teilen.

Seite kopierenSeite kopieren

Der App-Modus vereinfacht die Interaktion mit Workflows, indem Sie benutzerdefinierte Eingabe- und Ausgabeoberflächen definieren können. So lassen sich Workflows einfacher teilen und nutzen, ohne Nodes bearbeiten zu müssen.

Der App-Modus wird offiziell ab Version 1.41.13 des ComfyUI-Frontends unterstützt. Frühere Versionen befinden sich in einer frühen Testphase.

## App-Modus starten

Es gibt zwei Möglichkeiten, den App-Modus zu öffnen: Klicken Sie auf das Symbol oben links (**1**) und wählen Sie **App-Modus starten** aus dem Dropdown-Menü, oder verwenden Sie das Breadcrumb-Navigationsdropdown (**2**) oben in der Oberfläche. ![App-Modus über das Menü oben links starten](https://mintcdn.com/dripart/_WFUGWLNNvzK-h-q/images/interface/app_mode/app_mode_1.png?fit=max&auto=format&n=_WFUGWLNNvzK-h-q&q=85&s=3c8daee576fd15e1a53a8abd44af7283)

  1. Klicken Sie auf das Symbol oben links (markiert mit **1**), um das Dropdown-Menü zu öffnen, und wählen Sie **App-Modus starten**.
  2. Alternativ verwenden Sie das Breadcrumb-Navigationsdropdown (markiert mit **2**) oben, um den App-Modus zu öffnen.



## Workflow für den App-Modus erstellen

Wenn der Workflow noch nie für den App-Modus konfiguriert wurde, wird beim Wechsel in den App-Modus automatisch der App-Builder geöffnet. ![Startbildschirm des App-Builders](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_2.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=9a454584b80a132f6270bd80de067120)

  1. Wenn für den Workflow noch keine App-Modus-Konfiguration vorhanden ist, wird der App-Builder standardmäßig geöffnet.
  2. Klicken Sie auf **Build app** , um den App-Builder zu öffnen und mit der Konfiguration zu beginnen.



### Schritt 1: Eingaben auswählen

Die Oberfläche des Builders zeigt oben vier geführte Schritte (markiert mit **1** , **2** , **3** , **4**). Über die untere Leiste können Sie den Builder verlassen oder zwischen den Schritten navigieren. ![Überblick über die Oberfläche des App-Builders](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_3.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=55d218dc7427a34d6e8fd29a24f75d88)

  1. Die Zahlen **1 2 3 4** oben entsprechen den vier Erstellungsschritten: Eingaben auswählen, Ausgaben auswählen, Vorschau und Standardansicht festlegen.
  2. Mit den Schaltflächen unten können Sie den Builder verlassen oder zwischen den Schritten wechseln.
  3. Die im Canvas markierten Bereiche sind auswählbare Eingabe- und Ausgabeparameter.
  4. Das rechte Panel zeigt eine Live-Vorschau der aktuellen Konfiguration.

Klicken Sie oben auf den Schritt **Inputs**. Der Canvas hebt auswählbare Eingabe-Nodes hervor. Klicken Sie auf einen Node, um ihn als Eingabeparameter auszuwählen: Zu den Optionen gehören Bild-Uploads, Texteingaben für Prompts und die Modellauswahl. Ausgewählte Parameter werden in der rechten Seitenleiste angezeigt.

### Schritt 2: Ausgaben auswählen

Klicken Sie auf den Schritt **Outputs**. Wählen Sie die Ausgabe-Nodes aus, die in der App angezeigt werden sollen, etwa einen Preview-Node oder einen Save Image-Node. ![Auswählen von Ausgabe-Nodes mit Vorschau im rechten Panel](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_4.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=3da63ddf5f39682e821b05b13e0b391d)

  1. Wählen Sie die Ausgabe-Nodes aus, die in der App angezeigt werden sollen.
  2. Ähnlich wie bei den Eingaben zeigt die rechte Seitenleiste eine Live-Vorschau der ausgewählten Ausgabe-Nodes.



### Schritt 3: Vorschau

Klicken Sie auf den Schritt **Preview** , um das endgültige Layout der App zu prüfen. Die ausgewählten Eingaben erscheinen im rechten Panel, und der Ausgabebereich wird im Canvas angezeigt. ![Vorschaumodus mit Eingabe- und Ausgabelayout](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_5.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=457267923842de9c0896bb2293aa5e38)

  1. Dies ist der Vorschaumodus: Prüfen Sie, ob alle Eingabe- und Ausgabekonfigurationen wie erwartet erscheinen.
  2. Falls Anpassungen erforderlich sind, klicken Sie auf **Back** , um zum vorherigen Schritt zurückzukehren.



### Schritt 4: Standardansicht festlegen

Klicken Sie auf den Schritt **Set a default view**. Wählen Sie, ob der Workflow standardmäßig im Modus **App** oder im Modus **Node Graph** geöffnet werden soll. Klicken Sie zur Bestätigung auf **Apply**. ![Schritt zum Festlegen der Standardansicht mit den Optionen App und Node Graph](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_6.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=ec36d6fd020ad0615d793250f4223d5f)

  1. Legen Sie fest, ob der Workflow beim Öffnen standardmäßig im Modus **App** oder im Modus **Node Graph** angezeigt wird.
  2. Wählen Sie **App** und klicken Sie zur Bestätigung auf **Apply**. Der Workflow wird dann standardmäßig im App-Modus geöffnet.

Nach dem Anwenden erscheint ein Bestätigungsdialog. ![Bestätigungsdialog mit der Schaltfläche View app](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_7.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=ac6ce14aa972d805f57d1c0cd37752f1) Klicken Sie auf **View app** , um den App-Modus zu starten und den Workflow zu verwenden.

## App-Modus verwenden

Im App-Modus zeigt das rechte Panel alle konfigurierten Eingabeoptionen. Passen Sie die Eingaben nach Bedarf an und klicken Sie anschließend auf **Run** , um den Workflow auszuführen. ![App-Modus-Oberfläche mit Eingabe-Panel und Run-Schaltfläche](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_8.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=758765a3cfeaccdc8b2460332c15d318)

  1. Im rechten **Eingabe** -Panel können Sie die Eingabeparameter vor der Ausführung anpassen.
  2. Klicken Sie auf **Run** , um den Workflow auszuführen.
  3. Die linke Seitenleiste bietet zusätzliche Steuerelemente, etwa zum Neuerstellen der App, zum Anzeigen von Assets und zum Öffnen des Workflow-Panels.

Der App-Modus ist außerdem für Mobilgeräte und schmale Bildschirme optimiert. Die Oberfläche wechselt in eine tabbasierte Ansicht, in der Sie zwischen Eingabe-Panel, Ausgabeansicht und Medien-Assets-Panel umschalten können. ![Mobile App-Modus-Oberfläche mit Tabs für Eingaben, Ausgaben und Assets](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_15.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=6812f8d01533cbf935c7f66fe68e638e) Während der Ausführung erscheint oben die Schaltfläche **Diese Ausführung abbrechen** , um die aktuelle Ausführung zu stoppen. ![Laufender Zustand mit Abbruchoption und Ergebnis-Panel](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_9.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=ed115b64ed6c910f26ed801af6b37493)

  1. Klicken Sie oben auf **Diese Ausführung abbrechen** , um die aktuelle Ausführung zu stoppen.
  2. Wechseln Sie im unteren Panel zwischen der Warteschlangenansicht und der Ergebnisansicht.
  3. Klicken Sie auf den entsprechenden Bereich, um das Assets-Panel zu öffnen.



## Workflow speichern und teilen

### Workflow speichern

Verwenden Sie `Ctrl + S` (oder `Cmd + S` auf dem Mac), um den Workflow für die spätere Verwendung zu speichern. Klicken Sie auf die Schaltfläche in der linken Seitenleiste, um das Panel mit den gespeicherten Workflows zu öffnen. ![Linke Seitenleiste mit gespeicherten App-Workflows](https://mintcdn.com/dripart/_WFUGWLNNvzK-h-q/images/interface/app_mode/app_mode_11.png?fit=max&auto=format&n=_WFUGWLNNvzK-h-q&q=85&s=6433652fefd4a49791e6dc22985821d1)

  1. Klicken Sie auf die Schaltfläche in der linken Seitenleiste, um das Panel zu öffnen, in dem alle gespeicherten App-Workflows angezeigt werden.
  2. Wechseln Sie in diesem Panel zwischen gespeicherten App-Workflows.



### Workflow teilen

Klicken Sie im App-Modus auf die Schaltfläche **Share** in der linken Seitenleiste. Wenn der Workflow noch nicht gespeichert wurde, werden Sie in einem Dialog aufgefordert, ihn zuerst zu speichern, bevor ein Link erstellt werden kann. ![Share-Dialog mit der Aufforderung, den Workflow zu speichern](https://mintcdn.com/dripart/_WFUGWLNNvzK-h-q/images/interface/app_mode/app_mode_12.png?fit=max&auto=format&n=_WFUGWLNNvzK-h-q&q=85&s=c1181a5a379c95a1e7f7bfaeea838d07)

  1. Klicken Sie auf die Schaltfläche Share in der linken Seitenleiste, um den Share-Dialog zu öffnen.
  2. Wenn der Workflow ungespeichert ist, geben Sie einen Workflow-Namen ein und klicken Sie auf **Save workflow** , um fortzufahren.

Nach dem Speichern zeigt der Share-Dialog die Option, einen Link zu generieren. ![Share-Dialog mit der Schaltfläche Create a link](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_13.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=4bc962ef36b0edd6941468de3d8ffa9b) Klicken Sie auf **Create a link** , um eine teilbare URL für den Workflow zu generieren. ![Share-Dialog mit dem generierten Link und der Schaltfläche Copy](https://mintcdn.com/dripart/jy-kn2E9zMzLrSKQ/images/interface/app_mode/app_mode_14.png?fit=max&auto=format&n=jy-kn2E9zMzLrSKQ&q=85&s=32360bed156ac214b248a392e9630dfe) Klicken Sie auf **Copy** , um den Link zu kopieren. Empfänger können ihn öffnen und den Workflow direkt ausführen: Die vollständige Workflow-Konfiguration ist im Link enthalten.

Share-Links werden nur in Comfy Cloud unterstützt.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/app-mode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/app-mode)

[Workflow-Vorlagen](https://docs.comfy.org/de/interface/features/template)[Subgraph](https://docs.comfy.org/de/interface/features/subgraph)
