---
url: https://docs.comfy.org/de/basic-concepts/models/
title: ComfyUI-Modelle: Dateien, Ordner und Loader-Nodes - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:51.044098+00:00
---

# ComfyUI-Modelle: Dateien, Ordner und Loader-Nodes - ComfyUI

> Source: https://docs.comfy.org/de/basic-concepts/models/

## Auf dieser Seite

Nach oben

  * Modelle in einfachen Worten
    * Unterstützte Modelle in ComfyUI
  * Modelle in ComfyUI verwenden
    * Große Downloads einplanen
  * Über den Haupt-Checkpoint hinaus
  * Modelle deinstallieren
  * Zusätzliche Modellpfade hinzufügen
    * Konfigurationsdatei öffnen
    * Beispielstruktur
    * Zusätzlichen Pfad für Custom Nodes hinzufügen
  * Häufige Probleme
  * Möchten Sie etwas mehr Hintergrund?



Grundlagen

# ComfyUI-Modelle: Dateien, Ordner und Loader-Nodes

Seite kopierenSeite kopieren

Wie Modelldateien in ComfyUI-Workflows passen: Speicherort, Laden und häufige Lösungen.

Seite kopierenSeite kopieren

## Modelle in einfachen Worten

In ComfyUI sind **Modelle** die Gewichtsdateien, die Ihren Workflow tatsächlich ausführen. Sie umfassen **Checkpoints** , **VAEs** , **LoRAs** , **ControlNets** und Upscaler. Die App-Installation selbst ist klein. Diese Dateien sind standardmäßig **nicht** enthalten. Üblicherweise **laden Sie sie aus dem Web herunter** , legen sie unter `ComfyUI/models/` ab (oder folgen den Prompts einer Vorlage) und wählen die Datei anschließend im richtigen **Loader-Node** aus (auf dem Canvas erscheinen diese häufig als Nodes, deren Namen mit **Load** beginnen).

