---
url: https://docs.comfy.org/de/tutorials/video/wan/wan2-2-animate/
title: Wan2.2 Animate: nativer ComfyUI-Workflow - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:57.252510+00:00
---

# Wan2.2 Animate: nativer ComfyUI-Workflow - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan2-2-animate/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
  * ComfyOrg Wan2.2 Animate: Stream-Wiederholung
  * Über den Wan2.2 Animate-Workflow
    * Wan2.2 Animate, Figurenanimation und Figurenersetzung
    * 2\. Modell-Links
    * 3\. Custom Nodes installieren
    * 4\. Anweisungen zum Workflow
    * 4.1 Mix-Modus
    * 4.2 Move-Modus



Wan Video

# Wan2.2 Animate: nativer ComfyUI-Workflow

Seite kopierenSeite kopieren

Einheitliches Framework für Charakteranimation und -ersetzung mit präziser Nachbildung von Bewegung und Mimik.

Seite kopierenSeite kopieren

Wan-Animate ist ein einheitliches Framework für Charakteranimation und -ersetzung, das vom WAN-Team entwickelt wurde. Das Modell kann jede Figur anhand des Videos einer Performerin oder eines Performers animieren und dabei deren Mimik und Bewegungen präzise nachbilden, um besonders realistische Charaktervideos zu generieren. Es kann Charaktere in einem Video auch durch animierte Charaktere ersetzen, wobei deren Mimik und Bewegungen erhalten bleiben und gleichzeitig die ursprüngliche Beleuchtung und Farbtönung für eine nahtlose Integration in die Umgebung nachgebildet werden.

## Modell-Highlights

  * Dualmodus-Funktionalität: Eine einzige Architektur unterstützt sowohl Animations- als auch Ersetzungsfunktionen, sodass Sie einfach zwischen den Betriebsarten wechseln können.
  * Erweiterte Steuerung der Körperbewegung: Nutzt räumlich ausgerichtete Skelettsignale für eine präzise Reproduktion der Körperbewegung.
  * Präzise Bewegung und Ausdruck: Reproduziert die Bewegungen und Gesichtsausdrücke aus dem Referenzvideo präzise.
  * Natürliche Integration in die Umgebung: Fügt die ersetzte Figur nahtlos in die Umgebung des Originalvideos ein.
  * Flüssige Generierung langer Videos: Die iterative Generierung sorgt für konsistente Bewegung und visuellen Fluss bei längeren Videos.



## ComfyOrg Wan2.2 Animate: Stream-Wiederholung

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

## Über den Wan2.2 Animate-Workflow

Dieser Workflow unterstützt zwei Modi: Mix (eine Figur in einem Video durch eine Figur aus einem Referenzbild ersetzen) und Move (eine Figur mit der Bewegung aus einem Eingabevideo animieren).

### Wan2.2 Animate, Figurenanimation und Figurenersetzung

