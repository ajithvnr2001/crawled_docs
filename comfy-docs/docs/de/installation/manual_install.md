---
url: https://docs.comfy.org/de/installation/manual_install/
title: ComfyUI manuell installieren (Windows, macOS, Linux) - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:30.363645+00:00
---

# ComfyUI manuell installieren (Windows, macOS, Linux) - ComfyUI

> Source: https://docs.comfy.org/de/installation/manual_install/

## Auf dieser Seite

Nach oben

  * Virtuelle Umgebung erstellen
  * ComfyUI-Code-Repository klonen
  * GPU- und ComfyUI-Abhängigkeiten installieren
  * Anwendung starten
  * ComfyUI aktualisieren
  * Zusätzliche Modellpfade hinzufügen
    * Konfigurationsdatei öffnen
    * Beispielstruktur
    * Zusätzlichen Pfad für Custom Nodes hinzufügen
  * FAQ
    * ComfyUI beenden



Portable (Self-Hosted)

# ComfyUI manuell installieren (Windows, macOS, Linux)

Seite kopierenSeite kopieren

ComfyUI manuell unter Windows, macOS oder Linux installieren: virtuelle Umgebung anlegen, Repository klonen, GPU-Abhängigkeiten installieren und App starten.

Seite kopierenSeite kopieren

Die Installation von ComfyUI gliedert sich im Wesentlichen in mehrere Schritte:

  1. Eine virtuelle Umgebung erstellen (um die Python-Umgebung auf Systemebene nicht zu verunreinigen)
  2. Das Code-Repository von ComfyUI klonen
  3. Abhängigkeiten installieren
  4. ComfyUI starten

