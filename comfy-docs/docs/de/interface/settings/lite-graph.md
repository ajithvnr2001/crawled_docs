---
url: https://docs.comfy.org/de/interface/settings/lite-graph/
title: ComfyUI LiteGraph-Einstellungen (Canvas) - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:14.301348+00:00
---

# ComfyUI LiteGraph-Einstellungen (Canvas) - ComfyUI

> Source: https://docs.comfy.org/de/interface/settings/lite-graph/

## Auf dieser Seite

Nach oben

  * Canvas
    * Auswahlwerkzeugleiste anzeigen
    * Live-Auswahl
    * Detailgrad von Nodes beim Zoomen (Schwellenwert für Schriftgröße)
    * Maximale FPS
    * Immer am Raster ausrichten
    * Rastergröße für Einrasten
    * Schnellzoom-Tastenkürzel aktivieren (Ctrl + Shift + Drag)
    * Graph-Canvas-Menü anzeigen
    * Canvas-Zoomgeschwindigkeit
    * Canvas-Informationen unten links anzeigen (FPS usw.)
    * Geschwindigkeit für automatisches Verschieben
  * Canvas-Navigation
    * Navigationsmodus
    * Verhalten bei linkem Mausklick
    * Mausradverhalten
  * Combo Widget
    * Pfad des übergeordneten Ordners für verschachtelte Werte anzeigen
    * Sortierung ohne Beachtung der Groß-/Kleinschreibung
    * Erweiterungen .safetensors und .sft ausblenden
  * Kontextmenü
    * Menüs (Listen) von Node-Combo-Widgets beim Hineinzoomen skalieren
  * Graph
    * Verbindungsdarstellungsmodus
  * Gruppe
    * Gruppentitel per Doppelklick bearbeiten
    * Randabstand beim Gruppieren ausgewählter Nodes
    * Gruppeninhalte beim Klicken auswählen
  * Verbindung
    * Markierungen in der Verbindungsmitte
  * Verbindungsfreigabe
    * Aktion bei Verbindungsfreigabe (Shift)
    * Aktion bei Verbindungsfreigabe (ohne Modifikatortaste)
  * Node
    * Neue Nodes immer auf Minimalgröße verkleinern
    * DOM-Element-Clipping aktivieren (kann die Leistung beeinträchtigen)
    * Mittelklick erstellt einen neuen Reroute-Node
    * Alle Verbindungen beim Löschen von Nodes behalten
    * Node beim Einrasten hervorheben
    * Verbindung automatisch am Node-Slot einrasten
    * Tooltips aktivieren
    * Tooltip-Verzögerung
    * Node-Lebenszyklus-Abzeichenmodus
    * Node-ID-Abzeichenmodus
    * Node-Quell-Abzeichenmodus
    * Node-Titel per Doppelklick bearbeiten
  * Node-Widget
    * Nachkommastellen für Float-Widget-Rundung [0 = Automatisch]
    * Standardmäßige Float-Widget-Rundung deaktivieren
    * Slider für Node-Widgets deaktivieren
    * Erweiterte Widgets immer auf allen Nodes anzeigen
    * Vorschaubildformat
    * Breite × Höhe unter der Bildvorschau anzeigen
    * Große Bildvorschauen verkleinern
  * Zeiger
    * Trackpad-Gesten aktivieren
    * Doppelklick-Intervall (maximal)
    * Zeiger-Drift beim Klicken (maximale Distanz)
  * Reroute
    * Spline-Versatz für Reroute
  * Smart Guides
    * An nahe Nodes, Gruppen und Verbindungen einrasten beim Ziehen und Ändern der Größe
    * An den Kanten anderer Nodes und Gruppen einrasten
    * Auf gleichmäßige Abstände zwischen Nodes einrasten
    * Einrasten, damit Verbindungen gerade werden
    * Einrastabstand (Bildschirmpixel)
    * Abstand beim Einrasten neben einem anderen Node



ComfyUI-Einstellungen

# ComfyUI LiteGraph-Einstellungen (Canvas)

Seite kopierenSeite kopieren

Einstellungen für den ComfyUI LiteGraph-Renderer: Canvas-Auswahl, Zoom-Detailstufe, Bildrate, Raster-Einrasten, Verbindungsdarstellungsmodus und Node-Widgets.

