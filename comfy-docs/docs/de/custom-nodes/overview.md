---
url: https://docs.comfy.org/de/custom-nodes/overview/
title: Typen von ComfyUI Custom Nodes und ihre Architektur - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:54.808360+00:00
---

# Typen von ComfyUI Custom Nodes und ihre Architektur - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/overview/

## Auf dieser Seite

Nach oben

  * Client-Server-Modell
    * Nur serverseitig
    * Nur clientseitig
    * Unabhängiger Client und Server
    * Verbundener Client und Server
  * Nächste Schritte



Custom Nodes erstellen

# Typen von ComfyUI Custom Nodes und ihre Architektur

Seite kopierenSeite kopieren

Erfahren Sie, wie ComfyUI Custom Nodes funktionieren, wie das Client-Server-Modell aufgebaut ist und welche vier Node-Kategorien es gibt.

Seite kopierenSeite kopieren

Mit Custom Nodes können Sie neue Funktionen implementieren und sie mit der gesamten Community teilen. Ein Custom Node ist wie jeder Comfy-Node: Er nimmt Eingaben entgegen, verarbeitet sie und erzeugt eine Ausgabe. Während einige Custom Nodes hochkomplexe Aufgaben ausführen, erledigen viele nur eine einzige Sache. Hier ist ein Beispiel für einen einfachen Node, der ein Bild entgegennimmt und es invertiert. ![Node Unique Images](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/invert_image_node.png?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=8088073e29e8af1bc700937ecb3b77e9) Beispiele für Custom Nodes:

  * [cookiecutter-comfy-extension](https://github.com/Comfy-Org/cookiecutter-comfy-extension)
  * [ComfyUI-React-Extension-Template](https://github.com/Comfy-Org/ComfyUI-React-Extension-Template)
  * [ComfyUI_frontend_vue_basic](https://github.com/jtydhr88/ComfyUI_frontend_vue_basic)

Wenn Sie Claude Code für die Entwicklung verwenden, vermitteln die [ComfyUI Custom Node Skills](https://github.com/jtydhr88/comfyui-custom-node-skills) Claude umfassendes Wissen über das ComfyUI-Node-System, einschließlich der V3- und V1-APIs. Installieren Sie sie aus dem Claude Code Marketplace oder fügen Sie die Repository-URL hinzu, um 9 Skills zu erhalten, die Node-Grundlagen, Eingänge, Ausgänge, Datentypen, erweiterte Muster, Frontend-Erweiterungen und Paketierung abdecken.

## Client-Server-Modell

Comfy läuft in einem Client-Server-Modell. Der Server, geschrieben in Python, übernimmt die eigentliche Arbeit: Datenverarbeitung, Modelle, Bilddiffusion usw. Der Client, geschrieben in JavaScript, ist für die Benutzeroberfläche zuständig. Comfy kann auch im API-Modus verwendet werden, in dem ein Workflow von einem Nicht-Comfy-Client (etwa einer anderen UI oder einem Kommandozeilenskript) an den Server gesendet wird. Custom Nodes lassen sich in eine von vier Kategorien einordnen:

### Nur serverseitig

Die Mehrheit der Custom Nodes läuft ausschließlich serverseitig, indem eine Python-Klasse definiert wird, die die Eingabe- und Ausgabetypen festlegt und eine Funktion bereitstellt, die aufgerufen werden kann, um Eingaben zu verarbeiten und eine Ausgabe zu erzeugen.

### Nur clientseitig

Einige wenige Custom Nodes bieten eine Änderung an der Client-UI, fügen aber keine Kernfunktionalität hinzu. Trotz des Namens fügen sie dem System möglicherweise nicht einmal neue Nodes hinzu.

### Unabhängiger Client und Server

Custom Nodes können zusätzliche Serverfunktionen und zusätzliche (zugehörige) UI-Funktionen bereitstellen (etwa ein neues Widget für einen neuen Datentyp). In den meisten Fällen kann die Kommunikation zwischen Client und Server durch die Datenflusssteuerung von Comfy übernommen werden.

### Verbundener Client und Server

In einer kleinen Anzahl von Fällen müssen die UI-Funktionen und der Server direkt miteinander interagieren.

Jeder Node, der eine Client-Server-Kommunikation erfordert, ist nicht mit der Verwendung über die API kompatibel.

## Nächste Schritte

## Erste Schritte

Erstellen und registrieren Sie Schritt für Schritt einen funktionierenden Custom Node.

## Python (Backend)

Der Vertrag der Node-Klasse: Eigenschaften, Eingänge, Rückgabetypen.

## JavaScript (UI)

Erweitern Sie das ComfyUI-Frontend aus Ihrem Node-Paket heraus.

## Paketieren & Veröffentlichen

Veröffentlichen Sie Ihren Node in der Comfy Registry.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/overview.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/overview)

[Übersicht](https://docs.comfy.org/de/custom-nodes/intro)[Ihren ersten Node erstellen](https://docs.comfy.org/de/custom-nodes/walkthrough)
