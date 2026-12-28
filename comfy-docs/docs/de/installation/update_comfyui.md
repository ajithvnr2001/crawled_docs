---
url: https://docs.comfy.org/de/installation/update_comfyui/
title: ComfyUI aktualisieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-28T17:34:45.717093+00:00
---

# ComfyUI aktualisieren - ComfyUI

> Source: https://docs.comfy.org/de/installation/update_comfyui/

## Auf dieser Seite

Nach oben

  * ComfyUI aktualisieren
  * ComfyUI-Versionstypen
  * Was muss beim Aktualisieren von ComfyUI aktualisiert werden?
  * Häufige Probleme beim Aktualisieren
    * Fehlendes oder veraltetes Frontend, fehlende oder veraltete Workflow-Vorlagen und Nodes nach Aktualisierungen
    * Kernabhängigkeiten ordnungsgemäß aktualisieren
    * Fehlerbehebung bei der Aktualisierung von Kernabhängigkeiten
    * Warum finde ich nach dem Aktualisieren keine neuen Funktionen?
    * Zwischen Entwicklungsversion (Nightly) und stabiler Version (Release) wechseln
    * Was tun, wenn nach Aktualisierungen Fehler auftreten?
    * Über neue Funktionen auf dem Laufenden bleiben



Portable (Self-Hosted)

# ComfyUI aktualisieren

Seite kopierenSeite kopieren

ComfyUI aktualisieren: Portable-Skripte, Desktop-Updates und git pull für manuelle Installationen, dazu Lösungen für häufige Probleme.

Seite kopierenSeite kopieren

Die Aktualisierung von ComfyUI für die verschiedenen Installationsmethoden wird bereits in diversen Abschnitten behandelt. Dieser umfassende Leitfaden fasst jedoch alle Aktualisierungsverfahren zusammen, damit Sie klar nachvollziehen können, wie Sie ComfyUI aktualisieren.

## ComfyUI aktualisieren

  * Portable

  * Desktop

  * Manuelle Installation




ComfyUI Portable bietet praktische Batch-Skripte für einfache Updates.

### Speicherort der Update-Skripte

Im Ordner `update` in Ihrem Portable-Installationsverzeichnis finden Sie die folgenden Update-Skripte:
    
    
    ComfyUI_windows_portable
    └─ 📂update
       ├── update.py
       ├── update_comfyui.bat                           // Auf die neueste Entwicklungsversion aktualisieren
       ├── update_comfyui_stable.bat                    // Auf die neueste stabile Version aktualisieren
       └── update_comfyui_and_python_dependencies.bat   // ⚠️ GEFAHR: Installiert Abhängigkeiten neu - kann Konflikte verursachen
    

Sorgen Sie während der Aktualisierung für eine stabile Internetverbindung.

**⚠️ GEFAHR: Verwenden Sie`update_comfyui_and_python_dependencies.bat` mit äußerster Vorsicht!**Dieses Skript ist gründlicher als reguläre Updates und führt folgende Aktionen aus:

  * ✅ Aktualisiert den ComfyUI-Code selbst
  * ✅ Aktualisiert PyTorch für das **Standard-Nvidia-Portable** (derzeit **CUDA 13.0 / cu130** , Python 3.13)
  * ✅ Installiert ALLE Python-Abhängigkeiten neu

