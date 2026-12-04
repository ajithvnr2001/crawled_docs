---
url: https://docs.comfy.org/de/installation/install_custom_node/
title: Custom Nodes in ComfyUI installieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:30.140796+00:00
---

# Custom Nodes in ComfyUI installieren - ComfyUI

> Source: https://docs.comfy.org/de/installation/install_custom_node/

## Auf dieser Seite

Nach oben

  * Was sind Custom Nodes?
  * Methode 1: ComfyUI Manager (empfohlen)
  * Methode 2: Manuelle Installation mit Git
  * Methode 3: Installation per ZIP-Download
  * Ressourcen für Custom Nodes



Custom Nodes installieren

# Custom Nodes in ComfyUI installieren

Seite kopierenSeite kopieren

Custom Nodes in ComfyUI mit ComfyUI Manager, git clone oder ZIP-Download installieren und ihre Python-Abhängigkeiten sicher einrichten.

Seite kopierenSeite kopieren

## Was sind Custom Nodes?

Custom Nodes sind Erweiterungen für ComfyUI, die neue Funktionen hinzufügen, etwa erweiterte Bildverarbeitung, Fine-Tuning von Machine-Learning-Modellen, Farbanpassungen und mehr. Diese von der Community entwickelten Nodes erweitern die Kernfunktionen von ComfyUI erheblich.

Bevor Sie Custom Nodes installieren, ist es wichtig, sie sorgfältig zu prüfen. Da ComfyUI ein Open-Source-Projekt ist, könnten bösartige Plugins Custom Nodes potenziell ausnutzen:

  1. Installieren Sie Custom Nodes nur von vertrauenswürdigen Autoren und von solchen, die in der Community üblicherweise verwendet werden
  2. Verstehen Sie die Funktionsweise des Plugins, bevor Sie es installieren, und vermeiden Sie unbekannte Quellen, um die Systemsicherheit zu gewährleisten
  3. Vermeiden Sie die Installation unbekannter oder verdächtiger Plugins: Nicht verifizierte Plugins können Sicherheitsrisiken darstellen, die zu einer Kompromittierung des Systems führen können



Alle Installationen von Custom Nodes erfordern diese beiden Schritte:

  1. Klonen Sie den Node-Code in das Verzeichnis `ComfyUI/custom_nodes`
  2. Installieren Sie die erforderlichen Python-Abhängigkeiten

