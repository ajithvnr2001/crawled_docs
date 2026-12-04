---
url: https://docs.comfy.org/de/installation/system_requirements/
title: ComfyUI-Systemanforderungen: Betriebssystem, Python und GPU - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:30.090602+00:00
---

# ComfyUI-Systemanforderungen: Betriebssystem, Python und GPU - ComfyUI

> Source: https://docs.comfy.org/de/installation/system_requirements/

## Auf dieser Seite

Nach oben

  * Unterstützte Betriebssysteme
  * Python-Version
  * Browser-Anforderungen
  * Unterstützte Hardware
  * Abhängigkeiten
  * FAQ



Portable (Self-Hosted)

# ComfyUI-Systemanforderungen: Betriebssystem, Python und GPU

Seite kopierenSeite kopieren

Was ComfyUI zum Laufen braucht: unterstützte Betriebssysteme, empfohlene Python-Versionen, Browserversion und GPU-Backends je Hersteller.

Seite kopierenSeite kopieren

In dieser Anleitung stellen wir Ihnen die Systemanforderungen für die Installation von ComfyUI vor. Da ComfyUI häufig aktualisiert wird, kann dieses Dokument nicht immer zeitnah aktualisiert werden. Beachten Sie die entsprechenden Anweisungen in [ComfyUI](https://github.com/Comfy-Org/ComfyUI). Unabhängig davon, welche Version von ComfyUI Sie verwenden, läuft es in einer eigenen Python-Umgebung.

### Unterstützte Betriebssysteme

Derzeit unterstützen wir die folgenden Betriebssysteme:

  * Windows
  * Linux
  * macOS (unterstützt Apple Silicon, z. B. die M-Serie)

Die folgenden Links enthalten Installationsanweisungen für Ihr Betriebssystem und Ihr Setup.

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

### Python-Version

  * **Python 3.12 bis 3.14** werden empfohlen
  * Python 3.15 funktioniert, aber bei einigen Abhängigkeiten und Custom Nodes kann es Probleme geben



### Browser-Anforderungen

Für die beste Erfahrung verwenden Sie **Google Chrome Version 143 oder neuer**. Ältere Versionen von Chrome (142 und älter) haben bekannte Probleme, die zu visuellen Fehlern und Leistungsproblemen in ComfyUI führen können.

### Unterstützte Hardware

  * **NVIDIA GPU** \- Installieren Sie das stabile PyTorch mit CUDA 13.0: `pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu130`
  * **AMD GPU (Linux)** \- ROCm 7.2 Stable oder Nightly
  * **AMD GPU (Windows)** \- ROCm 10.0 über die Multi-Architektur-PyTorch-Pakete von AMD. Unterstützt RDNA 2, RDNA 3, RDNA 3.5 und RDNA 4; eine separate Installation des HIP SDK ist nicht erforderlich
  * **Intel GPU** \- Arc-Serie mit nativer PyTorch-Unterstützung für torch.xpu
  * **Apple Silicon** \- M1/M2/M3/M4-Serie mit Metal-Beschleunigung
  * **Ascend NPU** \- Über die Erweiterung torch_npu
  * **Cambricon MLU** \- Über die Erweiterung torch_mlu
  * **Iluvatar Corex** \- Über die Iluvatar Extension for PyTorch
  * **CPU** \- Verwenden Sie den Parameter `--cpu` (langsamer)

Detaillierte Installationsschritte finden Sie im Abschnitt zur [manuellen Installation von ComfyUI unter Windows und Linux](https://github.com/Comfy-Org/ComfyUI?tab=readme-ov-file#manual-install-windows-linux).

PyTorch 2.7 und höher wird unterstützt, aber die Verwendung einer neueren Version wird dringend empfohlen. Auf Nvidia-Karten der 20er-Serie und neuer ist eine PyTorch-Version mit cu130 oder höher erforderlich. Einige Funktionen und Optimierungen funktionieren möglicherweise nur mit neueren Versionen. Im Allgemeinen empfehlen wir die neueste Hauptversion von PyTorch mit der neuesten CUDA-Version, sofern diese nicht weniger als 2 Wochen alt ist.Der portable Windows-Build enthält derzeit Python 3.13 und PyTorch CUDA 13.0. Aktualisieren Sie Ihre Nvidia-Treiber, wenn er nicht startet.

### Abhängigkeiten

  * Installieren Sie PyTorch (Version passend zu Ihrer Hardware)
  * Installieren Sie alle Abhängigkeiten aus der requirements.txt von ComfyUI: `pip install -r requirements.txt`



## Manuelle Installation

Detaillierte Installationsschritte finden Sie im Abschnitt zur manuellen Installation.

## FAQ

Unterstützt ComfyUI MLX (Apples Framework für maschinelles Lernen)?

ComfyUI verwendet MLX nicht direkt. Auf Macs mit Apple Silicon (M1/M2/M3/M4) nutzt ComfyUI PyTorch mit dem **MPS (Metal Performance Shaders)** -Backend, das Apples Metal-Grafikframework für die GPU-Beschleunigung nutzt.MLX ist ein separates Array-Framework für maschinelles Lernen, das für Apple Silicon entwickelt wurde. Die auf PyTorch basierende Architektur von ComfyUI verwendet stattdessen MPS.So prüfen Sie, ob MPS auf Ihrem Mac funktioniert:
    
    
    python -c "import torch; print(torch.backends.mps.is_available())"
    

**Docker:** ComfyUI stellt kein offizielles Docker-Image bereit. Wenn Sie ComfyUI in einem Container ausführen möchten, können Sie von der Community gepflegte Images von [Docker Hub](https://hub.docker.com/search?q=comfyui) verwenden. Diese Images werden **nicht offiziell von Comfy-Org gepflegt** und vom ComfyUI-Team nicht unterstützt. Die Verwendung erfolgt auf eigenes Risiko.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/installation/system_requirements.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/installation/system_requirements)

[Portable (Lokal)](https://docs.comfy.org/de/installation/comfyui_portable_windows)[Manuell (lokal)](https://docs.comfy.org/de/installation/manual_install)
