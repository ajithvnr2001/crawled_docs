---
url: https://docs.comfy.org/de/basic-concepts/links/
title: ComfyUI-Verbindungen: So funktionieren Node-Verbindungen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:51.287747+00:00
---

# ComfyUI-Verbindungen: So funktionieren Node-Verbindungen - ComfyUI

> Source: https://docs.comfy.org/de/basic-concepts/links/

## Auf dieser Seite

Nach oben

  * Verbindungen verbinden Nodes
    * Zwei Nodes verbinden
    * Verbindung auf leerem Canvas ablegen
    * Verbindung ausblenden oder löschen
    * Alle Verbindungen ausblenden
    * Verbindung umleiten
  * Darstellungsmodi für Verbindungen
  * Farbcodierung



Grundlagen

# ComfyUI-Verbindungen: So funktionieren Node-Verbindungen

Seite kopierenSeite kopieren

Verbindungen in ComfyUI: Kabel zwischen Ports ziehen, auf dem Canvas ablegen, ausblenden, löschen, Umleitung hinzufügen und Darstellungsstile ändern.

Seite kopierenSeite kopieren

## Verbindungen verbinden Nodes

In ComfyUI heißen die Linien oder Kurven, die zwischen Nodes gezeichnet werden, **_Verbindungen_** (auch **_Leitungen_** oder Drähte genannt). Sie übertragen Daten vom Ausgang eines Nodes zum Eingang eines anderen Nodes und definieren den Datenfluss Ihres Workflows. Bei jedem der folgenden Vorgänge geht es um dasselbe: den farbigen Kreis am Rand eines Nodes. Ausgänge befinden sich am rechten Rand, Eingänge am linken Rand.

### Zwei Nodes verbinden

Ziehen Sie von einem Ausgangsport zum Eingangsport derselben Farbe. Kompatible Ports werden während des Ziehens hervorgehoben, und die Verbindung rastet beim Loslassen ein. Nur Ports derselben Farbe lassen sich verbinden, denn die Farbe ist der Datentyp. Weitere Informationen finden Sie unter Farbcodierung.

### Verbindung auf leerem Canvas ablegen

