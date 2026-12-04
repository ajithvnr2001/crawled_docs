---
url: https://docs.comfy.org/de/troubleshooting/custom-node-issues/
title: Probleme mit Custom Nodes beheben - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:38.077697+00:00
---

# Probleme mit Custom Nodes beheben - ComfyUI

> Source: https://docs.comfy.org/de/troubleshooting/custom-node-issues/

## Auf dieser Seite

Nach oben

  * Alle Custom Nodes deaktivieren
  * Was ist die binäre Suche?
  * Zwei Methoden zur Fehlerbehebung
  * Binäre Suche zur Fehlerbehebung verwenden
    * 1\. Fehlerbehebung bei den Frontend-Erweiterungen der Custom Nodes
    * 2\. Allgemeine Fehlerbehebung bei Custom Nodes
  * So beheben Sie das Problem
    * Option 1: Node aktualisieren
    * Option 2: Node ersetzen
    * Option 3: Problem melden
    * Option 4: Node entfernen oder deaktivieren
  * Probleme melden
    * Bei Problemen mit einem bestimmten Custom Node
    * Bei Problemen mit dem ComfyUI-Core
    * Bei Problemen mit der Desktop-App
    * Bei Problemen mit dem Frontend



Fehlerbehebung

# Probleme mit Custom Nodes beheben

Seite kopierenSeite kopieren

Probleme mit Custom Nodes in ComfyUI beheben: alle mit —disable-all-custom-nodes deaktivieren, dann per Binärsuche isolieren, reparieren oder entfernen.

Seite kopierenSeite kopieren

Im Folgenden finden Sie das allgemeine Vorgehen bei der Fehlerbehebung von Problemen mit Custom Nodes:

## Alle Custom Nodes deaktivieren

  * Desktop-Benutzer

  * Manuelle Installation

  * Portable




Starten Sie Comfy Desktop mit deaktivierten Custom Nodes über das Einstellungen-Menü![Einstellungen-Menü - Custom Nodes deaktivieren](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/troubleshooting/desktop-diable-custom-node.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=81e3ec0e178c9d0852ae4d97efc1232f)oder starten Sie den Server manuell:
    
    
    cd path/to/your/comfyui
    python main.py --disable-all-custom-nodes
    
    
    
    cd ComfyUI
    python main.py --disable-all-custom-nodes
    

  * `.bat`-Datei bearbeiten

  * Über die Befehlszeile




Öffnen Sie den Ordner, in dem sich die portable Version befindet, und suchen Sie die Datei `run_nvidia_gpu.bat` oder `run_cpu.bat`![.bat-Datei bearbeiten](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/troubleshooting/Portable-disable-custom-nodes.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=e5e98abac0f8b4525791042bc4727f3b)

  1. Kopieren Sie die Datei `run_nvidia_gpu.bat` oder `run_cpu.bat` und benennen Sie sie in `run_nvidia_gpu_disable_custom_nodes.bat` um
  2. Öffnen Sie die kopierte Datei mit Notepad
  3. Fügen Sie den Parameter `--disable-all-custom-nodes` zur Datei hinzu, oder kopieren Sie die unten stehenden Parameter in eine `.txt`-Datei und benennen Sie die Datei in `run_nvidia_gpu_disable_custom_nodes.bat` um


    
    
    .\python_embeded\python.exe -s ComfyUI\main.py --disable-all-custom-nodes  --windows-standalone-build
    pause
    

  4. Speichern Sie die Datei und schließen Sie sie
  5. Doppelklicken Sie auf die Datei, um sie auszuführen. Wenn alles normal verläuft, sollten Sie sehen, dass ComfyUI startet und die Custom Nodes deaktiviert sind



![ComfyUI-Fehlerbehebung](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/troubleshooting/portable-disable-custom-nodes-cml-1.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=168ab7a2fa8c72a324b13e7aa0605721)

  1. Wechseln Sie in den Ordner, in dem sich die portable Version befindet
  2. Öffnen Sie das Terminal, indem Sie mit der rechten Maustaste auf das Menü klicken → Open terminal ![ComfyUI-Fehlerbehebung](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/troubleshooting/portable-disable-custom-nodes-cml-2.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=e94076e9febdd73b763aa4ad31eff68b)
  3. Stellen Sie sicher, dass der Ordnername dem aktuellen Verzeichnis der portablen Version entspricht
  4. Geben Sie den folgenden Befehl ein, um ComfyUI über die portable Python-Version zu starten und die Custom Nodes zu deaktivieren


    
    
    .\python_embeded\python.exe -s ComfyUI\main.py --disable-all-custom-nodes
    