**Legacy Nvidia portable (CUDA 12.6 / cu126):** Wenn Sie das separate Portable-Paket für Nvidia-**10-Serie und ältere GPUs** installiert haben, verwendet dieser Build **CUDA 12.6** und Python 3.12. Betrachten Sie cu130 nicht als das richtige Ziel für dieses Paket. Installieren Sie PyTorch mit dem zu diesem Portable passenden cu126-Wheel-Index neu oder aktualisieren Sie es damit. Alternativ können Sie das cu126-Paket erneut über die [Anleitung zur Portable-Installation](https://docs.comfy.org/de/installation/comfyui_portable_windows) herunterladen.**Risiken:**

  * Kann Abhängigkeitskonflikte mit Ihrer bestehenden Umgebung verursachen
  * Kann Custom Nodes unbrauchbar machen, die auf bestimmte Paketversionen angewiesen sind
  * Kann manuell konfigurierte Pakete überschreiben
  * Bei einem cu126-Portable (oder einem anderen Portable außerhalb von cu130) kann das blinde Erzwingen eines cu130-Wheels den GPU-Start verhindern

**⚠️ Verwenden Sie dieses Skript nur, wenn:**

  * Sie Abhängigkeitsprobleme beheben müssen
  * Sie größere Versionsupdates durchführen
  * Verwenden Sie für tägliche Updates stattdessen `update_comfyui.bat`

**Bevor Sie dieses Skript ausführen:**

  1. **Sichern Sie Ihre gesamte ComfyUI-Installation**
  2. Dokumentieren Sie alle benutzerdefinierten Paketversionen, die Sie installiert haben
  3. Bestätigen Sie, welches Portable-Paket Sie besitzen (cu130 Standard vs. cu126 Legacy). Siehe [ComfyUI Portable for Windows](https://docs.comfy.org/de/installation/comfyui_portable_windows)
  4. Seien Sie darauf vorbereitet, Custom Nodes bei Bedarf neu zu installieren



Um ComfyUI zu aktualisieren, öffnen Sie das [Manage-Panel](https://docs.comfy.org/de/installation/desktop/usage/build-management#comfyui-aktualisieren) und verwenden Sie die Registerkarte **Overview**. Sie können zwischen den Update-Kanälen **Stable** (Standard) und **Latest on GitHub** wählen.Die Desktop-App selbst aktualisiert sich automatisch und ist von den Updates der ComfyUI-Instanz getrennt.

Bei einer manuell installierten ComfyUI sind Git-Befehle erforderlich, um Updates durchzuführen.

### Voraussetzungen für das Update

Stellen Sie sicher, dass [Git](https://git-scm.com/downloads) auf Ihrem System installiert ist und dass ComfyUI über einen Git-Clone installiert wurde.

### Update durchführen

1

Virtuelle Umgebung aktivieren

Aktivieren Sie zunächst die virtuelle Python-Umgebung von ComfyUI (falls Sie eine verwenden):
    
    
    # Für die Conda-Umgebung
    conda activate comfyui
    
    # Für die venv-Umgebung
    # Windows
    venv\Scripts\activate
    # macOS/Linux  
    source venv/bin/activate
    

2

Neuesten Code abrufen

Wechseln Sie in Ihr ComfyUI-Installationsverzeichnis und rufen Sie den neuesten Code ab:
    
    
    cd <ComfyUI-installation-path>
    git pull
    

3

Abhängigkeiten aktualisieren

Installieren oder aktualisieren Sie die Abhängigkeitspakete von ComfyUI:
    
    
    pip install -r requirements.txt
    

Stellen Sie sicher, dass Sie sich in der virtuellen Umgebung von ComfyUI befinden, um eine Verunreinigung der Python-Umgebung auf Systemebene zu vermeiden

4

ComfyUI neustarten

Starten Sie ComfyUI nach dem Update neu:
    
    
    python main.py
    

### Version wechseln (optional)

Um zu einer bestimmten Version zu wechseln, verwenden Sie diese Befehle:
    
    
    # Commit-Verlauf anzeigen
    git log --oneline
    
    # Zu einem bestimmten Commit wechseln
    git checkout <commit-hash>
    
    # Zur neuesten Version zurückkehren
    git checkout master
    

Regelmäßige Updates werden für die neuesten Funktionen und Sicherheitskorrekturen empfohlen, stabile Versionen hingegen für die Systemstabilität

## ComfyUI-Versionstypen

Je nach Ihrer Installationsmethode bietet ComfyUI mehrere Installationsversionen. Die folgenden Links enthalten Anweisungen zum Aktualisieren der jeweiligen Version.

Comfy Desktop

Comfy Desktop unterstützt die eigenständige Installation unter **Windows** , **macOS (Apple Silicon)** und **Linux** (AppImage und `.deb`).

  * Die Quelle liegt auf [GitHub](https://github.com/Comfy-Org/Comfy-Desktop)



Desktop-Installationen verwenden standardmäßig die **stable** -Version von ComfyUI. Wenn Sie alle neuesten Commits erhalten möchten, verwenden Sie die portable Version oder eine manuelle Git-Installation, oder stellen Sie den Update-Kanal eines Builds auf **Latest on GitHub** um.

## Installationsanleitung für Comfy Desktop

Windows 10 oder neuer, macOS auf Apple Silicon oder Linux. Die Anleitung enthält für jedes System einen eigenen Tab.

ComfyUI Portable (Windows, Erweitert)

ComfyUI Portable ist ein Windows-Paket mit einer eigenen eingebetteten Python-Umgebung. Es richtet sich an erfahrene Benutzer, die die neuesten Commits wünschen und Updates sowie Abhängigkeiten selbst verwalten möchten. Wenn Sie neu bei ComfyUI sind und eine NVIDIA- oder AMD-GPU besitzen, installieren Sie stattdessen Comfy Desktop.

## Installationsanleitung für ComfyUI Portable (Windows)

Pakete für **NVIDIA-** , **AMD-** und **Intel** -GPUs unter **Windows**. Für die **CPU-only** -Nutzung führen Sie `advanced\run_cpu.bat` im Ordner des NVIDIA-Pakets aus. Entpacken Sie das Archiv und starten Sie ComfyUI. Kein Installationsprogramm.

Manuelle Installation

## Anleitung zur manuellen Installation von ComfyUI

Unterstützt alle Systemtypen und GPU-Typen (Nvidia, AMD, Intel, Apple Silicon, Ascend NPU, Cambricon MLU)

## Was muss beim Aktualisieren von ComfyUI aktualisiert werden?

Ein Update von ComfyUI besteht im Wesentlichen aus zwei Komponenten:

  1. Den Kerncode von ComfyUI aktualisieren
  2. Die Kernabhängigkeiten von ComfyUI aktualisieren, einschließlich der erforderlichen Python-Abhängigkeiten und der funktionalen Abhängigkeitspakete von ComfyUI

**Kerncode** : Neue Nodes, Unterstützung neuer Modelle, neue Funktionen usw. **Kernabhängigkeiten** : Umfassen hauptsächlich die Frontend-Funktionalität von ComfyUI, Workflow-Vorlagen, die Node-Hilfedokumentation usw.
    
    
    comfyui-frontend-package   # Frontend-Funktionalität von ComfyUI
    comfyui-workflow-templates # Workflow-Vorlagen von ComfyUI  
    comfyui-embedded-docs      # Node-Hilfedokumentation von ComfyUI
    comfy-kitchen              # Zentrale Dienstprogramme von ComfyUI
    comfy-aimdo                # Zentrale Dienstprogramme von ComfyUI
    

Diese Kernabhängigkeiten werden in separaten Repositories gepflegt:

  * [ComfyUI_frontend](https://github.com/Comfy-Org/ComfyUI_frontend/) \- Frontend-Oberfläche und interaktive Funktionen
  * [workflow_templates](https://github.com/Comfy-Org/workflow_templates) \- Vorgefertigte Workflow-Vorlagen
  * [comfyui-embedded-docs](https://github.com/Comfy-Org/embedded-docs) \- Node-Hilfedokumentation
  * [comfy-kitchen](https://github.com/Comfy-Org/comfy-kitchen) \- Schnelle Kernel-Bibliothek für Diffusion-Inferenz mit mehreren Compute-Backends
  * [comfy-aimdo](https://github.com/Comfy-Org/comfy-aimdo) \- AI Model Demand Offloading Allocator

Wichtig ist, den Unterschied zwischen Entwicklungsversionen (nightly) und stabilen Versionen (release) zu verstehen:

  * **Entwicklungsversion (nightly)** : Code des neuesten Commits, der Ihnen Zugriff auf die neuesten Funktionen bietet, aber potenzielle Probleme enthalten kann
  * **Stabile Version (release)** : Basiert auf stabilen Releases, liegt in der Regel hinter den Entwicklungsversionen zurück, bietet aber höhere Stabilität. Wir unterstützen stabile Versionen, sobald Funktionen getestet und stabilisiert sind.

Häufig stellen Sie bei Updates fest, dass Sie sich auf Release-Versionen oder im Standard-Kanal **Stable** von Desktop befinden, benötigte Funktionen aber nur in Entwicklungs-/Nightly-Builds verfügbar sind. Wechseln Sie in **Desktop** im [Manage-Panel](https://docs.comfy.org/de/installation/desktop/usage/build-management#comfyui-aktualisieren) auf der Registerkarte **Overview** zu **Latest on GitHub**. Bei portablen oder manuellen Installationen prüfen Sie, ob Ihre lokale Datei `ComfyUI/requirements.txt` mit den [Abhängigkeiten der Nightly-Version](https://github.com/Comfy-Org/ComfyUI/blob/master/requirements.txt) übereinstimmt, um festzustellen, ob alle Abhängigkeiten die neuesten Funktionen unterstützen.

## Häufige Probleme beim Aktualisieren

### Fehlendes oder veraltetes Frontend, fehlende oder veraltete Workflow-Vorlagen und Nodes nach Aktualisierungen

  * Abhängigkeiten nicht ordnungsgemäß aktualisiert

  * Fehler bei Abhängigkeitsupdates




Nutzer verwenden häufig nur den Befehl `git pull`, um den ComfyUI-Code zu aktualisieren, **vernachlässigen aber die Aktualisierung der Kernabhängigkeiten** , was zu folgenden Problemen führt:

  * Frontend-Funktionalität fehlt oder ist fehlerhaft
  * Neu hinzugefügte Workflow-Vorlagen können nicht gefunden werden
  * Veraltete oder fehlende Node-Hilfedokumentation
  * Neuen Funktionen fehlt die entsprechende Frontend-Unterstützung

Führen Sie nach dem Befehl `git pull` in der entsprechenden ComfyUI-Umgebung `pip install -r requirements.txt` aus, um die Abhängigkeiten zu aktualisieren.

Wenn Aktualisierungen von Abhängigkeiten fehlschlagen, liegt das häufig an Netzwerk- oder Berechtigungsproblemen des Computers. Wenn bei Aktualisierungen Fehler bei Kernabhängigkeiten auftreten, greift das System auf ältere Versionen zurück. Beim Start sehen Sie normalerweise Protokolle wie diese:
    
    
    Falling back to the default frontend.
    ComfyUI frontend version: xxx
    

Befolgen Sie diese Schritte zur Fehlerbehebung:

  1. Verwenden Sie `pip list` in der entsprechenden Umgebung, um die aktuell installierten Abhängigkeitspakete anzuzeigen. Wenn Sie Versionsinkonsistenzen feststellen, verwenden Sie `pip install -r requirements.txt` in der ComfyUI-Umgebung, um die Aktualisierung der Abhängigkeiten erneut zu versuchen.
  2. Wenn die Probleme nach der Aktualisierung weiterhin bestehen, prüfen Sie Ihre Netzwerkverbindung. Benutzer auf dem chinesischen Festland müssen möglicherweise einen Proxy konfigurieren, um zuverlässig auf GitHub-Repositories zugreifen zu können.
  3. Wenn die Probleme weiterhin auftreten, prüfen Sie die Berechtigungen des Computers. Wenn Administratorrechte erforderlich sind, führen Sie die Befehlszeile mit Administratorrechten aus.



### Kernabhängigkeiten ordnungsgemäß aktualisieren

  * Portable

  * Manuelle Installation

  * Desktop




**Empfohlene Methode** : Verwenden Sie das Batchskript `ComfyUI_windows_portable\update\update_comfyui.bat`, das sowohl den ComfyUI-Code als auch alle Python-Abhängigkeiten aktualisiert.**Manuelles Aktualisieren der Abhängigkeiten** : Wenn Sie die Abhängigkeiten manuell aktualisieren müssen, verwenden Sie den folgenden Befehl:
    
    
    # Eingabeaufforderung im Verzeichnis der portablen Version öffnen
    .\python_embeded\python.exe -m pip install -r ComfyUI\requirements.txt
    

1

Python-Umgebung aktivieren

Wenn Sie Conda zum Verwalten von Python-Umgebungen verwenden, aktivieren Sie zuerst Ihre Umgebung:
    
    
    conda activate comfyui  # oder anderer Umgebungsname
    

2

Code aktualisieren

Navigieren Sie zum Stammverzeichnis von ComfyUI und aktualisieren Sie den Code mit Git:
    
    
    cd <ComfyUI_ROOT_PATH>
    git pull
    

3

Abhängigkeiten aktualisieren

Aktualisieren Sie die ComfyUI-Abhängigkeiten. Dieser Schritt ist entscheidend, insbesondere für das `comfyui-frontend-package`:
    
    
    pip install -r requirements.txt
    

  * **ComfyUI-Instanz + Python-Abhängigkeiten:** Verwenden Sie [Verwalten → Overview](https://docs.comfy.org/de/installation/desktop/usage/build-management#comfyui-aktualisieren) (**Stable** oder **Latest on GitHub**). Aktualisierungen der Abhängigkeiten werden normalerweise im Rahmen dieses Ablaufs angewendet.
  * **Die Desktop-App selbst:** Verwenden Sie im App-Menü **Nach Updates suchen** (getrennt vom Aktualisierungskanal von ComfyUI).
  * Installieren Sie Desktop nur als letztes Mittel neu.



### Fehlerbehebung bei der Aktualisierung von Kernabhängigkeiten

Wenn Aktualisierungen der Kernabhängigkeiten fehlschlagen, befolgen Sie diese Schritte zur Fehlerbehebung:

1

Netzwerkverbindung prüfen

Wenn Sie sich auf dem chinesischen Festland befinden, stellen Sie sicher, dass Sie auf PyPI zugreifen können, oder konfigurieren Sie einen inländischen Spiegel:
    
    
    # Spiegel der Tsinghua-Universität verwenden
    pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
    

2

Kernpakete einzeln installieren

Wenn die Batch-Installation fehlschlägt, versuchen Sie, die Pakete einzeln zu installieren. **Prüfen Sie zuerst die Versionsanforderungen in`ComfyUI/requirements.txt`**:**Installieren Sie dann gemäß den angegebenen Versionen (verwenden Sie die Versionsnummern aus Ihrer requirements.txt):**
    
    
     pip install comfyui-frontend-package==<version> 
    pip install comfyui-workflow-templates==<version>
    pip install comfyui-embedded-docs==<version>
    pip install comfy-kitchen==<version>
    pip install comfy-aimdo==<version>
    

Es wird empfohlen, die genauen Versionsnummern zu verwenden, die in `ComfyUI/requirements.txt` angegeben sind. Führen Sie kein eigenständiges Upgrade auf die neuesten Versionen durch, da dies zu Kompatibilitätsproblemen führen kann.

### Warum finde ich nach dem Aktualisieren keine neuen Funktionen?

Dies ist eines der häufigsten Probleme:

  * Wenn Sie **Desktop** im Aktualisierungskanal **Stable** verwenden, können Funktionen hinter neueren GitHub-Commits zurückbleiben. Wechseln Sie im [Manage-Panel](https://docs.comfy.org/de/installation/desktop/usage/build-management#comfyui-aktualisieren) auf der Registerkarte **Overview** zum Kanal **Latest on GitHub** , wenn Sie neuere Funktionen benötigen (Latest ist möglicherweise weniger stabil).
  * Bei Portable- oder manuellen Installationen stellen Sie sicher, dass Sie die **Entwicklungsversion (Nightly)** und nicht die **stabile Version (Release)** verwenden, wenn Sie die neuesten Commits benötigen.

Stellen Sie außerdem sicher, dass die entsprechenden Abhängigkeiten während des Aktualisierungsvorgangs erfolgreich aktualisiert wurden. Wenn die Probleme nach der Aktualisierung weiterhin bestehen, lesen Sie den Abschnitt Fehlerbehebung bei Abhängigkeitsupdates, um Probleme zu diagnostizieren.

### Zwischen Entwicklungsversion (Nightly) und stabiler Version (Release) wechseln

Unterschiede zwischen den Versionen:

  * Entwicklungsversion (Nightly)

  * Stabile Version (Release)




  * **Merkmale** : Enthält den Code des neuesten Commits
  * **Vorteile** : Erleben Sie die neuesten Funktionen und Verbesserungen zuerst
  * **Risiken** : Kann unentdeckte Fehler oder instabile Faktoren enthalten
  * **Geeignet für** : Entwickler, Tester und Benutzer, die die neuesten Funktionen ausprobieren möchten



  * **Merkmale** : Getesteter und verifizierter stabiler Code
  * **Vorteile** : Hohe Stabilität, geeignet für Produktionsumgebungen
  * **Nachteile** : Funktionsupdates verzögern sich und können Wochen oder Monate hinter Entwicklungsversionen zurückliegen
  * **Geeignet für** : Benutzer, die Stabilität benötigen, und Benutzer in Produktionsumgebungen



  * Portable

  * Manuelle Installation

  * Desktop




Verwenden Sie `update_comfyui.bat` anstelle von `update_comfyui_stable.bat`:
    
    
    # Entwicklungsversion (neueste Funktionen)
    double-click: update_comfyui.bat
    
    # Stabile Version
    double-click: update_comfyui_stable.bat
    
    
    
    # Zur Entwicklungsversion wechseln
    git checkout master
    git pull
    
    # Zur neuesten stabilen Version wechseln
    git fetch --tags
    git checkout $(git describe --tags `git rev-list --tags --max-count=1`)
    

Öffnen Sie das [Manage-Panel](https://docs.comfy.org/de/installation/desktop/usage/build-management#comfyui-aktualisieren) und verwenden Sie die Registerkarte **Overview** , um den Kanal zu wechseln:

  * **Stable** (Standard): getestete Releases, können hinter neueren GitHub-Commits zurückbleiben
  * **Latest on GitHub** : verfolgt neuere Commits auf GitHub; kann weniger stabil sein

Verwenden Sie **Switch Channel** , **Update Now** oder **Duplicate & update**, je nachdem, ob der ausgewählte Kanal einen neueren Build enthält. Details finden Sie auf der Seite [Registerkarte **Overview** im Manage-Panel](https://docs.comfy.org/de/installation/desktop/usage/build-management#comfyui-aktualisieren).

### Was tun, wenn nach Aktualisierungen Fehler auftreten?

  1. **Abhängigkeiten prüfen** : Führen Sie `pip install -r requirements.txt` aus, um sicherzustellen, dass alle Abhängigkeiten aktualisiert sind
  2. **Custom Nodes prüfen** : Einige Custom Nodes sind möglicherweise mit neuen Versionen nicht kompatibel
  3. **Version zurückrollen** : Wenn die Probleme schwerwiegend sind, können Sie auf eine vorherige stabile Version zurücksetzen

Wenn Probleme auftreten, finden Sie Lösungen auf unserer Seite zur Fehlerbehebung.

## Fehlerbehebung

Erfahren Sie, wie Sie ComfyUI-Probleme beheben

### Über neue Funktionen auf dem Laufenden bleiben

  * **GitHub Releases** : Prüfen Sie die [ComfyUI Releases](https://github.com/Comfy-Org/ComfyUI/releases) auf Aktualisierungen der stabilen Version
  * **GitHub Commits** : Sehen Sie sich die [neuesten Commits](https://github.com/Comfy-Org/ComfyUI/commits/master) an, um den Entwicklungsfortschritt zu verstehen
  * **Community-Diskussion** : Folgen Sie unserem [Blog](https://blog.comfy.org) und [Twitter](https://x.com/comfyui) für die neuesten Updates



Zuletzt geändert am 27. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/installation/update_comfyui.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/installation/update_comfyui)

[Manuell (lokal)](https://docs.comfy.org/de/installation/manual_install)[Erste Generierung](https://docs.comfy.org/de/get_started/first_generation)
