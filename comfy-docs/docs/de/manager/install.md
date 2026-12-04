---
url: https://docs.comfy.org/de/manager/install/
title: ComfyUI-Manager installieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:32.488465+00:00
---

# ComfyUI-Manager installieren - ComfyUI

> Source: https://docs.comfy.org/de/manager/install/

## Auf dieser Seite

Nach oben

  * Desktop-Nutzer
  * Nutzer der Portable-Version
  * Nutzer mit manueller Installation
    * Befehlszeilenoptionen
    * Zwischen neuer und Legacy-UI wechseln
  * ComfyUI-Manager aktualisieren
  * Ältere Installationsmethoden



ComfyUI-Manager

# ComfyUI-Manager installieren

Seite kopierenSeite kopieren

ComfyUI-Manager auf Desktop, Portable oder manueller Installation einrichten, um Custom Nodes in der App zu suchen, zu installieren und zu aktualisieren.

Seite kopierenSeite kopieren

## Desktop-Nutzer

Comfy Desktop installiert ComfyUI-Manager mit jeder ComfyUI-Installation und startet ihn mit `--enable-manager`. Sie müssen also nichts selbst installieren. Manager wird pro Installation innerhalb der App konfiguriert:

1

Das Manage panel für die Installation öffnen

Öffnen Sie in Comfy Desktop die Installation, wechseln Sie zum **Manage panel** und dann zur Registerkarte **Startup Args**.

2

Die Manager-Optionen festlegen

  * **Manager Security Level** legt fest, welche Node-Packs Manager installieren darf: **Strict** , **Standard** (EMPFOHLEN), **Relaxed** oder **Permissive**. Strengere Stufen sind vor allem dann wichtig, wenn ComfyUI mit `--listen` in Ihrem Netzwerk erreichbar ist
  * **Manager Network Mode** legt fest, wie Manager die Node-Registry erreicht: **Public** (Standard), **Private** , **Offline** oder **Personal cloud** (nur für einen Rechner, den Sie kontrollieren)

Beide Optionen gelten beim nächsten Start der Installation.

3

Die Flags ändern, mit denen Manager startet (optional)

**Startup Arguments** auf derselben Registerkarte steuert die Flags, mit denen die Installation startet. Entfernen Sie `--enable-manager`, um ComfyUI ohne Manager auszuführen, oder behalten Sie es und fügen Sie `--disable-manager-ui` hinzu, um die Manager-UI auszublenden, während seine Hintergrundaufgaben weiterlaufen.

