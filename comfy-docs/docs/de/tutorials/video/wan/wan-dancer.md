---
url: https://docs.comfy.org/de/tutorials/video/wan/wan-dancer/
title: Wan Dancer: Musik zu Tanzvideos generieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:56.690331+00:00
---

# Wan Dancer: Musik zu Tanzvideos generieren - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan-dancer/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
  * Workflow-Übersicht
  * Wan Dancer Workflow
    * Wan Dancer: Musik zum Tanzen
    * 3\. Modelle manuell herunterladen
    * 4\. Anweisungen zum Workflow
    * 5\. Ausgaben
  * Modellinformationen
  * Probleme melden



Wan Video

# Wan Dancer: Musik zu Tanzvideos generieren

Seite kopierenSeite kopieren

Erstellen Sie mit Wan Dancer in ComfyUI synchronisierte Tanzvideos aus Musik. Referenzbild und Audio erzeugen kohärente, ausdrucksstarke Tanzbewegungen.

Seite kopierenSeite kopieren

Wan Dancer ist ein audiogesteuertes Modell zur Generierung von Tanzvideos, das auf der Wan 2.2-Architektur basiert. Es verwendet ein hierarchisches Framework mit globalen und lokalen Expertenmodellen, um kohärente und ausdrucksstarke Tanzvideos zu generieren, die mit der eingegebenen Musik synchronisiert sind. Ausgehend von einem Referenzbild einer Figur und einer Audiospur erzeugt Wan Dancer ein Tanzvideo, in dem die Figur Bewegungen ausführt, die zum Rhythmus und Stil der Musik passen. Das globale Modell erfasst die übergreifende Tanzstruktur und die Körperkoordination, während das lokale Modell feine Bewegungsdetails für eine natürliche Ausgabe in hoher Qualität verfeinert.

## Modell-Highlights

  * **Audiogesteuerte Tanzgenerierung** : Erzeugt Tanzbewegungen direkt aus Musik, ohne manuelles Keyframing oder Motion Capture
  * **Hierarchisches Framework** : Zweistufige Architektur (global + lokal) für kohärente Körperbewegungen und detaillierte Verfeinerung der Bewegungen
  * **Musiksynchronisierte Ausgabe** : Tanzbewegungen werden natürlich auf Rhythmus und Tempo des Eingabe-Audios abgestimmt
  * **Stilsteuerung** : Konfigurierbarer Tanzstil und Bewegungsamplitude für die kreative Ausrichtung
  * **Generierung im Minutenbereich** : Erzeugt lange, kohärente Tanzvideos mit zeitlicher Konsistenz über die gesamte Dauer



## Workflow-Übersicht

Der Wan Dancer Workflow nimmt zwei Eingänge entgegen: ein Referenzbild der Figur und eine Audiodatei. Er erzeugt zwei Video-Ausgaben: eine globale Vorschau der Ausgabe, die die gesamte Tanzstruktur zeigt, und eine finale, verfeinerte Ausgabe mit verbesserten Bewegungsdetails.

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

## Wan Dancer Workflow

### Wan Dancer: Musik zum Tanzen

