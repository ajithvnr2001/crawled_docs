---
url: https://docs.comfy.org/de/tutorials/image/krea/krea-2/
title: Krea-2 ComfyUI-Workflow-Beispiel - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:41.067205+00:00
---

# Krea-2 ComfyUI-Workflow-Beispiel - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/krea/krea-2/

## Auf dieser Seite

Nach oben

  * Launch-Event ansehen
  * Verfügbare Modellgewichte
  * Krea-2 Turbo Text-zu-Bild-Workflow
    * Krea-2: Text zu Bild
    * Generierung mit einem Klick
    * Workflow-Steuerung
    * Auflösung
    * Style-LoRAs
    * Modelle herunterladen
    * Speicherort der Modelle
    * Einstellungen vergleichen
  * Krea-2 Turbo Workflow mit Stilreferenz
    * Krea-2 Int8: Bild-Stilreferenz
    * Stilreferenz verwenden



Krea 2

# Krea-2 ComfyUI-Workflow-Beispiel

Seite kopierenSeite kopieren

Krea 2 ist ein Text-zu-Bild-Modell für hohe ästhetische Qualität und stilistische Vielfalt. Es gibt zwei Varianten: RAW (Basis) und Turbo (destilliert).

Seite kopierenSeite kopieren

**Krea 2** ist ein Bildgenerierungsmodell von [Krea AI](https://www.krea.ai), das von Grund auf trainiert wurde und auf kreative und stilistische Erkundung ausgerichtet ist. Krea 2 erscheint als zwei Modelle, die zusammenwirken sollen: **LoRAs auf RAW trainieren, Inferenz auf Turbo ausführen** :

  * **Krea 2 RAW** : das Basismodell mit Full-Step-Sampling (52 Schritte). Ohne Destillation, vielfältig und sehr formbar, ideal für Fine-Tuning und LoRA-Training.
  * **Krea 2 Turbo** : ein destillierter Checkpoint mit 8 Schritten für schnelle Generierung in hoher Qualität. Auf RAW trainierte LoRAs lassen sich nahtlos auf Turbo anwenden.

**Lizenz** : [Krea AI Community License](https://www.krea.ai/krea-2-licensing)

## Launch-Event ansehen

Wenn Sie mehr über Krea 2 erfahren möchten, über die Geschichte hinter der Entwicklung, die Fähigkeiten und die Bedeutung für das Open-Source-Ökosystem, sehen Sie sich oben die Aufzeichnung des Launch-Events an (mit Victor Perez, Miguel Lara und ComfyAnonymous).

## Verfügbare Modellgewichte

Krea 2 ist in zwei Varianten verfügbar:

  * **Krea 2 RAW** : das Basismodell mit Sampling über die volle Schrittanzahl (52 Schritte). Es ist auf Vielfalt und Formbarkeit ausgelegt und eignet sich am besten für Fine-Tuning und LoRA-Training.
  * **Krea 2 Turbo** : ein destillierter 8-Schritte-Checkpoint für schnelle Generierung in hoher Qualität. Auf RAW trainierte LoRAs lassen sich nahtlos auf Turbo anwenden.

**Weiterführende Links** :

  * [Krea 2 auf Hugging Face (RAW)](https://huggingface.co/krea/Krea-2-Raw)
  * [Krea 2 auf Hugging Face (Turbo)](https://huggingface.co/krea/Krea-2-Turbo)
  * [Comfy-Org/Krea-2 (ComfyUI-Modelle)](https://huggingface.co/Comfy-Org/Krea-2)
  * [Offizielles GitHub-Repository](https://github.com/krea-ai/krea-2)
  * [Leitfaden zum Prompting](https://github.com/krea-ai/krea-2/blob/main/docs/prompting.md)
  * [Technischer Bericht](https://www.krea.ai/blog/krea-2-technical-report)



## Krea-2 Turbo Text-zu-Bild-Workflow

### Krea-2: Text zu Bild

Generieren Sie Bilder aus Text-Prompts mit Krea 2, einem Grundlagenmodell, das auf ästhetische Qualität und kreative Kontrolle ausgerichtet ist. Der Fokus liegt auf der Darstellung ausdrucksstarker, stilistisch vielfältiger Bilder. ![Vorschau des Krea-2 Turbo Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_krea2_turbo_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Krea-2: Text to Image” suchen

  * Lokale Nutzer

  * Cloud-Nutzer




Stellen Sie sicher, dass Ihr ComfyUI aktualisiert ist.

  * [ComfyUI herunterladen](https://www.comfy.org/download)
  * [Aktualisierungsleitfaden](https://docs.comfy.org/de/installation/update_comfyui)

Die Workflows in dieser Anleitung finden Sie in den [Workflow-Vorlagen](https://docs.comfy.org/de/interface/features/template). Wenn Sie sie nicht in den Vorlagen finden, ist Ihr ComfyUI möglicherweise veraltet.Wenn beim Laden eines Workflows Nodes fehlen, kommen folgende Ursachen infrage:

  1. Sie verwenden nicht die neueste ComfyUI-Version (Nightly-Version)
  2. Einige Nodes konnten beim Start nicht importiert werden



  * [Cloud](https://cloud.comfy.org) wird nach der Veröffentlichung der stabilen ComfyUI-Version aktualisiert.

Wenn Sie also in diesem Dokument einen fehlenden Core-Node finden, kann das daran liegen, dass die neuen Core-Nodes noch nicht in der neuesten stabilen Version veröffentlicht wurden. Bitte warten Sie auf die nächste stabile Version.

Der Workflow ist in mehrere Teile gegliedert:

  1. **Text to Image (Krea-2 Turbo) Subgraph** : die zentrale Generierungs-Pipeline mit Modell-Laden, Prompt-Verarbeitung, Sampling und VAE dekodieren
  2. **ResolutionSelector** : legt das Seitenverhältnis und die Ausgabeauflösung fest. Unter Auflösung finden Sie den Bereich, den jedes Modell unterstützt.
  3. **CustomCombo (LoRA-Auswahl)** : eine vorgefertigte Auswahl für Trigger-Wörter der verfügbaren Style-LoRAs. Wenn Sie zusätzliche LoRAs herunterladen, können Sie diese Auswahl anpassen und sie entsprechend mit den passenden LoRA-Dateien kombinieren.
  4. **SaveImage** : speichert das generierte Bild



## Mehr über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für eine modulare Verarbeitung. Lesen Sie die Subgraph-Dokumentation, um zu erfahren, wie Sie den Workflow anpassen und erweitern können.

### Generierung mit einem Klick

Im einfachsten Fall geben Sie im Subgraph einen Text-Prompt ein, wählen eine Auflösung und klicken auf **Prompt in Warteschlange einreihen**. Die Standardwerte (8 Schritte, Prompt-Erweiterung aktiviert, kein LoRA) erzeugen mit minimaler Konfiguration ein hochwertiges Bild.

### Workflow-Steuerung

Der Subgraph **Text to Image (Krea-2 Turbo)** bietet die folgenden Steuerelemente:

Steuerelement| Beschreibung  
---|---  
**Text String (User Prompt)**|  Der Text-Prompt, der das gewünschte Bild beschreibt  
**prompt_enhance**|  LLM-gestützte Prompt-Erweiterung ein- oder ausschalten  
**LLM_max_token**|  Maximale Token-Länge für die Prompt-Erweiterung  
**Width / Height**|  Ausgabeauflösung (gesteuert durch ResolutionSelector)  
**Seed**|  Zufälliger Seed für Reproduzierbarkeit  
**enable_lora?**|  Style-LoRA aktivieren oder deaktivieren  
**LoRA Strength**|  Stärke der angewendeten Style-LoRA  
**LoRA Trigger Word**|  Automatisch eingetragenes Trigger-Wort für die ausgewählte LoRA  
  
### Auflösung

Jedes Modell hat einen Pixelbereich pro Seite: RAW bis zu 1024 px, Turbo von 1024 px bis 2048 px. Legen Sie im Node `ResolutionSelector` auf der Hauptfläche `aspect_ratio` und `megapixels` so fest, dass beide Seiten innerhalb dieses Bereichs bleiben: 4,0 Megapixel ergeben bei 1:1 2048 x 2048, 2,25 ergeben bei 16:9 2048 x 1152. Oberhalb des Bereichs wächst die Ausgabe, ohne dass Details hinzukommen; darunter wird das Bild weich. Für eine größere Datei rendern Sie am oberen Ende des Bereichs und skalieren anschließend mit `Upscale Image (Using Model)` hoch. Die Vorlage liefert Turbo mit 8 Schritten und cfg 1. RAW benötigt 52 Schritte und cfg 3,5. Ändern Sie daher beides am `KSampler` innerhalb des Text-zu-Bild-Subgraphs, bevor Sie den Checkpoint wechseln.

### Style-LoRAs

Krea hat außerdem eine Sammlung von Style-LoRAs für Krea 2 veröffentlicht. Wählen Sie eine im Node **CustomCombo** aus und aktivieren Sie `enable_lora?` im Subgraph, um den Stil anzuwenden:

LoRA| Trigger-Wort| Empfohlene Stärke| Herunterladen  
---|---|---|---  
krea2_darkbrush| monochrome ink wash style| 1.0| [Herunterladen](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_darkbrush.safetensors)  
krea2_dotmatrix| monochrome stippling style| 1.0| [Herunterladen](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_dotmatrix.safetensors)  
krea2_kidsdrawing| naive expressive sketch style| 1.0| [Herunterladen](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_kidsdrawing.safetensors)  
krea2_neondrip| textured abstract style| 1.0| [Herunterladen](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_neondrip.safetensors)  
krea2_rainywindow| rainy window style| 1.0| [Herunterladen](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_rainywindow.safetensors)  
krea2_retroanime| purple retro anime style| 1.0| [Herunterladen](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_retroanime.safetensors)  
krea2_softwatercolor| art deco watercolor style| 1.0| [Herunterladen](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_softwatercolor.safetensors)  
krea2_sunsetblur| ethereal motion blur style| 1.0| [Herunterladen](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_sunsetblur.safetensors)  
krea2_vintagetarot| vintage tarot style| 1.0| [Herunterladen](https://huggingface.co/Comfy-Org/Krea-2/blob/main/loras/krea2_vintagetarot.safetensors)  
  
Legen Sie die `.safetensors`-Dateien in `ComfyUI/models/loras/` ab.

### Modelle herunterladen

Für die lokale Nutzung laden Sie die für ComfyUI optimierten Modelldateien von [Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2) herunter.

## Diffusion Model (FP8)

krea2_turbo_fp8_scaled.safetensors: Turbo FP8 (empfohlen für die meisten Nutzer)

## Text Encoder (FP8)

qwen3vl_4b_fp8_scaled.safetensors: Qwen3VL-4B Text-Encoder

## VAE

qwen_image_vae.safetensors

## Style-LoRAs

Alle Style-LoRAs auf Hugging Face ansehen

Weitere Modellvarianten (BF16, NVFP4, MXFP8) sind ebenfalls für Nutzer mit leistungsfähigerer Hardware verfügbar.

#### Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── krea2_turbo_fp8_scaled.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_4b_fp8_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 loras/
    │       └── krea2_softwatercolor.safetensors (and other style LoRAs)
    

### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und denselben Seed mit unterschiedlichen CFG-Werten und Schrittanzahlen, wobei Sampler und Scheduler fest auf euler und simple eingestellt sind. Das umrandete Bild verwendet die Standardeinstellungen der Vorlage. Lesen Sie eine Zeile von links nach rechts, um zu sehen, was sich durch den CFG-Wert ändert, und eine Spalte von oben nach unten, um zu sehen, was mehr Schritte bewirken. ![Krea-2 Turbo mit CFG 1 bis 10 und vier Schrittanzahlen, mit euler und simple. Die Standardeinstellung der Vorlage ist umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/krea-2-turbo.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=442a97b2df6c84e69df59662e79a102a) Das vollständige Raster auf dem Comfy Hub enthält jede Kombination aus CFG, Schritten, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest, und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um dessen Workflow mit diesen Einstellungen zu laden.

## Vollständiges Einstellungsraster öffnen

4.400 Bilder dieses Workflows auf dem Comfy Hub, ein Prompt und ein Seed.

## Krea-2 Turbo Workflow mit Stilreferenz

### Krea-2 Int8: Bild-Stilreferenz

Generieren Sie Bilder mit dem Krea-2 Turbo Modell und übernehmen Sie dabei den Stil von 1–2 hochgeladenen Bildern. Das leistungsstarke Int8 Convrot Format sorgt für eine schnelle Inferenz. ![Vorschau des Krea-2 Turbo Workflows mit Stilreferenz](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_krea2_turbo_int8_image_style_reference-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Krea-2 Int8: Image Style Reference“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## krea2_reference_image.png

`LoadImage`-Node 69 · `krea2_reference_image.png`

![krea2_reference_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/krea2_reference_image.png)

**Beispielausgabe** ![Beispielausgabe des Krea-2 Workflows mit Stilreferenz](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_krea2_turbo_int8_image_style_reference.png) Der Stilreferenz-Workflow baut auf der Krea-2 Turbo Pipeline auf und ergänzt eine Konditionierung durch Referenzbilder. Laden Sie ein oder mehrere Referenzbilder hoch, um den ästhetischen Stil, die Stimmung und die visuelle Richtung der generierten Ausgabe zu beeinflussen. Der Workflow gliedert sich in einige Teile:

  1. **Subgraph „Image Style Reference (Krea-2 Turbo)“** : die zentrale Generierungspipeline mit Unterstützung für Stilreferenzen, bestehend aus dem Laden der Modelle, der Konditionierung durch Referenzbilder, der Prompt-Verarbeitung und dem Sampling
  2. **LoadImage** : Laden Sie Ihre Stilreferenzbilder hoch
  3. **ResolutionSelector** : Wählen Sie die gewünschte Ausgabeauflösung. Krea 2 unterstützt Ausgaben von 1K bis 2K.
  4. **SaveImage** : speichert das generierte Bild



### Stilreferenz verwenden

  1. **Referenzbilder hochladen** : Verwenden Sie den **LoadImage** -Node, um ein oder mehrere Stilreferenzbilder zu laden
  2. **Prompt eingeben** : Geben Sie eine Textbeschreibung in die Prompt-Eingabe des Subgraphs ein
  3. **Modellvariante auswählen** : Wählen Sie den Checkpoint im Modellauswahl-Feld des Subgraphs
  4. **Einstellungen anpassen** : Legen Sie Auflösung und Seed fest und aktivieren Sie optional die Prompt-Erweiterung
  5. **Warteschlange anklicken** : Drücken Sie `Ctrl+Enter`, um die Generierung zu starten

Dieser Stilreferenz-Workflow verwendet ein eigenes Diffusionsmodell und eine eigene LoRA. Text-Encoder und VAE werden mit dem Text-zu-Bild-Workflow geteilt.

## Diffusionsmodell (INT8)

krea2_turbo_int8_convrot.safetensors

## Text-Encoder (FP8)

qwen3vl_4b_fp8_scaled.safetensors: Qwen3VL-4B Text-Encoder

## VAE

qwen_image_vae.safetensors

## Stilreferenz-LoRA

krea2_style_reference.safetensors

Legen Sie die Dateien in den folgenden Verzeichnissen ab:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── krea2_turbo_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_4b_fp8_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── qwen_image_vae.safetensors
    │   └── 📂 loras/
    │       └── krea2_style_reference.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/krea/krea-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/krea/krea-2)

[PiD Latent-Upscale](https://docs.comfy.org/de/tutorials/image/nvidia/pid-latent-upscale)[Ideogram 4.0](https://docs.comfy.org/de/tutorials/image/ideogram/ideogram-v4)
