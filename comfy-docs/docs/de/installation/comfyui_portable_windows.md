---
url: https://docs.comfy.org/de/installation/comfyui_portable_windows/
title: ComfyUI Portable f\u00fcr Windows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:29.291296+00:00
---

# ComfyUI Portable für Windows - ComfyUI

> Source: https://docs.comfy.org/de/installation/comfyui_portable_windows/

## Auf dieser Seite

Nach oben

  * ComfyUI Portable herunterladen
  * Zusätzliche Modellpfade hinzufügen
    * Konfigurationsdatei öffnen
    * Beispielstruktur
    * Zusätzlichen Pfad für Custom Nodes hinzufügen
  * Erstes Bild generieren
  * Zusätzliche Anweisungen für ComfyUI Portable
    * 1\. ComfyUI Portable upgraden
    * 2\. LAN-Zugriff für ComfyUI Portable einrichten
    * 3\. Zusätzliche Python-Pakete installieren



Portable (Self-Hosted)

# ComfyUI Portable für Windows

Seite kopierenSeite kopieren

ComfyUI Portable für Windows herunterladen und starten: eigenständiges Paket mit eingebettetem Python und CUDA-Builds für NVIDIA-GPUs.

Seite kopierenSeite kopieren

**ComfyUI Portable** ist eine eigenständig gepackte, vollständige ComfyUI-Version für Windows, in die ein eigenständiges **Python (python_embeded)** integriert ist, das für den Betrieb von ComfyUI erforderlich ist. Sie müssen sie nur entpacken, um sie zu verwenden. Dieser Abschnitt der Anleitung führt Sie durch die Installation von ComfyUI Portable.

## ComfyUI Portable herunterladen

Wählen Sie das Download-Paket, das zu Ihrem GPU-Typ passt. ComfyUI Portable bietet separate Pakete für unterschiedliche GPU-Hardware.

  * Nvidia GPU

  * AMD GPU

  * Intel GPU




### Standard-Portable für Nvidia GPUs

## Nvidia GPU (CUDA 13.0, Python 3.13)

Für moderne Nvidia GPUs (RTX-Serie)

## Nvidia GPU (CUDA 12.6, Python 3.12)

Für Nvidia-GPUs der 10er-Serie und ältere GPUs

## Nvidia GPU unter Windows ARM64 (Python 3.14)

Für Windows-ARM-Geräte mit einer Nvidia GPU