Generieren Sie kohärente Tanzvideos im Minutenbereich aus Musik mithilfe eines hierarchischen Wan Dancer Frameworks. Geben Sie eine Musikdatei und ein Referenzbild ein, um synchronisierte Tanzvideos zu erzeugen. ![Vorschau des Workflows Wan Dancer: Musik zum Tanzen](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan_dancer-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan Dancer: Music to Dance“ suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden Nodes hoch:

## blue_dancer.png

`LoadImage`-Node 547 · `blue_dancer.png`

## wan_dancer_reference_audio.mp3

`LoadAudio`-Node 548 · `wan_dancer_reference_audio.mp3`

![blue_dancer.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/blue_dancer.png)

### 3\. Modelle manuell herunterladen

**Diffusion-Modelle**

  * [wan2.2_dancer_14b_global_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan-Dancer/blob/main/diffusion_models/wan2.2_dancer_14b_global_fp8_scaled.safetensors)
  * [wan2.2_dancer_14b_local_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan-Dancer/blob/main/diffusion_models/wan2.2_dancer_14b_local_fp8_scaled.safetensors)

**LoRA**

  * [lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Lightx2v/lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors)

**Text-Encoder**

  * [umt5_xxl_fp16.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/text_encoders/umt5_xxl_fp16.safetensors)

**CLIP Vision**

  * [clip_vision_h.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/clip_vision/clip_vision_h.safetensors)

**VAE**

  * [Wan2_1_VAE_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Wan2_1_VAE_bf16.safetensors)


    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   ├─── wan2.2_dancer_14b_global_fp8_scaled.safetensors
    │   │   └─── wan2.2_dancer_14b_local_fp8_scaled.safetensors
    │   ├───📂 loras/
    │   │   └─── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp16.safetensors
    │   ├───📂 clip_vision/
    │   │   └─── clip_vision_h.safetensors
    │   └───📂 vae/
    │       └── Wan2_1_VAE_bf16.safetensors
    

### 4\. Anweisungen zum Workflow

Wan Dancer verarbeitet 149 Frames auf einmal und benötigt viel VRAM. Der Standard-Workflow gibt ein 5-sekündiges Video aus. Stellen Sie sicher, dass Ihre GPU über ausreichend VRAM verfügt, bevor Sie diesen Workflow ausführen.

  1. **Referenzbild laden** : Verwenden Sie den `Load Image`-Node, um Ihr Charakterbild hochzuladen. Die Standardeingabe verwendet `blue_dancer.png`.
  2. **Audiodatei laden** : Verwenden Sie den `Load Audio`-Node, um Ihre Musik oder Audiospur hochzuladen. Die Standardeingabe verwendet `wan_dancer_reference_audio.mp3`.
  3. **Tanzparameter konfigurieren** :
     * `dance_style`: Wählen Sie den Tanzstil für das Ausgabevideo aus.
     * `motion_amplitude`: Steuern Sie die Intensität der Tanzbewegungen.
     * `audio_duration`: Legen Sie sie passend zur Dauer Ihres Eingabe-Audios fest.
     * `final_duration`: Wählen Sie die Dauer des finalen Ausgabevideos.
  4. **Ausgabeabmessungen konfigurieren** :
     * `width` und `height`: Legen Sie die Auflösung des Ausgabevideos fest. Wählen Sie Werte, die zum verfügbaren VRAM Ihrer GPU passen.
  5. **Modellpfade überprüfen** : Stellen Sie sicher, dass die Widgets zur Modellauswahl auf die richtigen Modelldateien verweisen:
     * `global_model`: Sollte `wan2.2_dancer_14b_global_fp8_scaled.safetensors` laden.
     * `local_model`: Sollte `wan2.2_dancer_14b_local_fp8_scaled.safetensors` laden.
     * `lightning_lora`: Sollte `lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors` laden.
     * `clip_vision`: Sollte `clip_vision_h.safetensors` laden.
  6. **Generierung starten** : Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(Cmd) + Enter`, um die Videogenerierung auszuführen.



### 5\. Ausgaben

Der Workflow erzeugt zwei Videoausgaben:

  * **Vorschau der globalen Ausgabe** : Zeigt die gesamte Tanzstruktur, die vom globalen Modell generiert wurde.
  * **Finale Ausgabe** : Das verfeinerte Tanzvideo nach der Verbesserung durch das lokale Modell.

Beide Ausgaben werden über die `SaveVideo`-Nodes automatisch gespeichert.

## Modellinformationen

Wan Dancer ist ein Open-Source-Modell, das unter der Apache-2.0-Lizenz veröffentlicht wurde. Die Modellgewichte sind auf Hugging Face verfügbar:

  * [Comfy-Org/Wan-Dancer](https://huggingface.co/Comfy-Org/Wan-Dancer): Globale und lokale Diffusionsmodelle



## Probleme melden

Wenn bei Ihnen Laufzeitfehler oder unerwartetes Verhalten auftreten:

  * Stellen Sie sicher, dass ComfyUI auf die neueste Version aktualisiert ist
  * Prüfen Sie, dass alle erforderlichen Modelle heruntergeladen und in den richtigen Verzeichnissen abgelegt sind
  * Für Desktop-/Cloud-Nutzer: Updates folgen den Stable-Releases, daher sind Modelle, die nur in Nightly-Builds unterstützt werden, möglicherweise nicht sofort verfügbar

Melden Sie Probleme unter: [ComfyUI/issues](https://github.com/Comfy-Org/ComfyUI/issues)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan-dancer.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan-dancer)

[Wan2.2 Animate](https://docs.comfy.org/de/tutorials/video/wan/wan2-2-animate)[Wan2.2 S2V](https://docs.comfy.org/de/tutorials/video/wan/wan2-2-s2v)