**Ergebnisse:**

  * ✅ **Problem verschwindet** : Ein Custom Node verursacht das Problem → Fahren Sie mit Schritt 2 fort
  * ❌ **Problem bleibt bestehen** : Kein Custom-Node-Problem → Problem melden



## Was ist die binäre Suche?

In diesem Dokument stellen wir die binäre Suche zur Fehlerbehebung bei Problemen mit Custom Nodes vor: Sie prüfen jeweils die Hälfte der Custom Nodes, bis Sie den problematischen Node finden. Das genaue Vorgehen entnehmen Sie dem folgenden Flussdiagramm: Aktivieren Sie jeweils die Hälfte der aktuell deaktivierten Nodes und prüfen Sie, ob das Problem auftritt, bis Sie erkennen, welcher Custom Node das Problem verursacht.

## Zwei Methoden zur Fehlerbehebung

In diesem Dokument unterteilen wir Custom Nodes für die Fehlerbehebung in zwei Typen: ![Typen von Custom Nodes](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/troubleshooting/custom_node_type.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=de35f5f9b582df8a3825b1103e8500fa)

  * A: Custom Nodes mit Frontend-Erweiterungen
  * B: Reguläre Custom Nodes

Betrachten wir zunächst die möglichen Probleme und Ursachen bei den verschiedenen Typen von Custom Nodes:

  * Custom Nodes mit Frontend-Erweiterungen

  * Reguläre Custom Nodes




Bei Custom Nodes können wir uns vorrangig um diejenigen mit Frontend-Erweiterungen kümmern, da sie die meisten Probleme verursachen. Ihre wichtigsten Konflikte entstehen durch Inkompatibilitäten mit Aktualisierungen der ComfyUI-Frontend-Version.Häufige Probleme sind:

  * Workflows werden nicht ausgeführt
  * Einige Nodes können keine Vorschaubilder anzeigen (z. B. der Node Save Image)
  * Falsch ausgerichtete UI-Elemente
  * Kein Zugriff auf das ComfyUI-Frontend
  * Vollständig defekte UI oder leerer Bildschirm
  * Keine normale Kommunikation mit dem ComfyUI-Backend
  * Node-Verbindungen funktionieren nicht richtig
  * Und mehr

Häufige Ursachen für diese Probleme:

  * Änderungen am Frontend während der Updates, an die sich die Custom Nodes noch nicht angepasst haben
  * Sie aktualisieren ComfyUI, ohne die Custom Nodes synchron mit zu aktualisieren, obwohl die Autoren bereits kompatible Versionen veröffentlicht haben
  * Die Autoren haben die Wartung eingestellt, sodass die Erweiterungen der Custom Nodes nicht mehr mit dem ComfyUI-Frontend kompatibel sind



Wenn das Problem nicht durch die Frontend-Erweiterungen der Custom Nodes verursacht wird, hängen die Probleme oft mit Abhängigkeiten zusammen. Häufige Probleme sind:

  * Fehler „Failed to import“ in der Konsole bzw. den Protokollen
  * Fehlende Nodes werden auch nach der Installation und einem Neustart noch als fehlend angezeigt
  * ComfyUI stürzt ab oder startet nicht
  * Und mehr

Häufige Ursachen für diese Fehler:

  * Custom Nodes, die zusätzliche Wheels wie ComfyUI-Nunchaku benötigen
  * Custom Nodes, die strikte Abhängigkeitsversionen verwenden (z. B. `torch==2.4.1`), während andere Plugins andere Versionen verwenden (z. B. `torch>=2.4.2`), was nach der Installation zu Konflikten führt
  * Netzwerkprobleme, die eine erfolgreiche Installation der Abhängigkeiten verhindern

Wenn Probleme mit den gegenseitigen Abhängigkeiten und Versionen der Python-Umgebung zusammenhängen, wird die Fehlerbehebung komplexer und erfordert Kenntnisse im Management der Python-Umgebung, einschließlich der Frage, wie Abhängigkeiten installiert und deinstalliert werden