Einheitliches Framework für Figurenanimation und Figurenersetzung mit präziser Nachbildung von Bewegung und Mimik. ![Vorschau des Workflows Wan2.2 Animate, Figurenanimation und Figurenersetzung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_14B_animate-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan2.2 Animate, Character Animation and Replacement“ suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden Nodes hoch:

## video_wan2_2_14B_animate_reference_image.png

`LoadImage` Node 10 · `video_wan2_2_14B_animate_reference_image.png`

## video_wan2_2_14B_animate_original_video.mp4

`LoadVideo` Node 145 · `video_wan2_2_14B_animate_original_video.mp4`

![video_wan2_2_14B_animate_reference_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/video_wan2_2_14B_animate_reference_image.png)

### 2\. Modell-Links

Alle in dieser Anleitung verwendeten Modelle finden Sie [hier](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files). **Diffusionsmodelle**

## Wan2.2 Animate 14B FP8 (Kijai)

Wan2_2-Animate-14B_fp8_e4m3fn_scaled_KJ.safetensors: Skalierte FP8-Version aus Kijais Repository

## Wan2.2 Animate 14B BF16

wan2.2_animate_14B_bf16.safetensors: Originales bf16-Modellgewicht

**CLIP Vision**

## CLIP Vision H

clip_vision_h.safetensors: Encoder für CLIP Vision

**LoRAs**

## LightX2V I2V 14B 4-Step LoRA

lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors: LoRA zur 4-Step-Beschleunigung

**VAE**

## Wan2.1 VAE

wan_2.1_vae.safetensors: Wan2.1-VAE zum Kodieren und Dekodieren

**Textencoder**

## UMT5 XXL FP8 Scaled

umt5_xxl_fp8_e4m3fn_scaled.safetensors: Skalierter FP8-Textencoder
    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   ├─── Wan2_2-Animate-14B_fp8_e4m3fn_scaled_KJ.safetensors
    │   │   └─── wan2.2_animate_14B_bf16.safetensors
    │   ├───📂 loras/
    │   │   └─── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp8_e4m3fn_scaled.safetensors 
    │   ├───📂 clip_visions/ 
    │   │   └─── clip_vision_h.safetensors
    │   └───📂 vae/
    │       └── wan_2.1_vae.safetensors
    

### 3\. Custom Nodes installieren

Laden Sie die folgende Workflow-Datei herunter und ziehen Sie sie in ComfyUI, um den Workflow zu laden. Wenn Sie [ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager) installiert haben, können Sie einfach auf die Schaltfläche `Install missing nodes` klicken, um die fehlenden Nodes zu installieren. Wir müssen die folgenden Custom Nodes installieren:

  * [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes)
  * [ComfyUI-comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux)

Wenn Sie nicht wissen, wie Sie Custom Nodes installieren, lesen Sie bitte [So installieren Sie Custom Nodes](https://docs.comfy.org/de/installation/install_custom_node)

### 4\. Anweisungen zum Workflow

Wan2.2 Animate bietet zwei Modi: Mix und Move.

  * Mix: Verwenden Sie das Referenzbild, um den Charakter im Video zu ersetzen.
  * Move: Verwenden Sie die Bewegung des Charakters aus dem Eingabevideo, um den Charakter im Referenzbild zu animieren (wie bei Wan2.2 Fun Control).



#### 4.1 Mix-Modus

![Anweisungen zum Workflow](https://mintcdn.com/dripart/UGcNWAMSJO6Toi_8/images/tutorial/video/wan/wan2_2/wan_2.2_14b_animate.jpg?fit=max&auto=format&n=UGcNWAMSJO6Toi_8&q=85&s=d451c51be227ab808ff8aa2723a054ad)

  0. Wenn Sie diesen Workflow zum ersten Mal ausführen, verwenden Sie bitte eine kleine Größe für die Videogenerierung, falls Ihr VRAM nicht ausreicht, um den Workflow auszuführen. Aufgrund der Einschränkung von `WanAnimateToVideo` müssen die Breite und die Höhe des Videos Vielfache von 16 sein.
  1. Stellen Sie sicher, dass alle Modelle korrekt geladen sind.
  2. Aktualisieren Sie den Prompt, wenn Sie möchten.
  3. Laden Sie das Referenzbild hoch. Der Charakter in diesem Bild wird zum Zielcharakter.
  4. Sie können die von uns bereitgestellten Videos beim ersten Mal als Eingabevideos verwenden. Der Node **DWPose Estimator** in [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux) verarbeitet das Eingabevideo vorab zu Pose- und Gesichtssteuerungsvideos.
  5. Der `Points Editor` stammt aus [KJNodes](https://github.com/kijai/ComfyUI-KJNodes/). Standardmäßig lädt dieser Node nicht das erste Frame aus dem Eingabevideo. Sie müssen den Workflow einmal ausführen oder das erste Frame manuell hochladen. 
     * Unter dem Node `Points Editor` haben wir einen Hinweis hinzugefügt, wie dieser Node funktioniert und wie er bearbeitet wird. Bitte beachten Sie diesen.
  6. Die Gruppe „Video Extend“ dient dazu, die Länge des Ausgabevideos zu verlängern. 
     * Jeder `Video Extend` verlängert das Video um weitere 77 Frames (etwa 4.8125 Sekunden).
     * Wenn Ihr Eingabevideo kürzer als 5 s ist, benötigen Sie diese möglicherweise nicht.
     * Wenn Sie länger verlängern möchten, müssen Sie den Vorgang mehrmals kopieren und einfügen. Sie müssen die `batch_images` vom letzten Video Extend mit dem nächsten verbinden und ebenso den `video_frame_offset` vom letzten Video Extend mit dem nächsten.
  7. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung auszuführen.



#### 4.2 Move-Modus

Im Wan2.2 Animate Workflow haben wir ein [Subgraph](https://docs.comfy.org/de/interface/features/subgraph) verwendet. So wechseln Sie in den Move-Modus: ![Subgraph](https://mintcdn.com/dripart/UGcNWAMSJO6Toi_8/images/tutorial/video/wan/wan2_2/wan2.2_animate_subgraph.jpg?fit=max&auto=format&n=UGcNWAMSJO6Toi_8&q=85&s=193caf05c2494550d6b92318523c54a4) Wenn Sie in den Move-Modus wechseln möchten, können Sie die Eingänge `background_video` und `character_mask` vom Node `Video Sampling and output(Subgraph)` trennen.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan2-2-animate.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan2-2-animate)

[Wan2.2](https://docs.comfy.org/de/tutorials/video/wan/wan2_2)[Wan Dancer](https://docs.comfy.org/de/tutorials/video/wan/wan-dancer)