Dieser Leitfaden vergleicht drei Installationsansätze. **ComfyUI Manager** ist in den aktuellen ComfyUI-Versionen für die meisten Setups bereits enthalten: Beginnen Sie mit der [Übersicht über den ComfyUI Manager](https://docs.comfy.org/de/manager/overview), um zu erfahren, was er leistet und wie Sie ihn aktivieren. Verwenden Sie **Git clone** oder **ZIP** , wenn ein Node nicht in der Registry enthalten ist oder Sie eine bestimmte Revision benötigen.

Methode| Vorteile| Nachteile  
---|---|---  
**ComfyUI Manager** (Empfohlen)| 1\. Automatische Installation  
2\. Umgang mit Abhängigkeiten  
3\. GUI-Oberfläche| Nodes, die nicht in der Registry registriert sind, lassen sich nicht direkt suchen  
**Git Clone**|  Kann Nodes installieren, die nicht in der Registry registriert sind| 1\. Erfordert Git-Kenntnisse  
2\. Manuelle Behandlung von Abhängigkeiten  
3\. Installationsrisiken  
**Repository-ZIP herunterladen**|  1\. Kein Git erforderlich  
2\. Manuelle Kontrolle| 1\. Manuelle Behandlung von Abhängigkeiten  
2\. Keine Versionskontrolle  
3\. Installationsrisiken  
  
Tipp: Prüfen Sie vor der Installation von Custom Nodes die README-Datei des Plugins, um Installationsmethoden, Nutzung und Anforderungen wie bestimmte Modelle, Versionen der Abhängigkeiten und Lösungen für häufige Probleme zu verstehen.

## Methode 1: ComfyUI Manager (empfohlen)

Sie benötigen ComfyUI Manager in Ihrer Umgebung, bevor Sie diese Methode verwenden. Wenn er fehlt oder deaktiviert ist, lesen Sie die [ComfyUI Manager Übersicht](https://docs.comfy.org/de/manager/overview) und die [Installationsanleitung](https://docs.comfy.org/de/manager/install).

ComfyUI Manager bietet zwei UI-Versionen für die Verwaltung von Custom Nodes. Wählen Sie die Anleitung, die zu Ihrer Oberfläche passt:

## Neue UI (Standard für Desktop)

Die neue Oberfläche zur Node-Verwaltung, standardmäßig für Desktop-Benutzer aktiviert.

## Legacy UI

Die klassische Manager-Oberfläche für die Installation von Custom Nodes.

## Methode 2: Manuelle Installation mit Git

Geeignet für neue Nodes, die nicht im Manager zu finden sind, oder wenn bestimmte Versionen benötigt werden. Erfordert [Git](https://git-scm.com/), das auf Ihrem System installiert sein muss.

1

Repository-URL abrufen

Klicken Sie auf GitHub auf die Schaltfläche „Code“ und kopieren Sie den HTTPS-Link

2

Zum Verzeichnis custom_nodes navigieren
    
    
    cd /path/to/ComfyUI/custom_nodes
    

3

Repository klonen
    
    
    git clone [repository URL]
    

4

Abhängigkeiten installieren

Abhängigkeiten müssen in Ihrer ComfyUI-Umgebung installiert werden. Achten Sie darauf, sie nicht mit Ihrer Systemumgebung zu vermischen, um Verunreinigungen zu vermeiden.

  * Windows Portable

  * Manuelle Installation




Installieren Sie für die portable Windows-Version die Abhängigkeiten in der eingebetteten Python-Umgebung.
    
    
    ..\..\python_embeded\python.exe -m pip install -r [node directory]\requirements.txt
    

Installieren Sie die Abhängigkeiten in Ihrer ComfyUI-Umgebung.
    
    
    cd [node directory]
    pip install -r requirements.txt
    

5

ComfyUI neustarten und Browser aktualisieren

Starten Sie ComfyUI neu und aktualisieren Sie Ihren Browser. Prüfen Sie die Startprotokolle auf `import failed`-Fehler.

## Methode 3: Installation per ZIP-Download

Geeignet für Anwender, die Git oder den Manager nicht verwenden können

Wir empfehlen diese Installationsmethode nicht, da dabei die Versionskontrolle verloren geht

1

Auf GitHub auf `Code` → `Download ZIP` klicken

Klicken Sie auf der GitHub-Seite auf `Code` → `Download ZIP`![Auf GitHub auf Code → Download ZIP klicken](https://mintcdn.com/dripart/EgZuQyCGLVUEw53Z/images/installation/custom_nodes/install-custom-nodes-by-zip.jpg?fit=max&auto=format&n=EgZuQyCGLVUEw53Z&q=85&s=442d68eaf9a445b1d3d62f046e9f7b69)

2

ZIP-Datei entpacken

Entpacken Sie die heruntergeladene ZIP-Datei

3

Den entpackten Ordner in das Verzeichnis `ComfyUI/custom_nodes/` kopieren

Kopieren Sie den entpackten Ordner in das Verzeichnis `ComfyUI/custom_nodes/`

4

Abhängigkeiten manuell installieren (wie Schritt 4 der Git-Methode)

Starten Sie ComfyUI neu und aktualisieren Sie den Browser

5

Erfolgreiche Installation überprüfen

Prüfen Sie nach dem Neustart im ComfyUI Manager, ob das Plugin erfolgreich installiert wurde und keine `import failed`-Fehler auftreten

## Ressourcen für Custom Nodes

In ComfyUI können Custom Nodes neben der grundlegenden Funktionalität von Node-Erweiterungen auch die folgenden zusätzlichen Ressourcen enthalten:

  * [Node-Dokumentation](https://docs.comfy.org/de/custom-nodes/help_page): Diese Funktion unterstützt alle Custom Nodes und Basis-Nodes. Sie können damit die Node-Dokumentation anzeigen, den Zweck und die Nutzung von Nodes verstehen und Dokumentation per PR an den Autor beitragen.
  * [Workflow-Vorlagen für Custom Nodes](https://docs.comfy.org/de/custom-nodes/workflow_templates): Workflow-Vorlagen, die Node-Autoren als Beispiel-Workflows bereitstellen und die aus den ComfyUI-Vorlagen heraus durchsucht und geladen werden können.
  * [Mehrsprachige Unterstützung](https://docs.comfy.org/de/custom-nodes/i18n)

Wenn Sie Entwickler von Custom Nodes sind, können Sie diese Ressourcen hinzufügen, um Ihre Custom Nodes benutzerfreundlicher zu gestalten.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/installation/install_custom_node.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/installation/install_custom_node)

[Erste Generierung](https://docs.comfy.org/de/get_started/first_generation)[Überblick](https://docs.comfy.org/de/manager/overview)