## Binäre Suche zur Fehlerbehebung verwenden

Von diesen beiden Arten von Problemen mit Custom Nodes treten Konflikte zwischen Frontend-Erweiterungen von Custom Nodes und ComfyUI häufiger auf. Diese Nodes behandeln wir daher zuerst. So gehen Sie bei der Fehlerbehebung insgesamt vor:

### 1\. Fehlerbehebung bei den Frontend-Erweiterungen der Custom Nodes

1

Alle Frontend-Erweiterungen von Drittanbietern deaktivieren

![Alle Frontend-Erweiterungen von Plugins deaktivieren](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/troubleshooting/disable_3rd_party.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=ae3bfc32cbe98dce9fdce7874cdf6516)Suchen Sie nach dem Start von ComfyUI in den Einstellungen das Menü `Extensions` und folgen Sie den im Bild gezeigten Schritten, um alle Erweiterungen von Drittanbietern zu deaktivieren

Wenn Sie die ComfyUI-Oberfläche nicht öffnen können, überspringen Sie einfach den Abschnitt zur Fehlerbehebung der Frontend-Erweiterungen und fahren Sie mit Allgemeine Vorgehensweise zur Fehlerbehebung bei Custom Nodes fort

2

ComfyUI neustarten

Nachdem Sie Frontend-Erweiterungen zum ersten Mal deaktiviert haben, empfiehlt es sich, ComfyUI neu zu starten, damit alle Frontend-Erweiterungen zuverlässig deaktiviert sind

  * Wenn das Problem verschwindet, wurde es durch Frontend-Erweiterungen von Custom Nodes verursacht, und wir können mit der Fehlerbehebung per binärer Suche fortfahren
  * Wenn das Problem weiterhin besteht, wurde es nicht durch Frontend-Erweiterungen verursacht. Bitte sehen Sie sich die anderen Vorgehensweisen zur Fehlerbehebung in diesem Dokument an



3

Problematische Nodes per binärer Suche finden