### Unterstützte Modelle in ComfyUI

  * **Die integrierte bzw. offizielle Abdeckung ist bewusst begrenzt** , wächst aber mit der Zeit, während sich ComfyUI und das Open-Source-Ökosystem weiterentwickeln. Wenn ein Modell erstklassigen Support erhält, **sehen Sie in der Regel einen neuen Eintrag in der[Vorlagenbibliothek für Workflows](https://docs.comfy.org/de/interface/features/template)**, der den erwarteten Graphen und die Modellpaarung zeigt.
  * **Nicht jeder Checkpoint und nicht jede Gewichtsdatei funktioniert sofort.** Halten Sie ComfyUI für **nativ unterstützte Modelle und deren übliche Begleitgewichte** **[auf dem aktuellen Stand](https://docs.comfy.org/de/installation/update_comfyui)** und bestätigen Sie, dass der passende Workflow in der **[Vorlagenbibliothek](https://docs.comfy.org/de/interface/features/template)** existiert, bevor Sie annehmen, dass Ihre Dateien am falschen Ort liegen.
  * **Viele weitere Modelle werden über Custom Nodes aus der Community ermöglicht.** Pfade, Loader-Nodes und der Aufbau des Graphen können von der allgemeinen Anleitung zu `ComfyUI/models/` auf dieser Seite abweichen. **Folgen Sie stets der README oder der Dokumentation des jeweiligen Projekts.** ComfyUI ist sehr erweiterbar, daher unterscheiden sich die Implementierungen je nach Autor. Informationen zu Installation und Fehlerbehebung finden Sie unter [Eigene Nodes installieren](https://docs.comfy.org/de/installation/install_custom_node).



## Modelle in ComfyUI verwenden

  1. **Die Dateien an den richtigen Ort bringen.** Laden Sie von Community-Websites wie [Hugging Face](https://huggingface.co), [Civitai](https://civitai.green) oder von der Projektseite auf [GitHub](https://github.com) herunter und legen Sie sie unter `ComfyUI/models/` im Unterordner für den jeweiligen Typ ab (zum Beispiel `checkpoints`, `loras`, `vae`).
  2. **Den passenden Loader-Node hinzufügen.** Wählen Sie den Loader für diesen Modelltyp (Checkpoint, LoRA, VAE usw.). In der Node-Liste beginnen die Titel häufig mit **Load**.
  3. **Die Datei auswählen** im Dropdown-Menü dieses Loader-Nodes.
  4. **Den Loader-Node verbinden** mit dem restlichen Graphen. Wenn Sie Dateien bei geöffnetem ComfyUI manuell kopiert haben, **starten Sie die App neu** (oder aktualisieren Sie bei Bedarf), damit die Listen aktualisiert werden.



### Große Downloads einplanen

Ein einzelnes generatives Modell umfasst oft **viele Gigabyte**. Planen Sie beim Herunterladen oder Synchronisieren ausreichend Speicherplatz und Zeit ein.

## Über den Haupt-Checkpoint hinaus

Der Haupt-Diffusions-Checkpoint leistet viel, aber viele Workflows fügen **kleinere Hilfsmodelle** hinzu, zum Beispiel:

  * **LoRA** : leichtgewichtige Erweiterungen, die auf einen Stil, eine Figur oder ein Konzept abgestimmt sind
  * **ControlNet** : zusätzliche Guidance aus Kanten, Tiefe, Pose usw.
  * **Inpainting** : Bereiche in einem vorhandenen Bild füllen oder ersetzen

![Hilfsmodelle](https://mintcdn.com/dripart/Rig0_LOInmwVbVSB/images/concepts/core-concepts_auxiliary-model.png?fit=max&auto=format&n=Rig0_LOInmwVbVSB&q=85&s=0f49a29f61c23ccd32ec5a15207b8f9c)

## Modelle deinstallieren

In der Benutzeroberfläche gibt es noch keine Schaltfläche „Deinstallieren“. Um ein Modell zu entfernen, **löschen Sie die zugehörige Datei** (oder Dateien) aus dem Ordner unter `ComfyUI/models/`, in den Sie sie abgelegt haben.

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
    

## Häufige Probleme

Unterstützt ComfyUI Modelle im GGUF-Format?

ComfyUI unterstützt Modelle im GGUF-Format nicht nativ. Um GGUF-Modelle zu verwenden, müssen Sie Custom Nodes aus der Community wie [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) installieren.

Warum kann ich mein Modell nicht finden?

Wenn Sie ein Modell installiert haben, es aber in ComfyUI nicht finden können, versuchen Sie diese Schritte:

  * Prüfen Sie, ob das Modell am richtigen Ort liegt:
    * Standardpfad: `ComfyUI/models/` (z. B. `checkpoints`, `loras`, `vae`)
    * Für **Comfy Desktop** : Klicken Sie oben in der Desktop-App auf das Kapselmenü und öffnen Sie dann den Tab **Storage** , um Ihre Modellverzeichnisse zu prüfen. Die Kapsel gibt es nur in der Desktop-App, nicht wenn ComfyUI im Browser läuft.
![Comfy Desktop Kapselmenü: Tab Storage mit den Einstellungen für Modellverzeichnisse](https://mintcdn.com/dripart/p_8CHAm1Eb5_A3Ke/images/concepts/models_desktop_storage_tab.png?fit=max&auto=format&n=p_8CHAm1Eb5_A3Ke&q=85&s=423692fae08989a704da0a4c2143ef3b)
  * Drücken Sie die Taste `r`, um die Node-Definitionen zu aktualisieren, damit ComfyUI das Modell erkennen kann
  * Starten Sie ComfyUI neu
  * Stellen Sie sicher, dass im Loader-Node das richtige Modell ausgewählt ist



## Möchten Sie etwas mehr Hintergrund?

Was bedeutet hier „Modell“?

Hier ist ein **Modell** eine Datendatei, die festhält, was ein Netzwerk gelernt hat. Es enthält genug Informationen, um Eingänge (etwa Text und Rauschen) in Ausgänge (etwa ein Bild) umzuwandeln. Häufige Beispiele in Bild-Workflows sind **Diffusion** -Checkpoints, Text-/Bild-Encoder wie **CLIP** und **Upscaler** wie RealESRGAN.

Basismodelle und Community-Varianten

Große **Basis** modelle aus Laboren und Open-Source-Projekten sind Allzweckmodelle. Die Community **fine-tuned** sie häufig oder führt sie zu neuen Checkpoints und LoRAs zusammen, die für einen bestimmten Stil besser aussehen, etwas leichter laufen oder neues Verhalten hinzufügen. Das ähnelt der Auswahl eines Favoriten-Checkpoints auf Civitai oder Hugging Face.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/basic-concepts/models.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/basic-concepts/models)

[Verbindungen](https://docs.comfy.org/de/basic-concepts/links)[Abhängigkeiten](https://docs.comfy.org/de/basic-concepts/dependencies)