Laden Sie die Datei herunter und entpacken Sie sie mit [7-ZIP](https://7-zip.org/). Die Ordnerstruktur nach dem Entpacken:
    
    
    ComfyUI_windows_portable
    ├── 📂ComfyUI                   // ComfyUI-Hauptprogramm
    ├── 📂python_embeded            // Unabhängige Python-Umgebung
    ├── 📂update                    // Batch-Skripte zum Aktualisieren der Portable-Version
    ├── 📂advanced                  // Zusätzliche Starter: run_cpu.bat (nur CPU), run_nvidia_gpu_fast_fp16_accumulation.bat, run_nvidia_gpu_disable_api_nodes.bat
    ├── README_VERY_IMPORTANT.txt   // Nutzungsanweisungen für ComfyUI Portable auf Englisch
    └── run_nvidia_gpu.bat          // Doppelklicken, um ComfyUI zu starten (Nvidia GPU)
    

Doppelklicken Sie auf `run_nvidia_gpu.bat`, um ComfyUI zu starten.

### Portable für AMD-GPUs

## AMD GPU

Herunterladen für AMD-GPUs (ROCm)

Laden Sie die Datei herunter und entpacken Sie sie mit [7-ZIP](https://7-zip.org/). Die Ordnerstruktur nach dem Entpacken:
    
    
    ComfyUI_windows_portable_amd
    ├── 📂ComfyUI                   // ComfyUI-Hauptprogramm
    ├── 📂python_embeded            // Unabhängige Python-Umgebung
    ├── 📂update                    // Batch-Skripte zum Aktualisieren der Portable-Version
    ├── README_VERY_IMPORTANT.txt   // Nutzungsanweisungen für ComfyUI Portable auf Englisch
    ├── run_amd_gpu_enable_dynamic_vram.bat // Start mit aktiviertem dynamischem VRAM
    └── run_amd_gpu.bat             // Doppelklicken, um ComfyUI zu starten (AMD GPU)
    

Doppelklicken Sie auf `run_amd_gpu.bat`, um ComfyUI zu starten.

### Portable für Intel-GPUs

## Intel GPU

Herunterladen für Intel-GPUs

Laden Sie die Datei herunter und entpacken Sie sie mit [7-ZIP](https://7-zip.org/). Die Ordnerstruktur nach dem Entpacken:
    
    
    ComfyUI_windows_portable_intel
    ├── 📂ComfyUI                   // ComfyUI-Hauptprogramm
    ├── 📂python_embeded            // Unabhängige Python-Umgebung
    ├── 📂update                    // Batch-Skripte zum Aktualisieren der Portable-Version
    └── run_intel_gpu.bat           // Doppelklicken, um ComfyUI zu starten (Intel GPU)
    

Doppelklicken Sie auf `run_intel_gpu.bat`, um ComfyUI zu starten.

Nach dem Herunterladen und Entpacken wird der Befehl ausgeführt, wie im folgenden Bild zu sehen ist ![ComfyUI Portable Eingabeaufforderung](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/comfyui-portable-cmd.png?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=27ead27f4bf5f09cabffc238e5a5890a) Wenn Sie eine Ausgabe ähnlich wie im Bild sehen
    
    
    To see the GUI go to: http://127.0.0.1:8188
    

An diesem Punkt ist Ihr ComfyUI-Dienst gestartet. Normalerweise öffnet ComfyUI automatisch Ihren Standardbrowser und navigiert zu `http://127.0.0.1:8188`. Wenn er sich nicht automatisch öffnet, öffnen Sie bitte Ihren Browser manuell und rufen Sie diese Adresse auf.

Bitte schließen Sie während der Nutzung das entsprechende Befehlszeilenfenster nicht, da ComfyUI sonst die Ausführung stoppt.

## Zusätzliche Modellpfade hinzufügen

Wenn Sie Ihre Modelldateien außerhalb von `ComfyUI/models` verwalten möchten, kann das folgende Gründe haben:

  * Sie haben mehrere ComfyUI-Instanzen und möchten gemeinsam genutzte Modelldateien verwenden, um Speicherplatz zu sparen
  * Sie verwenden verschiedene GUI-Programme (etwa WebUI) und möchten dieselben Modelldateien nutzen
  * Modelldateien werden nicht erkannt oder nicht gefunden

Wir bieten eine Möglichkeit, zusätzliche Modellsuchpfade über die Konfigurationsdatei `extra_model_paths.yaml` hinzuzufügen.

### Konfigurationsdatei öffnen

  * Portable/Manuelle Installation

  * Comfy Desktop




Bei einer ComfyUI-Version wie [Portable](https://docs.comfy.org/de/installation/comfyui_portable_windows) oder [manueller Installation](https://docs.comfy.org/de/installation/manual_install) finden Sie im Stammverzeichnis von ComfyUI eine Beispieldatei namens `extra_model_paths.yaml.example`:
    
    
    ComfyUI/extra_model_paths.yaml.example
    

Kopieren Sie sie, benennen Sie sie in `extra_model_paths.yaml` um und verwenden Sie sie. Behalten Sie sie im Stammverzeichnis von ComfyUI unter `ComfyUI/extra_model_paths.yaml`. Die Beispielkonfiguration finden Sie auch [hier](https://github.com/Comfy-Org/ComfyUI/blob/master/extra_model_paths.yaml.example)

Wenn Sie die Anwendung [Comfy Desktop](https://docs.comfy.org/de/installation/desktop/overview#install-comfy-desktop-for-your-os) verwenden, klicken Sie oben in der Desktop-App auf das Kapselmenü, öffnen Sie dann den Tab **Storage** und fügen Sie dort Ihre Modellverzeichnisse hinzu. Das Kapselmenü gibt es nur in der Desktop-App, nicht wenn ComfyUI im Browser läuft.![Comfy Desktop Kapselmenü: Tab „Storage“ mit den Einstellungen für Modellverzeichnisse](https://mintcdn.com/dripart/p_8CHAm1Eb5_A3Ke/images/concepts/models_desktop_storage_tab.png?fit=max&auto=format&n=p_8CHAm1Eb5_A3Ke&q=85&s=423692fae08989a704da0a4c2143ef3b)Oder öffnen Sie die Datei direkt unter:

  * Windows

  * macOS



    
    
    C:\Users\YourUsername\AppData\Roaming\ComfyUI\extra_models_config.yaml
    
    
    
    ~/Library/Application Support/ComfyUI/extra_models_config.yaml
    

Behalten Sie die Datei im selben Verzeichnis und verschieben Sie diese Dateien nicht an andere Orte.

Wenn die Datei nicht existiert, können Sie sie mit einem beliebigen Texteditor selbst erstellen.

### Beispielstruktur

Angenommen, Sie möchten die folgenden Modellpfade zu ComfyUI hinzufügen:
    
    
    📁 YOUR_PATH/
      ├── 📁models/
      |   ├── 📁 loras/
      |   │   └── xxxxx.safetensors
      |   ├── 📁 checkpoints/
      |   │   └── xxxxx.safetensors
      |   ├── 📁 vae/
      |   │   └── xxxxx.safetensors
      |   └── 📁 controlnet/
      |       └── xxxxx.safetensors
    

Dann können Sie die Datei `extra_model_paths.yaml` wie unten konfigurieren, damit ComfyUI die Modellpfade auf Ihrem Gerät erkennt:
    
    
    my_custom_config:
        base_path: YOUR_PATH
        loras: models/loras/
        checkpoints: models/checkpoints/
        vae: models/vae/
        controlnet: models/controlnet/
    

oder
    
    
    my_custom_config:
        base_path: YOUR_PATH/models/
        loras: loras
        checkpoints: checkpoints
        vae: vae
        controlnet: controlnet
    

Fügen Sie bei der Desktop-Version die Konfiguration zum bestehenden Konfigurationspfad hinzu, ohne die bei der Installation erzeugte Pfadkonfiguration zu überschreiben. Sichern Sie die entsprechende Datei vor der Änderung, damit Sie sie im Fehlerfall wiederherstellen können.

Weitere Konfigurationsoptionen finden Sie in der Standarddatei [extra_model_paths.yaml.example](https://github.com/Comfy-Org/ComfyUI/blob/master/extra_model_paths.yaml.example). Nach dem Speichern müssen Sie **ComfyUI neu starten** , damit die Änderungen wirksam werden. Unten sehen Sie das ursprüngliche Konfigurationsbeispiel:
    
    
    # Benennen Sie diese Datei in extra_model_paths.yaml um, damit ComfyUI sie lädt
    
    
    # Konfiguration für a1111 ui
    # Ändern Sie einfach base_path auf den Ort, an dem Ihre Installation liegt
    a111:
        base_path: path/to/stable-diffusion-webui/
    
        checkpoints: models/Stable-diffusion
        configs: models/Stable-diffusion
        vae: models/VAE
        loras: |
             models/Lora
             models/LyCORIS
        upscale_models: |
                      models/ESRGAN
                      models/RealESRGAN
                      models/SwinIR
        embeddings: embeddings
        hypernetworks: models/hypernetworks
        controlnet: models/ControlNet
    
    # Konfiguration für comfyui
    # Ihr base_path sollte entweder eine bestehende Comfy-Installation sein oder ein zentraler Ordner, in dem Sie alle Ihre Modelle, LoRAs usw. ablegen
    
    #comfyui:
    #     base_path: path/to/comfyui/
    #     # Mit is_default können Sie festlegen, dass diese Ordner zuerst aufgelistet und als Standardverzeichnisse verwendet werden, z. B. für Downloads
    #     #is_default: true
    #     checkpoints: models/checkpoints/
    #     clip: models/clip/
    #     clip_vision: models/clip_vision/
    #     configs: models/configs/
    #     controlnet: models/controlnet/
    #     diffusion_models: |
    #                  models/diffusion_models
    #                  models/unet
    #     embeddings: models/embeddings/
    #     loras: models/loras/
    #     upscale_models: models/upscale_models/
    #     vae: models/vae/
    
    #other_ui:
    #    base_path: path/to/ui
    #    checkpoints: models/checkpoints
    #    gligen: models/gligen
    #    custom_nodes: path/custom_nodes
    
    

Wenn sich Ihre WebUI beispielsweise unter `D:\stable-diffusion-webui\` befindet, können Sie die entsprechende Konfiguration wie folgt ändern:
    
    
    a111:
        base_path: D:\stable-diffusion-webui\
        checkpoints: models/Stable-diffusion
        configs: models/Stable-diffusion
        vae: models/VAE
        loras: |
             models/Lora
             models/LyCORIS
        upscale_models: |
                      models/ESRGAN
                      models/RealESRGAN
                      models/SwinIR
        embeddings: embeddings
        hypernetworks: models/hypernetworks
        controlnet: models/ControlNet
    

### Zusätzlichen Pfad für Custom Nodes hinzufügen

Neben externen Modellen können Sie auch Pfade für Custom Nodes hinzufügen, die nicht im Standardpfad von ComfyUI liegen.

Beachten Sie, dass dies den Standardinstallationspfad für Custom Nodes nicht ändert, sondern beim Start von ComfyUI einen zusätzlichen Suchpfad hinzufügt. Sie müssen die Abhängigkeiten der Custom Nodes weiterhin in der entsprechenden Umgebung installieren, damit die Laufzeitumgebung vollständig ist.

Unten sehen Sie ein einfaches Konfigurationsbeispiel (macOS). Passen Sie es an Ihre tatsächliche Situation an, fügen Sie es der entsprechenden Konfigurationsdatei hinzu, speichern Sie die Datei und starten Sie ComfyUI neu, damit die Änderungen wirksam werden:
    
    
    my_custom_nodes:
      custom_nodes: /Users/your_username/Documents/extra_custom_nodes
    

## Erstes Bild generieren

Nach erfolgreicher Installation können Sie den folgenden Abschnitt nutzen, um Ihre ComfyUI-Reise zu beginnen~

## Erstes Bild generieren

Dieses Tutorial führt Sie durch Ihre erste Modellinstallation und die Text-zu-Bild-Generierung.

## Zusätzliche Anweisungen für ComfyUI Portable

### 1\. ComfyUI Portable upgraden

Sie können die Batch-Befehle im Ordner `update` verwenden, um Ihre ComfyUI Portable-Version zu upgraden.
    
    
    ComfyUI_windows_portable
    └─ 📂update
       ├── update.py
       ├── update_comfyui.bat                          // ComfyUI auf die neueste Commit-Version aktualisieren
       ├── update_comfyui_and_python_dependencies.bat  // Nur verwenden, wenn Sie Probleme mit Ihrer Laufzeitumgebung haben
       └── update_comfyui_stable.bat                   // ComfyUI auf die neueste stabile Version aktualisieren
    

### 2\. LAN-Zugriff für ComfyUI Portable einrichten

Wenn Ihr ComfyUI in einem lokalen Netzwerk läuft und Sie möchten, dass andere Geräte auf ComfyUI zugreifen können, können Sie die entsprechende `.bat`-Datei (z. B. `run_nvidia_gpu.bat`, `run_amd_gpu.bat` oder `run_cpu.bat`; bei neuen NVIDIA-Paketen liegt sie in `advanced\`, bei älteren im Stammverzeichnis des Pakets) mit Notepad bearbeiten, um die Konfiguration vorzunehmen. Dies geschieht hauptsächlich durch Hinzufügen von `--listen`, um die Listen-Adresse festzulegen. Unten sehen Sie ein Beispiel für den Befehl in der Datei `run_nvidia_gpu.bat` mit hinzugefügtem `--listen`-Parameter
    
    
    .\python_embeded\python.exe -s ComfyUI\main.py --listen --windows-standalone-build
    pause
    

Nach dem Start von ComfyUI werden Sie feststellen, dass die endgültige Laufadresse wie folgt lautet
    
    
    Starting server
    
    To see the GUI go to: http://0.0.0.0:8188
    To see the GUI go to: http://[::]:8188
    

Sie können `WIN + R` drücken und `cmd` eingeben, um die Eingabeaufforderung zu öffnen, und dann `ipconfig` eingeben, um Ihre lokale IP-Adresse anzuzeigen. Andere Geräte können dann auf ComfyUI zugreifen, indem sie `http://your-local-IP:8188` in ihren Browser eingeben.

### 3\. Zusätzliche Python-Pakete installieren

Die portable Version wird mit einer eingebetteten Python-Umgebung (`python_embeded`) ausgeliefert. Um zusätzliche Python-Pakete zu installieren (z. B. Attention-Optimierungen, Abhängigkeiten von Custom Nodes oder andere Tools), verwenden Sie das pip des eingebetteten Python über die Befehlszeile:
    
    
    # Wechseln Sie zuerst in Ihren ComfyUI Portable-Ordner
    cd ComfyUI_windows_portable
    
    # Installieren Sie ein Paket mit dem eingebetteten Python
    .\python_embeded\python.exe -m pip install <package-name>
    

Wenn Sie ein Paket installiert haben, das ein Startflag benötigt, fügen Sie das entsprechende Flag zu Ihrer `.bat`-Datei hinzu (z. B. `run_nvidia_gpu.bat`):
    
    
    .\python_embeded\python.exe -s ComfyUI\main.py --<startup-flag> --windows-standalone-build
    

Ausführliche Hinweise zur Installation von Abhängigkeiten für Custom Nodes finden Sie in der [Anleitung zu den Abhängigkeiten von Custom Nodes](https://docs.comfy.org/de/basic-concepts/custom-nodes).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/installation/comfyui_portable_windows.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/installation/comfyui_portable_windows)

[Comfy Cloud](https://docs.comfy.org/de/get_started/cloud)[Portable (Lokal)](https://docs.comfy.org/de/installation/comfyui_portable_windows)