Verwenden Sie die zu Beginn dieses Dokuments beschriebene Methode und aktivieren Sie jeweils die Hälfte der Custom Nodes, bis Sie den problematischen Node gefunden haben![Frontend-Erweiterungen aktivieren](https://mintcdn.com/dripart/NmGUk_QSXQXRVtZP/images/troubleshooting/enable_extensions.jpg?fit=max&auto=format&n=NmGUk_QSXQXRVtZP&q=85&s=9ba859462bdd883cdecd0ab8df40ad62)Aktivieren Sie nach dem Bild die Hälfte der Frontend-Erweiterungen. Beachten Sie: Wenn die Namen von Erweiterungen ähnlich sind, stammen sie wahrscheinlich von den Frontend-Erweiterungen desselben Custom Node

4

Weitere Aktionen

Wenn Sie den problematischen Custom Node gefunden haben, sehen Sie bitte im Abschnitt zur Problembehebung dieses Dokuments nach, um die Probleme mit dem Custom Node zu beheben

Mit dieser Methode müssen Sie ComfyUI nicht mehrfach neu starten: Laden Sie ComfyUI einfach nach dem Aktivieren bzw. Deaktivieren von Frontend-Erweiterungen von Custom Nodes neu. Außerdem beschränkt sich Ihre Fehlerbehebung auf Nodes mit Frontend-Erweiterungen, was die Reichweite der Suche erheblich eingrenzt.

### 2\. Allgemeine Fehlerbehebung bei Custom Nodes

1

Custom Nodes per binärer Suche finden

Für die Lokalisierung per binärer Suche gibt es neben der manuellen Suche auch eine automatisierte binäre Suche mit comfy-cli, wie unten beschrieben:

  * Comfy CLI verwenden (EMPFOHLEN)

  * Manuelle binäre Suche




Die Verwendung von Comfy CLI erfordert einige Erfahrung mit der Befehlszeile. Wenn Sie sich damit nicht wohlfühlen, nutzen Sie stattdessen die manuelle binäre Suche.Wenn Sie [Comfy CLI](https://docs.comfy.org/de/comfy-cli/getting-started) installiert haben, können Sie das automatisierte Bisect-Werkzeug verwenden, um den problematischen Node zu finden:
    
    
    # Eine Bisect-Sitzung starten
    comfy-cli node bisect start
    
    # Folgen Sie den Aufforderungen:
    # - Testen Sie ComfyUI mit den aktuell aktivierten Nodes
    # - Als „gut“ markieren, wenn das Problem nicht mehr auftritt: comfy-cli node bisect good
    # - Als „schlecht“ markieren, wenn das Problem weiterhin besteht: comfy-cli node bisect bad
    # - Wiederholen, bis der problematische Node identifiziert ist
    
    # Nach Abschluss zurücksetzen
    comfy-cli node bisect reset
    

Das Bisect-Werkzeug aktiviert/deaktiviert Nodes automatisch und führt Sie durch den Prozess.

Bevor Sie beginnen, **erstellen Sie bitte eine Sicherung** Ihres Ordners `custom_nodes`, falls etwas schiefgeht.

Wenn Sie den Vorgang lieber manuell durchführen möchten oder Comfy CLI nicht installiert haben, folgen Sie den untenstehenden Schritten:

1

Temporäre Ordner erstellen

Bevor Sie beginnen, wechseln Sie in den Ordner `<YOUR_COMFYUI_FOLDER>\ComfyUI\`

  * Windows

  * macOS/Linux

  * Cloud/Colab




  * **Alle Custom Nodes sichern** : Kopieren Sie `custom_nodes` und benennen Sie den Ordner in `custom_nodes_backup` um
  * **Einen temporären Ordner erstellen** : Erstellen Sie einen Ordner mit dem Namen `custom_nodes_temp`

Oder verwenden Sie die folgende Befehlszeile zum Sichern:
    
    
    # Sicherung und temporären Ordner erstellen
    mkdir "%USERPROFILE%\custom_nodes_backup"
    mkdir "%USERPROFILE%\custom_nodes_temp"
    
    # Gesamten Inhalt sichern
    xcopy "custom_nodes\*" "%USERPROFILE%\custom_nodes_backup\" /E /H /Y
    

Sichern Sie den Ordner custom_nodes manuell. Oder verwenden Sie zum Sichern den folgenden Befehl:
    
    
    # Backup und temporären Ordner erstellen
    mkdir ~/custom_nodes_backup
    mkdir ~/custom_nodes_temp
    
    # Alle Inhalte sichern
    cp -r custom_nodes/* ~/custom_nodes_backup/
    
    
    
    # Backup- und temporären Ordner erstellen
    mkdir /content/custom_nodes_backup
    mkdir /content/custom_nodes_temp
    
    # Alle Inhalte sichern
    cp -r /content/ComfyUI/custom_nodes/* /content/custom_nodes_backup/
    

2

Alle Custom Nodes auflisten

  * Windows

  * macOS/Linux

  * Cloud/Colab




Da Windows über eine grafische Oberfläche verfügt, können Sie diesen Schritt überspringen, es sei denn, Sie verwenden ausschließlich die Befehlszeile
    
    
    dir custom_nodes
    
    
    
    ls custom_nodes/
    
    
    
    ls /content/ComfyUI/custom_nodes/
    

3

Nodes in zwei Hälften aufteilen

Angenommen, Sie haben 8 Custom Nodes. Verschieben Sie die erste Hälfte in den temporären Ordner:

  * Windows

  * macOS/Linux

  * Cloud/Colab



    
    
    # Erste Hälfte (Nodes 1-4) in den temporären Ordner verschieben
    move "custom_nodes\node1" "%USERPROFILE%\custom_nodes_temp\"
    move "custom_nodes\node2" "%USERPROFILE%\custom_nodes_temp\"
    move "custom_nodes\node3" "%USERPROFILE%\custom_nodes_temp\"
    move "custom_nodes\node4" "%USERPROFILE%\custom_nodes_temp\"
    
    
    
    # Erste Hälfte (Nodes 1-4) in den temporären Ordner verschieben
    mv custom_nodes/node1 ~/custom_nodes_temp/
    mv custom_nodes/node2 ~/custom_nodes_temp/
    mv custom_nodes/node3 ~/custom_nodes_temp/
    mv custom_nodes/node4 ~/custom_nodes_temp/
    
    
    
    # Erste Hälfte (Nodes 1-4) in den temporären Ordner verschieben
    mv /content/ComfyUI/custom_nodes/node1 /content/custom_nodes_temp/
    mv /content/ComfyUI/custom_nodes/node2 /content/custom_nodes_temp/
    mv /content/ComfyUI/custom_nodes/node3 /content/custom_nodes_temp/
    mv /content/ComfyUI/custom_nodes/node4 /content/custom_nodes_temp/
    

4

ComfyUI testen

Starten Sie ComfyUI wie gewohnt.
    
    
    python main.py
    

5

Ergebnisse interpretieren

  * **Problem besteht weiterhin** : Das Problem liegt in den verbleibenden Nodes (5-8).
  * **Problem verschwindet** : Das Problem lag in den verschobenen Nodes (1-4).



6

Eingrenzen

  * Wenn das Problem weiterhin besteht: Verschieben Sie die Hälfte der verbleibenden Nodes (z. B. Nodes 7-8) in den temporären Ordner.
  * Wenn das Problem nicht mehr auftritt: Verschieben Sie die Hälfte der Nodes aus dem temporären Ordner (z. B. Nodes 3-4) zurück nach custom_nodes.



7

Wiederholen, bis Sie den einzelnen problematischen Node gefunden haben

  * Wiederholen Sie den Vorgang, bis Sie den einzelnen problematischen Node gefunden haben.



## So beheben Sie das Problem

Sobald Sie den problematischen Custom Node identifiziert haben:

### Option 1: Node aktualisieren

  1. Prüfen Sie im ComfyUI Manager, ob ein Update verfügbar ist
  2. Aktualisieren Sie den Node und testen Sie erneut



### Option 2: Node ersetzen

  1. Suchen Sie nach alternativen Custom Nodes mit ähnlicher Funktionalität
  2. Prüfen Sie die [ComfyUI Registry](https://registry.comfy.org) auf Alternativen



### Option 3: Problem melden

Wenden Sie sich an den Entwickler des Custom Node:

  1. Finden Sie das GitHub-Repository des Node
  2. Erstellen Sie ein Issue mit: 
     * Ihrer ComfyUI-Version
     * Fehlermeldungen/Protokollen
     * Schritten zur Reproduktion
     * Ihrem Betriebssystem



### Option 4: Node entfernen oder deaktivieren

Wenn keine Lösung verfügbar ist und Sie die Funktionalität nicht benötigen:

  1. Entfernen Sie den problematischen Node aus `custom_nodes/` oder deaktivieren Sie ihn in der Oberfläche des ComfyUI Manager
  2. Starten Sie ComfyUI neu



## Probleme melden

Wenn das Problem nicht durch Custom Nodes verursacht wird, lesen Sie die allgemeine [Übersicht zur Fehlerbehebung](https://docs.comfy.org/de/troubleshooting/overview) für weitere häufige Probleme.

### Bei Problemen mit einem bestimmten Custom Node

Wenden Sie sich an die Entwicklerin oder den Entwickler des Custom Node:

  * Suchen Sie das GitHub-Repository des Node
  * Erstellen Sie ein Issue mit Ihrer ComfyUI-Version, Fehlermeldungen, Schritten zum Reproduzieren und Ihrem Betriebssystem
  * Prüfen Sie die Dokumentation und die Issues-Seite des Node auf bekannte Probleme



### Bei Problemen mit dem ComfyUI-Core

  * **GitHub** : [ComfyUI Issues](https://github.com/Comfy-Org/ComfyUI/issues)
  * **Forum** : [Offizielles ComfyUI-Forum](https://forum.comfy.org/)



### Bei Problemen mit der Desktop-App

  * **GitHub** : [Comfy Desktop Issues](https://github.com/Comfy-Org/Comfy-Desktop/issues)



### Bei Problemen mit dem Frontend

  * **GitHub** : [ComfyUI Frontend Issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)



Bei allgemeinen Installations-, Modell- oder Leistungsproblemen lesen Sie unsere Seiten [Übersicht zur Fehlerbehebung](https://docs.comfy.org/de/troubleshooting/overview) und [Modellprobleme](https://docs.comfy.org/de/troubleshooting/model-issues).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/troubleshooting/custom-node-issues.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/troubleshooting/custom-node-issues)

[Modellprobleme](https://docs.comfy.org/de/troubleshooting/model-issues)[Mitwirken](https://docs.comfy.org/de/community/contributing)