Seite kopierenSeite kopieren

Die auf dieser Seite beschriebenen Einstellungen befinden sich im **In-App-Einstellungsmenü von ComfyUI**. Sie können es öffnen, indem Sie zu **Einstellungen** (Zahnrad-Symbol) navigieren oder das Tastenkürzel `Ctrl + ,` verwenden und dann die entsprechende Kategorie auswählen, um diese Optionen anzuzeigen und zu konfigurieren.

LiteGraph ist die zugrunde liegende Grafik-Rendering-Engine von ComfyUI. Die Einstellungen in dieser Kategorie steuern hauptsächlich das Verhalten und das Erscheinungsbild der grafischen Oberflächen wie Canvas, Nodes und Verbindungen.

## Canvas

### Auswahlwerkzeugleiste anzeigen

  * **Standardwert** : Aktiviert
  * **Funktion** : Die Auswahlwerkzeugleiste ist eine schwebende Symbolleiste für Schnellaktionen, die nach dem Auswählen von Nodes auf diesen erscheint und gängige Schnelloperationen wie Teilausführung, Anheften, Löschen, Ändern der Farbe usw. bietet.

![Auswahlwerkzeugleiste anzeigen](https://mintcdn.com/dripart/kl0baiKht4v1pyjS/images/interface/setting/lite-graph/selection-toolbox.jpg?fit=max&auto=format&n=kl0baiKht4v1pyjS&q=85&s=477b7ea42f5c0d270240538fad73c60f)

### Live-Auswahl

  * **Standardwert** : Aktiviert
  * **Funktion** : Wenn diese Option aktiviert ist, werden Nodes beim Ziehen eines Auswahlrechtecks in Echtzeit ausgewählt und abgewählt, ähnlich wie in anderen Design-Tools.



### Detailgrad von Nodes beim Zoomen (Schwellenwert für Schriftgröße)

  * **Standardwert** : 8
  * **Bereich** : 0 - 24
  * **Funktion** : Legt fest, ab wann Nodes beim Verkleinern auf eine vereinfachte Detaildarstellung umschalten, gemessen als minimale Schriftgröße in Pixeln. Höhere Werte lassen Nodes früher auf die vereinfachte Darstellung wechseln, niedrigere Werte behalten die volle Node-Qualität länger, und 0 deaktiviert den Wechsel des Detailgrads vollständig. Die verschiedenen Darstellungsmodi sind unten abgebildet.

![Darstellung mit niedriger Qualität](https://mintcdn.com/dripart/kl0baiKht4v1pyjS/images/interface/setting/lite-graph/render-mode.jpg?fit=max&auto=format&n=kl0baiKht4v1pyjS&q=85&s=cd5b2cb2c03dc6ef09eb42350358f5b9)

### Maximale FPS

  * **Standardwert** : 0 (Bildwiederholrate des Bildschirms verwenden)
  * **Bereich** : 0 - 120
  * **Funktion** : Begrenzt die Bildrate beim Rendern des Canvas. 0 bedeutet, die Bildwiederholrate des Bildschirms zu verwenden. Höhere FPS machen das Rendern des Canvas flüssiger, verbrauchen aber auch mehr Leistung. Zu niedrige Werte führen zu deutlich stärkerem Ruckeln.



### Immer am Raster ausrichten

  * **Standardwert** : Deaktiviert
  * **Funktion** : Wenn diese Option nicht aktiviert ist, können Sie die Taste `Shift` gedrückt halten, um die Kanten von Nodes am Raster auszurichten. Wenn sie aktiviert ist, richten sich die Kanten von Nodes automatisch am Raster aus, ohne dass Sie die Taste `Shift` gedrückt halten müssen.



### Rastergröße für Einrasten

  * **Standardwert** : 10
  * **Bereich** : 1 - 500
  * **Funktion** : Wenn das automatische Einrasten aktiviert ist oder Sie Nodes mit gedrückter Taste `Shift` verschieben, bestimmt dieser Parameter die Rastergröße für das Einrasten. Der Standardwert ist 10, und Sie können ihn nach Bedarf anpassen.



### Schnellzoom-Tastenkürzel aktivieren (Ctrl + Shift + Drag)

  * **Standardwert** : Aktiviert
  * **Funktion** : Aktiviert die Schnellzoom-Funktion über `Ctrl + Shift + Left Mouse Button Drag`, die eine schnellere Zoom-Operation bietet.



### Graph-Canvas-Menü anzeigen

  * **Standardwert** : Aktiviert
  * **Funktion** : Steuert, ob das Canvas-Menü in der unteren rechten Ecke angezeigt wird.

Das Canvas-Menü befindet sich in der unteren rechten Ecke der gesamten ComfyUI-Oberfläche und enthält Operationen wie das Zoomen des Canvas, das vorübergehende Ausblenden aller Verbindungen, das schnelle Skalieren des Workflows, damit er in den Canvas passt, usw., wie in der folgenden Abbildung gezeigt. ![Graph-Canvas-Menü anzeigen](https://mintcdn.com/dripart/A0ohfUGOp7aobXHn/images/interface/setting/lite-graph/canvas_menu.jpg?fit=max&auto=format&n=A0ohfUGOp7aobXHn&q=85&s=d4ae22081d9b4ecf741867f749360f6c)

### Canvas-Zoomgeschwindigkeit

  * **Standardwert** : 1.1
  * **Bereich** : 1.01 - 2.5
  * **Funktion** : Steuert die Geschwindigkeit des Canvas-Zooms und passt die Empfindlichkeit beim Zoomen mit dem Mausrad an.



### Canvas-Informationen unten links anzeigen (FPS usw.)

  * **Standardwert** : Aktiviert
  * **Funktion** : Steuert, ob Canvas-Informationen in der unteren linken Ecke angezeigt werden, darunter Leistungskennzahlen wie FPS.

![Canvas-Informationen](https://mintcdn.com/dripart/kl0baiKht4v1pyjS/images/interface/setting/lite-graph/canvas-info.jpg?fit=max&auto=format&n=kl0baiKht4v1pyjS&q=85&s=7ecbaf0b57b8ab66d8df31779e5f5926)

### Geschwindigkeit für automatisches Verschieben

  * **Standardwert** : 15
  * **Bereich** : 0 - 30
  * **Funktion** : Legt die maximale Geschwindigkeit fest, die verwendet wird, wenn der Canvas automatisch verschoben wird, während Sie einen Node oder eine Verbindung gegen den Canvas-Rand ziehen. Setzen Sie den Wert auf 0, um das automatische Verschieben zu deaktivieren.



## Canvas-Navigation

### Navigationsmodus

  * **Standardwert** : Drag Navigation
  * **Optionen** : Standard (New), Drag Navigation, Custom
  * **Funktion** : Wählt eine Voreinstellung für die beiden unten beschriebenen Verhaltensweisen der Canvas-Navigation. Standard (New) wählt mit der linken Maustaste aus und verschiebt mit dem Mausrad, Drag Navigation (der Standard) verschiebt mit der linken Maustaste und vergrößert/verkleinert mit dem Mausrad, und Custom behält die Einstellungen bei, die Sie für jede Verhaltensweise einzeln festgelegt haben. Wenn Sie eine der beiden Verhaltensweisen so ändern, dass sie nicht mehr der Voreinstellung entspricht, wird diese Einstellung auf Custom umgestellt.



### Verhalten bei linkem Mausklick

  * **Standardwert** : Panning
  * **Optionen** : Panning, Select
  * **Funktion** : Legt fest, was das Ziehen mit der linken Maustaste auf einem leeren Bereich des Canvas bewirkt: den Canvas verschieben oder ein Auswahlrechteck aufziehen.



### Mausradverhalten

  * **Standardwert** : Zoom in/out
  * **Optionen** : Panning, Zoom in/out
  * **Funktion** : Legt fest, was das Mausrad auf dem Canvas bewirkt: Vergrößern und Verkleinern oder vertikales Verschieben.



## Combo Widget

Diese Einstellungen bestimmen die Modellwidgets in Nodes 2.0: was das geschlossene Widget anzeigt und wie das Dropdown seine Optionen sortiert. Wie der Rest von Nodes 2.0 gelten sie nicht für den klassischen Canvas-Renderer.

### Pfad des übergeordneten Ordners für verschachtelte Werte anzeigen

  * **Standardwert** : When Locked
  * **Optionen** : Never, Always, When Locked
  * **Funktion** : Zeigt den Ordnerpfad vor dem Dateinamen in einem geschlossenen Modellwidget an. `When Locked` zeigt den Pfad nur an, solange das Widget an einen Ordner gebunden ist; innerhalb dieses Ordners ist der Pfad relativ dazu, und ein von außerhalb ausgewählter Wert zeigt seinen vollständigen Pfad. Dropdown-Optionen und gespeicherte Werte bleiben unverändert



### Sortierung ohne Beachtung der Groß-/Kleinschreibung

  * **Standardwert** : Aktiviert
  * **Funktion** : Sortiert die Optionen von Modellwidgets alphabetisch, unabhängig von der Groß-/Kleinschreibung. Disabled behält die vom Server gesendete Reihenfolge bei. Andere Combos, etwa die Samplerliste, behalten immer die Reihenfolge des Servers bei, da diese beabsichtigt sein kann



### Erweiterungen `.safetensors` und `.sft` ausblenden

  * **Standardwert** : Aktiviert
  * **Funktion** : Blendet diese beiden Erweiterungen in geschlossenen Modellwidgets aus. Andere Erweiterungen bleiben sichtbar, und die Dropdown-Optionen und gespeicherten Werte behalten den vollständigen Dateinamen



## Kontextmenü

### Menüs (Listen) von Node-Combo-Widgets beim Hineinzoomen skalieren

  * **Standardwert** : Deaktiviert
  * **Funktion** : Legt fest, ob die Menüs (Listen) von Node-Combo-Widgets beim Hineinzoomen skaliert werden, damit Sie Node-Combo-Widgets auswählen können



## Graph

### Verbindungsdarstellungsmodus

  * **Standardwert** : 2 (Spline)
  * **Optionen** : Gerade, Linear, Spline, Ausgeblendet
  * **Funktion** : Legt den Darstellungsstil von Verbindungen fest und steuert das visuelle Erscheinungsbild der Verbindungen zwischen Nodes.

![Verbindungsdarstellungsmodus](https://mintcdn.com/dripart/EeFKEryMLH5667kk/images/interface/setting/lite-graph/link-render-mode.jpg?fit=max&auto=format&n=EeFKEryMLH5667kk&q=85&s=7e84452d1f5a5a71def87b3d27c95462)

## Gruppe

Dieser Abschnitt der Einstellungen bezieht sich hauptsächlich auf die Funktionalität von Nodegruppen. ![Nodegruppe](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/node-group.png?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=02765d28e1720e5cc0bc2f6a1f70ab02)

### Gruppentitel per Doppelklick bearbeiten

  * **Standardwert** : Aktiviert
  * **Funktion** : Steuert, ob Sie den Node-Titel per Doppelklick bearbeiten können, sodass Benutzer Nodes umbenennen können; in der Abbildung als Teil `1` markiert.



### Randabstand beim Gruppieren ausgewählter Nodes

  * **Standardwert** : 10
  * **Bereich** : 0 - 100
  * **Funktion** : Legt den Innenabstand beim Gruppieren ausgewählter Nodes fest und steuert den Abstand zwischen Gruppenrahmen und Nodes; in der Abbildung als Pfeilannotation `2` markiert.



### Gruppeninhalte beim Klicken auswählen

  * **Standardwert** : Deaktiviert
  * **Funktion** : Wenn aktiviert, werden beim Klick auf eine Gruppe alle darin enthaltenen Nodes und Elemente ausgewählt.



## Verbindung

### Markierungen in der Verbindungsmitte

  * **Standardwert** : Kreis
  * **Optionen** : Keine, Kreis, Pfeil
  * **Funktion** : Legt den Markierungsstil in der Verbindungsmitte fest und zeigt Richtungsindikatoren in der Verbindungsmitte an.

![Markierungen in der Verbindungsmitte](https://mintcdn.com/dripart/7xbDXwziA_DEy9eI/images/interface/setting/lite-graph/link-midpoint.jpg?fit=max&auto=format&n=7xbDXwziA_DEy9eI&q=85&s=8657ef27abace2e70e48f25300bde988)

## Verbindungsfreigabe

Dieser Menüabschnitt steuert derzeit hauptsächlich die zugehörigen Operationen, wenn Verbindungen freigegeben werden. Die beiden derzeit relevanten Operationen sind: **Nach der Freigabe erscheint eine Node-Empfehlungsliste, die sich auf die aktuelle Eingabe/Ausgabe bezieht** **Nach der Freigabe wird ein Suchfeld geöffnet**

### Aktion bei Verbindungsfreigabe (Shift)

  * **Standardwert** : Suchfeld
  * **Optionen** : Kontextmenü, Suchfeld, Keine Aktion
  * **Funktion** : Legt die Aktion fest, wenn Verbindungen bei gehaltener Shift-Taste freigegeben werden, also das besondere Verhalten beim Freigeben von Verbindungen bei gehaltener Shift-Taste



### Aktion bei Verbindungsfreigabe (ohne Modifikatortaste)

  * **Standardwert** : Kontextmenü
  * **Optionen** : Kontextmenü, Suchfeld, Keine Aktion
  * **Funktion** : Legt die Standardaktion beim Freigeben von Verbindungen fest und steuert das Verhalten nach dem Ziehen und Freigeben von Verbindungen



## Node

### Neue Nodes immer auf Minimalgröße verkleinern

  * **Standardwert** : Deaktiviert
  * **Funktion** : Steuert, ob neue Nodes beim Erstellen automatisch verkleinert werden. Nodes werden dann stets in minimaler Größe angezeigt, wodurch beim Hinzufügen jedoch Text abgeschnitten werden kann und die Node-Größe manuell angepasst werden muss.



### DOM-Element-Clipping aktivieren (kann die Leistung beeinträchtigen)

  * **Standardwert** : Aktiviert
  * **Funktion** : Aktiviert das Clipping von DOM-Elementen (kann die Leistung beeinträchtigen). Optimiert das Rendering, kann aber die Leistung verringern.



### Mittelklick erstellt einen neuen Reroute-Node

  * **Standardwert** : Aktiviert
  * **Funktion** : Erstellt beim Mittelklick einen neuen Reroute-Node. So lassen sich schnell Reroute-Nodes zum Organisieren von Verbindungen anlegen.



### Alle Verbindungen beim Löschen von Nodes behalten

  * **Standardwert** : Aktiviert
  * **Funktion** : Umgeht Verbindungen beim Löschen von Zwischen-Nodes automatisch und versucht, Eingabe- und Ausgabe-Verbindungen beim Löschen von Nodes wiederherzustellen.



### Node beim Einrasten hervorheben

  * **Standardwert** : Aktiviert
  * **Funktion** : Hebt Nodes hervor, wenn Verbindungen auf sie gezogen werden. Bietet visuelles Feedback und zeigt verbindungsfähige Nodes an. Wenn aktiviert, wird die entsprechende Seite der Verbindung wie im folgenden Bild hervorgehoben dargestellt.

![Node beim Einrasten hervorheben](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/highlights-node.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=242f3b88d95229d99744f720cf86c935)

### Verbindung automatisch am Node-Slot einrasten

  * **Standardwert** : Aktiviert
  * **Funktion** : Rastet Verbindungen beim Ziehen auf Nodes automatisch an verfügbaren Slots ein, vereinfacht Verbindungsvorgänge und findet automatisch geeignete Eingabe-Slots.



### Tooltips aktivieren

  * **Standardwert** : Aktiviert
  * **Funktion** : Einige Node-Informationen enthalten Tooltips, darunter Parameterbeschreibungen usw. Wenn aktiviert, werden diese Tooltips beim Darüberfahren mit der Maus angezeigt, wie im folgenden Bild dargestellt.

![Tooltips aktivieren](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/interface/setting/lite-graph/tooltips.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=df329458465d6f20efea955e638c9656)

### Tooltip-Verzögerung

  * **Standardwert** : 500
  * **Bereich** : 100 - 3000
  * **Funktion** : Steuert die Verzögerung in Millisekunden, bevor ein Tooltip angezeigt wird.



### Node-Lebenszyklus-Abzeichenmodus

  * **Standardwert** : Alle anzeigen
  * **Funktion** : Steuert die Anzeige der Node-Lebenszyklus-Markierungen und zeigt Statusinformationen der Nodes an.



### Node-ID-Abzeichenmodus

  * **Standardwert** : Keine
  * **Funktion** : Steuert die Anzeige der Node-ID-Markierungen und zeigt eindeutige Node-Identifikatoren an.

![Node-ID-Abzeichenmodus](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/node-id-badge.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=ca8e1edfff6c7673f1432ba0ac2edde5)

### Node-Quell-Abzeichenmodus

  * **Standardwert** : Integrierte ausblenden
  * **Optionen** : 
    * Keine
    * Integrierte ausblenden
    * Alle anzeigen
  * **Funktion** : Steuert den Anzeigemodus der Node-Quell-Markierungen und zeigt Quellinformationen der Nodes an. Der entsprechende Anzeigeeffekt ist im folgenden Bild dargestellt. Wenn Alle anzeigen ausgewählt ist, werden Beschriftungen sowohl für Custom Nodes als auch für integrierte Nodes angezeigt, sodass Sie die entsprechende Node-Quelle bequem bestimmen können. Das entsprechende Fuchs-Logo steht für integrierte ComfyUI-Nodes.

![Node-Quell-Abzeichenmodus](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/node-source-badge.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=383afc337b63f52be2f8d3cb9e7c4ed7)

### Node-Titel per Doppelklick bearbeiten

  * **Standardwert** : Aktiviert
  * **Funktion** : Steuert, ob Sie den Node-Titel per Doppelklick bearbeiten können, um Nodes umzubenennen.



## Node-Widget

### Nachkommastellen für Float-Widget-Rundung [0 = Automatisch]

  * **Standardwert** : 0 (Automatisch)
  * **Bereich** : 0 - 6
  * **Funktion** : Legt die Anzahl der Nachkommastellen für die Rundung von Float-Widgets fest. 0 bedeutet Automatisch. Erfordert ein Neuladen der Seite.



### Standardmäßige Float-Widget-Rundung deaktivieren

  * **Standardwert** : Deaktiviert
  * **Funktion** : Steuert, ob die standardmäßige Rundung von Float-Widgets deaktiviert wird. Erfordert ein Neuladen der Seite. Kann nicht deaktiviert werden, wenn das Node-Backend eine Rundung festgelegt hat.



### Slider für Node-Widgets deaktivieren

  * **Standardwert** : Deaktiviert
  * **Funktion** : Steuert, ob Slider-Steuerelemente in Node-Widgets deaktiviert werden. Erzwingt eine Texteingabe anstelle von Slidern.



### Erweiterte Widgets immer auf allen Nodes anzeigen

  * **Standardwert** : Deaktiviert
  * **Funktion** : Wenn aktiviert, sind erweiterte Widgets immer auf allen Nodes sichtbar, ohne jeden Node einzeln aufklappen zu müssen.



### Vorschaubildformat

  * **Standardwert** : Leerer String (Originalformat verwenden)
  * **Funktion** : Legt das Format für Vorschaubilder in Bild-Widgets fest. Konvertiert in leichtgewichtige Formate wie webp, jpeg usw.



### Breite × Höhe unter der Bildvorschau anzeigen

  * **Standardwert** : Aktiviert
  * **Funktion** : Zeigt die Informationen Breite × Höhe unter Bildvorschauen an und gibt die Abmessungen des Bildes wieder.

![Breite × Höhe unter der Bildvorschau anzeigen](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/show-size.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=e7fdfd5227158a413b5b0051a6e171bf)

### Große Bildvorschauen verkleinern

  * **Standardwert** : Aktiviert
  * **Funktion** : In Nodes 2.0 wird ein großes Bild auf seinem Node als Kopie mit maximal 1024px auf der längsten Seite angezeigt, damit Workflows mit vielen Vorschauen reaktionsfähig bleiben. Deaktivieren Sie die Option, um immer das Originalbild anzuzeigen. Ausgenommen sind Raster mit mehreren Bildern: Diese behalten ihre Miniaturansichten, bis Sie ein Bild öffnen.

Klicken Sie mit der rechten Maustaste auf einen Node, dessen Ausgabe ein einzelnes Bild ist, und wählen Sie **Volle Auflösung anzeigen** , um die Originaldatei dieses Nodes anzuzeigen, oder **Herunterskalierte Vorschau anzeigen** , um zurückzukehren. Die Auswahl wird mit dem Workflow gespeichert. Der Menüeintrag erscheint nur, wenn Nodes 2.0 aktiv und diese Einstellung eingeschaltet ist. HDR-Bilder behalten in beiden Fällen ihre HDR-Vorschau. Verwenden Sie daher den HDR-Viewer für die Originaldatei.

## Zeiger

### Trackpad-Gesten aktivieren

  * **Standardwert** : Aktiviert
  * **Funktion** : Diese Einstellung aktiviert den Trackpad-Modus für den Canvas und ermöglicht Zwei-Finger-Pinch-Zoom und Ziehen.



### Doppelklick-Intervall (maximal)

  * **Standardwert** : 300
  * **Funktion** : Maximale Zeit (in Millisekunden) zwischen zwei Klicks eines Doppelklicks. Ein höherer Wert hilft, Probleme zu lösen, bei denen Doppelklicks manchmal nicht erkannt werden.



### Zeiger-Drift beim Klicken (maximale Distanz)

  * **Standardwert** : 6
  * **Funktion** : Bewegt sich der Zeiger beim Gedrückthalten der Maustaste weiter als diese Distanz, gilt die Aktion als Ziehen (statt als Klick). Hilft, versehentliche Mausbewegungen beim Klicken zu vermeiden.



## Reroute

### Spline-Versatz für Reroute

  * **Standardwert** : 20
  * **Funktion** : Legt die Glätte der Kurven auf beiden Seiten von Reroute-Nodes fest. Größere Werte machen die Kurven glatter, kleinere Werte machen sie schärfer.

![Spline-Versatz für Reroute](https://mintcdn.com/dripart/qYv6P0RgI3co7-eH/images/interface/setting/lite-graph/reroute-spline-offset.jpg?fit=max&auto=format&n=qYv6P0RgI3co7-eH&q=85&s=a76bc935bc5e37fe1b3c99129c7b5fe3)

## Smart Guides

Erfordert ComfyUI Frontend 1.61.9 oder später. Diese Einstellungen steuern das native Einrasten von Nodes und Gruppen, während Sie sie ziehen oder ihre Größe ändern. Der erste Schalter aktiviert oder deaktiviert alles; die nächsten drei deaktivieren jeweils eine Art des Einrastens. Das native Einrasten läuft nicht, solange **Immer am Raster ausrichten** aktiv ist oder solange der Custom Node Smart Guides aktiviert ist.

### An nahe Nodes, Gruppen und Verbindungen einrasten beim Ziehen und Ändern der Größe

  * **Standardwert** : Aktiviert
  * **Funktion** : Zeigt Hilfslinien an und rastet auf ausgerichtete Kanten, gleichmäßige Abstände und gerade Verbindungen ein. Halten Sie `Shift` gedrückt, um stattdessen am Raster einzurasten. Siehe [Canvas Controls](https://docs.comfy.org/de/interface/canvas-controls#intelligente-hilfslinien).



### An den Kanten anderer Nodes und Gruppen einrasten

  * **Standardwert** : Aktiviert
  * **Funktion** : Richtet das gezogene Element an den Kanten und Mittelpunkten nahe gelegener Nodes und Gruppen aus.



### Auf gleichmäßige Abstände zwischen Nodes einrasten

  * **Standardwert** : Aktiviert
  * **Funktion** : Übernimmt den Abstand, den zwei Nachbarn bereits haben, und zeigt seine Größe an.



### Einrasten, damit Verbindungen gerade werden

  * **Standardwert** : Aktiviert
  * **Funktion** : Legt sich auf die Position fest, bei der eine verbundene Leitung gerade in ihren Anschluss läuft.



### Einrastabstand (Bildschirmpixel)

  * **Standardwert** : 8
  * **Bereich** : 2 - 24
  * **Funktion** : Wie nah, in Bildschirmpixeln, das gezogene Element sein muss, bevor es einrastet.



### Abstand beim Einrasten neben einem anderen Node

  * **Standardwert** : 0
  * **Bereich** : 0 - 100
  * **Funktion** : Der Abstand, der zwischen einem gezogenen Node und dem Node, neben dem es einrastet, erhalten bleibt.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/interface/settings/lite-graph.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/interface/settings/lite-graph)

[Comfy](https://docs.comfy.org/de/interface/settings/comfy)[Erscheinungsbild](https://docs.comfy.org/de/interface/appearance)