Lassen Sie die Verbindung über einem leeren Canvas los, und die Suche zum Hinzufügen von Nodes öffnet sich, bereits nach dem Datentyp gefiltert, den Sie gerade ziehen. Wenn Sie einen Node auswählen, wird er direkt verbunden erstellt. ![Suche zum Hinzufügen von Nodes, gefiltert nach dem mitgeführten Datentyp](https://mintcdn.com/dripart/aaaTLQIcavW434yU/images/basic-concepts/links/add-node-search.png?fit=max&auto=format&n=aaaTLQIcavW434yU&q=85&s=98a325e1fd29130efb012a421e9edb93) Halten Sie beim Loslassen `Shift` gedrückt, um stattdessen das Kontextmenü zu öffnen: **Add Node** , **Add Reroute** , **Search** und die Node-Typen, die diesen Datentyp akzeptieren. ![Kontextmenü beim Loslassen einer Verbindung mit Shift](https://mintcdn.com/dripart/aaaTLQIcavW434yU/images/basic-concepts/links/release-context-menu.png?fit=max&auto=format&n=aaaTLQIcavW434yU&q=85&s=bdc0182df7c0ffebffb05ad4973e6a31) Beide Freigabevarianten lassen sich unter **Settings → Lite Graph → Link Release** konfigurieren: ein Eintrag für die einfache Freigabe und einer für `Shift`.

### Verbindung ausblenden oder löschen

Klicken Sie mit der rechten Maustaste auf eine Verbindung, um ihr Menü zu öffnen:

  * **Hide Link** behält die Verbindung bei und blendet nur die Leitung aus, sodass Daten weiterhin fließen
  * **Delete** entfernt die Verbindung
  * **Add Reroute** fügt einen Umleitungspunkt in die Leitung ein
  * **Add Node** erstellt einen Node, der mit demselben Ausgang verbunden ist

![Kontextmenü einer Verbindung](https://mintcdn.com/dripart/aaaTLQIcavW434yU/images/basic-concepts/links/link-menu.png?fit=max&auto=format&n=aaaTLQIcavW434yU&q=85&s=e3ac2b9e950fc7131e53456f5897b50b)

### Alle Verbindungen ausblenden

Der Umschalter für die Sichtbarkeit von Verbindungen in der Canvas-Toolbar blendet alle Leitungen auf einmal aus, ohne den Workflow zu ändern. Er entspricht dem Setzen von **Link Render Mode** auf **Hidden** ; wenn Sie ihn wieder aktivieren, wird der vorherige Stil wiederhergestellt.

Das Anzeigen von Verbindungen ist besonders hilfreich, wenn Sie einen Workflow lernen, teilen oder debuggen. Sie machen den Datenfluss auf einen Blick sichtbar. Bei abgeschlossenen Workflows, die nicht bearbeitet werden sollen, kann das Ausblenden von Verbindungen das visuelle Durcheinander verringern.

### Verbindung umleiten

Wenn ein Workflow komplex wird, überlappen sich Leitungen oder verlaufen hinter Nodes. **Add Reroute** im Verbindungsmenü setzt einen nativen Umleitungspunkt auf die Leitung; ziehen Sie diesen Punkt an eine beliebige Stelle, um die Leitung um andere Nodes herumzuführen. ComfyUI enthält außerdem einen **Reroute** -Node, der dieselbe Aufgabe mit einem expliziten Node erfüllt, den Sie in einer Gruppe platzieren, umgehen oder wiederverwenden können. Für neue Workflows reicht der native Umleitungspunkt aus. ![ComfyUI Reroute-Node](https://mintcdn.com/dripart/kl0baiKht4v1pyjS/images/interface/link/reroute.jpg?fit=max&auto=format&n=kl0baiKht4v1pyjS&q=85&s=d713aae29a8454af5a671d07e0c35ab1)

## Darstellungsmodi für Verbindungen

Verbindungen können als Kurven, rechte Winkel, gerade Linien oder vollständig ausgeblendet dargestellt werden. ![Verbindungsstile](https://mintcdn.com/dripart/7xbDXwziA_DEy9eI/images/interface/link/link_styles.jpg?fit=max&auto=format&n=7xbDXwziA_DEy9eI&q=85&s=1d678959a9c5bd80d68231d5b6fed78d) Ändern Sie den Stil unter **Settings → Lite Graph → Graph → Link Render Mode** , oder schalten Sie die Sichtbarkeit der Verbindungen über die Canvas-Toolbar um. ![Einstellung für den Darstellungsmodus](https://mintcdn.com/dripart/7xbDXwziA_DEy9eI/images/interface/link/render_mode.jpg?fit=max&auto=format&n=7xbDXwziA_DEy9eI&q=85&s=25d9de19b526f8ec618a9b5e9ed87ed9)

## Farbcodierung

Jeder Datentyp in ComfyUI hat eine eigene Farbe. Die Eingabe- und Ausgabe-Ports der Nodes sowie die Verbindungslinien dazwischen folgen alle diesem Farbschema. **Sie können nur Ports derselben Farbe verbinden**. Das gewährleistet Typsicherheit in Ihrem Workflow. ![Datentypen von ComfyUI-Nodes](https://mintcdn.com/dripart/CGWmMjlFmU7msQ5S/images/concepts/node/data_type.jpg?fit=max&auto=format&n=CGWmMjlFmU7msQ5S&q=85&s=a2f5203bde87f24afff17ef3cf0bcaa5)

Datentyp| Farbe  
---|---  
Diffusionsmodell| Lavendel  
CLIP-Modell| Gelb  
VAE-Modell| Rosé  
Konditionierung| Orange  
Latent-Bild| Rosa  
Pixelbild| Blau  
Maskierung| Grün  
Zahl (Ganzzahl oder Fließkommazahl)| Grau  
Mesh| Hellgrün  
  
War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/basic-concepts/links.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/basic-concepts/links)

[Eigenschaften](https://docs.comfy.org/de/basic-concepts/properties)[Modelle](https://docs.comfy.org/de/basic-concepts/models)