Die übrigen Einstellungen pro Installation finden Sie unter [Registerkarte Startup Args](https://docs.comfy.org/de/installation/desktop/usage/build-startup-arguments#startargumente-festlegen), die Flags von Manager in der [Startup-Flags-Referenz](https://docs.comfy.org/de/development/comfyui-server/startup-flags).

## Nutzer der Portable-Version

Wenn Sie die Version [Windows Portable](https://docs.comfy.org/de/installation/comfyui_portable_windows) verwenden, ist der neue ComfyUI-Manager bereits in den ComfyUI-Core integriert, muss aber aktiviert werden.

  1. Installieren Sie die Abhängigkeiten des Managers:
         
         .\python_embeded\python.exe -m pip install -r ComfyUI\manager_requirements.txt
         

  2. Starten Sie ComfyUI mit aktiviertem Manager:
         
         .\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --enable-manager
         pause
         




## Nutzer mit manueller Installation

Bei einer [manuellen Installation](https://docs.comfy.org/de/installation/manual_install) ist der neue ComfyUI-Manager im ComfyUI-Kern enthalten, muss aber aktiviert werden.

  1. Aktivieren Sie Ihre virtuelle Umgebung:
         
         # Windows
         venv\Scripts\activate
         
         # Linux/macOS
         source venv/bin/activate
         

  2. Installieren Sie die Abhängigkeiten des Managers:
         
         pip install -r manager_requirements.txt
         

  3. Aktivieren Sie den Manager beim Start von ComfyUI mit dem Flag `--enable-manager`:
         
         python main.py --enable-manager
         




### Befehlszeilenoptionen

Flag| Beschreibung  
---|---  
`--enable-manager`| ComfyUI-Manager aktivieren  
`--enable-manager-legacy-ui`| Die Legacy-Manager-UI anstelle der neuen UI verwenden (erfordert `--enable-manager`)  
`--disable-manager-ui`| Die Manager-UI und die Endpunkte deaktivieren, Hintergrundfunktionen bleiben dabei aktiv (erfordert `--enable-manager`)  
  
### Zwischen neuer und Legacy-UI wechseln

Die folgenden Versionsupdates unterstützen nur pip-Installationen. Versionen, die über Custom Nodes installiert wurden, unterstützen den Wechsel zur neuen UI nicht.

  * Nicht-Desktop-Nutzer

  * Desktop-Nutzer




So verwenden Sie die neue UI:
    
    
    python main.py --enable-manager
    

So verwenden Sie die Legacy-UI:
    
    
    python main.py --enable-manager --enable-manager-legacy-ui
    

Desktop-Nutzer können in **Server Settings → UI Settings → Use legacy manager interface** zur Legacy-UI wechseln.![Zur Legacy-UI wechseln](https://mintcdn.com/dripart/CxMos8ZkVvuvON40/images/manager/manager_use_legacy_manager_ui.png?fit=max&auto=format&n=CxMos8ZkVvuvON40&q=85&s=5a47648f9d602868c022a17b01c4d2df)

## ComfyUI-Manager aktualisieren

ComfyUI-Manager wird als eigenes Python-Paket ausgeliefert, und der ComfyUI-Kern legt in `manager_requirements.txt` die Version fest, mit der er arbeitet. Wie Sie den Manager aktualisieren, hängt davon ab, wie ComfyUI installiert ist:

  * Desktop

  * Portable und manuelle Installationen

  * Git-Clone




Desktop enthält den Manager und hält ihn mit den Updates von Comfy Desktop aktuell. Aktualisieren Sie die ComfyUI-Engine über das [Manage panel](https://docs.comfy.org/de/installation/desktop/usage/build-management#comfyui-aktualisieren).

Eine Aktualisierung von ComfyUI kann das installierte Manager-Paket unverändert lassen. Installieren Sie die Anforderungen des Managers in der Umgebung, aus der Sie ComfyUI starten, und starten Sie ComfyUI anschließend mit `--enable-manager` neu:
    
    
    # Portable (Windows)
    .\python_embeded\python.exe -m pip install -r ComfyUI\manager_requirements.txt
    .\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --enable-manager
    
    # Manuelle Installation
    pip install -r manager_requirements.txt
    python main.py --enable-manager
    

Wenn Sie den Manager selbst in `custom_nodes` geklont haben:
    
    
    cd ComfyUI/custom_nodes/comfyui-manager
    git pull
    

Starten Sie ComfyUI anschließend neu.

## Ältere Installationsmethoden

Methode 1: Git klonen (allgemeine Installation)

Um ComfyUI-Manager zusätzlich zu einer bestehenden ComfyUI-Installation zu installieren:

  1. Navigieren Sie im Terminal zum Verzeichnis `ComfyUI/custom_nodes`
  2. Klonen Sie das Repository: 
         
         git clone https://github.com/Comfy-Org/ComfyUI-Manager comfyui-manager
         

  3. Installieren Sie die Abhängigkeiten des Managers: 
         
         cd comfyui-manager
         pip install -r requirements.txt
         

  4. ComfyUI neustarten



Methode 2: Portable Version (Windows)

  1. Installieren Sie [Git for Windows](https://git-scm.com/download/win) (Standalone-Version, wählen Sie „use windows default console window“)
  2. Laden Sie [install-manager-for-portable-version.bat](https://github.com/Comfy-Org/ComfyUI-Manager/raw/main/scripts/install-manager-for-portable-version.bat) in Ihr Verzeichnis `ComfyUI_windows_portable` herunter
  3. Doppelklicken Sie auf die Batch-Datei, um die Installation zu starten



Methode 3: comfy-cli (empfohlen für Neuinstallationen)

comfy-cli bietet verschiedene Funktionen, um ComfyUI über die CLI zu verwalten.**Voraussetzungen** : Python 3, Git**Windows:**
    
    
     python -m venv venv
    venv\Scripts\activate
    pip install comfy-cli
    comfy install
    

**Linux/macOS:**
    
    
     python -m venv venv
    . venv/bin/activate
    pip install comfy-cli
    comfy install
    

Siehe auch: [comfy-cli-Dokumentation](https://docs.comfy.org/de/comfy-cli/getting-started)

Methode 4: Linux + venv

**Voraussetzungen** : python-is-python3, python3-venv, git

  1. Laden Sie [install-comfyui-venv-linux.sh](https://github.com/comfy-org/ComfyUI-Manager/raw/main/scripts/install-comfyui-venv-linux.sh) in ein leeres Installationsverzeichnis herunter
  2. Ausführen: 
         
         chmod +x install-comfyui-venv-linux.sh
         ./install-comfyui-venv-linux.sh
         

  3. Führen Sie ComfyUI mit `./run_gpu.sh` oder `./run_cpu.sh` aus



**Vorsichtsmaßnahmen bei der Installation:**

  * Die Dateien von ComfyUI-Manager müssen sich exakt im Pfad `ComfyUI/custom_nodes/comfyui-manager` befinden
  * Entpacken Sie nicht direkt nach `ComfyUI/custom_nodes` (Dateien wie `__init__.py` dürfen nicht in diesem Verzeichnis liegen)
  * Installieren Sie nicht in Pfaden wie `ComfyUI/custom_nodes/ComfyUI-Manager/ComfyUI-Manager` oder `ComfyUI/custom_nodes/ComfyUI-Manager-main`



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/manager/install.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/manager/install)

[Überblick](https://docs.comfy.org/de/manager/overview)[Neue UI](https://docs.comfy.org/de/manager/pack-management)