Sie können zur Installation von ComfyUI auch die [ComfyUI CLI](https://docs.comfy.org/de/comfy-cli/getting-started) verwenden. Sie ist ein Befehlszeilen-Werkzeug, mit dem Sie ComfyUI einfach installieren und seine Abhängigkeiten verwalten können.

## Virtuelle Umgebung erstellen

Unabhängige virtuelle Umgebungen sind notwendig, da die Abhängigkeiten von ComfyUI mit anderen Abhängigkeiten auf dem System in Konflikt geraten können. Außerdem lässt sich so vermeiden, dass die Python-Umgebung auf Systemebene verunreinigt wird.

[Installieren Sie Miniconda](https://docs.anaconda.com/free/miniconda/index.html#latest-miniconda-installer-links). Damit installieren Sie die richtigen Versionen von Python und der weiteren Bibliotheken, die ComfyUI benötigt. Erstellen Sie eine Umgebung mit Conda.
    
    
    conda create -n comfyenv
    conda activate comfyenv
    

## ComfyUI-Code-Repository klonen

Stellen Sie sicher, dass Sie [Git](https://git-scm.com/downloads) auf Ihrem System installiert haben. Öffnen Sie zunächst das Terminal (die Kommandozeile) und klonen Sie anschließend das Code-Repository.

  * Windows

  * Linux

  * MacOS




Wenn Sie Microsoft Visual C++ Redistributable nicht installiert haben, installieren Sie es bitte [hier.](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)

Öffnen Sie die Terminal-Anwendung.

Öffnen Sie die [Terminal-Anwendung](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac).
    
    
    git clone https://github.com/Comfy-Org/ComfyUI.git
    

## GPU- und ComfyUI-Abhängigkeiten installieren

1

GPU-Abhängigkeiten installieren

GPU-Abhängigkeiten installieren

Nvidia
    
    
    pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu130
    

Alternativ können Sie die Nightly-Version von PyTorch installieren.

Nightly installieren

Nightly-Version installieren (kann riskanter sein)
    
    
    pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu132
    

AMD

Installieren Sie unter Linux die PyTorch-Version für ROCm 7.2:
    
    
    pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/rocm7.2
    

Alternativ können Sie die Nightly-Version von PyTorch (ROCm 7.2) installieren.

Nightly installieren

Nightly-Version installieren (kann riskanter sein)
    
    
    pip3 install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/rocm7.2
    

Verwenden Sie unter Windows AMDs [PyTorch-Pakete für mehrere Architekturen](https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/frameworks/pytorch/install.html) mit ROCm 10.0. Die Extras `device-*` installieren die Kernel Ihrer GPU und die passende ROCm-Laufzeit automatisch; eine separate Installation des HIP SDK ist nicht nötig. Verwenden Sie Windows 11, einen aktuellen [AMD-Grafiktreiber](https://www.amd.com/en/support/download/drivers.html) und 64-Bit-Python 3.13.Der folgende Installationsbefehl verwendet `device-all`, um die Kernel für alle unterstützten GPUs zu installieren. Um Downloadgröße und Speicherbedarf zu reduzieren, können Sie **beide** Vorkommen von `device-all` optional durch das Ziel für Ihre GPU ersetzen:

GPU| Device-Extra  
---|---  
RX 9070 / XT, Radeon AI PRO R9700| `device-gfx1201`  
RX 9060 / XT| `device-gfx1200`  
RX 7900 XT / XTX| `device-gfx1100`  
RX 7700 XT / 7800 XT| `device-gfx1101`  
RX 7600 / XT| `device-gfx1102`  
Ryzen AI Max / Max+ (Strix Halo)| `device-gfx1151`  
  
Diese Tabelle enthält nur Beispiele. Eine hier fehlende GPU kann trotzdem unterstützt werden: Unterstützte Architekturen sind RDNA 2, RDNA 3, RDNA 3.5 und RDNA 4. Behalten Sie `device-all` bei, um die Kernel für alle unterstützten Ziele zu installieren. Für andere Modelle sehen Sie in AMDs [GPU-Zieltabelle](https://github.com/ROCm/TheRock/blob/main/RELEASES.md#gfx-target-lookup-table) nach und beachten Sie die [ROCm-Kompatibilitätsmatrix](https://rocm.docs.amd.com/en/docs-10.0.0/compatibility/compatibility-matrix.html).
    
    
    pip install --index-url https://stable.repo.amd.com/rocm/whl-next/ "torch[device-all]==2.13.0+rocm10.0.0" "torchvision[device-all]==0.28.0+rocm10.0.0" "torchaudio==2.11.0.2+rocm10.0.0"
    

Mac ARM Silicon
    
    
    conda install pytorch-nightly::pytorch torchvision torchaudio -c pytorch-nightly
    

Intel

Intel Arc GPUs (Arc A-Serie, Arc B-Serie und Core Ultra Prozessoren mit Arc Graphics) werden über PyTorchs natives XPU-Backend unterstützt. Intel GPUs verwenden XPU, nicht CUDA.
    
    
    pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/xpu
    

Stellen Sie sicher, dass Ihr [Intel GPU-Treiber](https://www.intel.com/content/www/us/en/developer/articles/tool/pytorch-prerequisites-for-intel-gpu.html) installiert und auf dem neuesten Stand ist. Installieren Sie keine CUDA-Wheels. Wenn ComfyUI die GPU weiterhin nicht erkennt, lesen Sie [Intel GPU-Fehlerbehebung](https://docs.comfy.org/de/troubleshooting/overview#probleme-mit-intel-gpus).

2

ComfyUI-Abhängigkeiten installieren
    
    
    cd ComfyUI
    pip install -r requirements.txt
    

3

ComfyUI starten

## Anwendung starten
    
    
    cd ComfyUI
    python main.py
    

Führen Sie `python main.py --help` aus, um die integrierte Hilfe aufzurufen, oder sehen Sie in der [Startup Flags-Referenz](https://docs.comfy.org/de/development/comfyui-server/startup-flags) nach, um eine vollständige Liste der Befehlszeilenoptionen zu erhalten.

Informationen zur erweiterten Serverkonfiguration (benutzerdefinierter Port, LAN-Zugriff, VRAM-Modi und mehr) finden Sie in der [Referenz zu den Startup-Flags](https://docs.comfy.org/de/development/comfyui-server/startup-flags).

## ComfyUI aktualisieren

1

Neuesten Code abrufen

Wechseln Sie über die Kommandozeile in das Installationsverzeichnis von ComfyUI und rufen Sie den neuesten Code ab.
    
    
    cd <installation path>/ComfyUI
    git pull
    

2

Abhängigkeiten installieren

Wechseln Sie über die Kommandozeile in das Installationsverzeichnis von ComfyUI und installieren Sie die Abhängigkeiten.

Sie müssen sicherstellen, dass die aktuelle Python-Umgebung die virtuelle Umgebung von ComfyUI ist. Andernfalls werden die Abhängigkeiten in die systemweite Python-Umgebung installiert und verunreinigen diese.
    
    
        pip install -r requirements.txt
    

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
    

## FAQ

**Docker:** ComfyUI stellt kein offizielles Docker-Image bereit. Wenn Sie ComfyUI in einem Container ausführen möchten, können Sie von der Community gepflegte Images von [Docker Hub](https://hub.docker.com/search?q=comfyui) verwenden. Diese Images werden **nicht offiziell von Comfy-Org gepflegt** und vom ComfyUI-Team nicht unterstützt. Die Verwendung erfolgt auf eigenes Risiko.

### ComfyUI beenden

Drücken Sie **Ctrl+C** im Terminalfenster, in dem ComfyUI läuft, oder schließen Sie einfach das Terminalfenster.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/installation/manual_install.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/installation/manual_install)

[Systemanforderungen](https://docs.comfy.org/de/installation/system_requirements)[ComfyUI aktualisieren](https://docs.comfy.org/de/installation/update_comfyui)
