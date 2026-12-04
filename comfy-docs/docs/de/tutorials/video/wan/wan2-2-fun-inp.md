---
url: https://docs.comfy.org/de/tutorials/video/wan/wan2-2-fun-inp/
title: Wan2.2 Fun InP in ComfyUI: Video mit Start- und End-Frame - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:57.380147+00:00
---

# Wan2.2 Fun InP in ComfyUI: Video mit Start- und End-Frame - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan2-2-fun-inp/

## Auf dieser Seite

Nach oben

  * ComfyOrg Wan2.2 Fun InP & Control: YouTube-Livestream-Aufzeichnung
  * Wan2.2 Fun Inp: Beispiel-Workflow für die Videogenerierung mit Start- und End-Frame
    * 1\. Workflow-Datei herunterladen
    * 2\. Modelle
    * 3\. Workflow-Anleitung



Wan Video

# Wan2.2 Fun InP in ComfyUI: Video mit Start- und End-Frame

Seite kopierenSeite kopieren

Wan2.2 Fun InP 14B in ComfyUI nutzen: Video zwischen Start- und End-Frame, mit High- und Low-Noise-Modellen und Lightning LoRAs.

Seite kopierenSeite kopieren

**Wan2.2-Fun-Inp** ist ein vom Alibaba-PAI-Team vorgestelltes Modell zur Videogenerierung mit Steuerung über Start- und End-Frame. Es unterstützt die Eingabe von **Start- und End-Frame-Bildern** , um dazwischenliegende Übergangsvideos zu generieren, und bietet Kreativen damit mehr kreative Kontrolle. Das Modell ist unter der **Apache-2.0-Lizenz** veröffentlicht und unterstützt die kommerzielle Nutzung. **Hauptmerkmale** :

  * **Start-End-Frame-Steuerung** : Unterstützt die Eingabe von Start- und End-Frame-Bildern, um dazwischenliegende Übergangsvideos zu generieren, was die Kohärenz des Videos und die kreative Freiheit erhöht
  * **Hochwertige Videogenerierung** : Basierend auf der Wan2.2-Architektur werden Videos in Filmqualität ausgegeben
  * **Unterstützung mehrerer Auflösungen** : Unterstützt die Generierung von Videos in 512x512, 768x768, 1024x1024 und anderen Auflösungen für unterschiedliche Szenarien

**Modellversion** :

  * **14B-Hochleistungsversion** : Das Modell ist über 32GB groß und liefert bessere Ergebnisse, erfordert jedoch viel VRAM

Im Folgenden finden Sie die relevanten Modellgewichte und Code-Repositories:

  * [🤗Wan2.2-Fun-Inp-14B](https://huggingface.co/alibaba-pai/Wan2.2-Fun-A14B-InP)
  * Code-Repository: [VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)



## ComfyOrg Wan2.2 Fun InP & Control: YouTube-Livestream-Aufzeichnung

## Wan2.2 Fun Inp: Beispiel-Workflow für die Videogenerierung mit Start- und End-Frame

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

Dieser Workflow bietet zwei Versionen:

  1. Eine Version mit dem 4-Step-LoRA von [Wan2.2-Lightning](https://huggingface.co/lightx2v/Wan2.2-Lightning) aus lightx2v für eine beschleunigte Videogenerierung
  2. Eine fp8_scaled-Version ohne Beschleunigungs-LoRA

Nachfolgend finden Sie die Testergebnisse mit einer RTX4090D-GPU mit 24 GB VRAM bei einer Auflösung von 640x640 und 81 Frames.

Modelltyp| VRAM-Nutzung| Zeit für die erste Generierung| Zeit für die zweite Generierung  
---|---|---|---  
fp8_scaled| 83%| ≈ 524s| ≈ 520s  
fp8_scaled + 4-step LoRA| 89%| ≈ 138s| ≈ 79s  
  
Da die Beschleunigung durch LoRA erheblich ist, aber die Videodynamik verloren geht, aktivieren die bereitgestellten Workflows standardmäßig die beschleunigte LoRA-Version. Wenn Sie den anderen Workflow aktivieren möchten, wählen Sie ihn aus und aktivieren Sie ihn mit **Ctrl+B**.

### 1\. Workflow-Datei herunterladen

Aktualisieren Sie Ihr ComfyUI auf die neueste Version und suchen Sie im Menü `Workflow` -> `Browse Templates` -> `Video` nach „Wan2.2 Fun Inp“, um den Workflow zu laden. Alternativ können Sie nach dem Aktualisieren von ComfyUI auf die neueste Version den unten stehenden Workflow herunterladen und ihn zum Laden in ComfyUI ziehen. ![Wan2.2 Fun Inp-Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_14B_fun_inpaint-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 2.2 14B Fun Inpaint“ suchen

Verwenden Sie die folgenden Materialien als Start- und End-Frame. **Eingabematerialien**

## video_wan2_2_14B_fun_inpaint_start_image.png

Start-Frame für die Videogenerierung. Laden Sie dieses Bild herunter und verwenden Sie es, oder ersetzen Sie es durch Ihr eigenes.

## video_wan2_2_14B_fun_inpaint_end_image.png

End-Frame für die Videogenerierung. Laden Sie dieses Bild herunter und verwenden Sie es, oder ersetzen Sie es durch Ihr eigenes.

### 2\. Modelle

Alle in dieser Anleitung verwendeten Modelle finden Sie [hier](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files). **Diffusionsmodelle**

## High Noise 14B FP8 Scaled

wan2.2_fun_inpaint_high_noise_14B_fp8_scaled.safetensors: Diffusionsmodell mit hohem Rauschen für Start-End-Frame-Inpainting

## Low Noise 14B FP8 Scaled

wan2.2_fun_inpaint_low_noise_14B_fp8_scaled.safetensors: Diffusionsmodell mit niedrigem Rauschen für Start-End-Frame-Inpainting

**Lightning LoRA (optional, zur Beschleunigung)**

## Lightning 4-Step High Noise LoRA

wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors: LoRA zur 4-Schritt-Beschleunigung für das Modell mit hohem Rauschen

## Lightning 4-Step Low Noise LoRA

wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors: LoRA zur 4-Schritt-Beschleunigung für das Modell mit niedrigem Rauschen

**VAE**

## Wan2.1 VAE

wan_2.1_vae.safetensors: Wan2.1 VAE zum Kodieren und Dekodieren

**Textencoder**

## UMT5 XXL FP8 Scaled

umt5_xxl_fp8_e4m3fn_scaled.safetensors: Skalierter FP8-Textencoder
    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   ├─── wan2.2_fun_inpaint_high_noise_14B_fp8_scaled.safetensors
    │   │   └─── wan2.2_fun_inpaint_low_noise_14B_fp8_scaled.safetensors
    │   ├───📂 loras/
    │   │   ├─── wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors
    │   │   └─── wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp8_e4m3fn_scaled.safetensors 
    │   └───📂 vae/
    │       └── wan_2.1_vae.safetensors
    

### 3\. Workflow-Anleitung

![Bild des Workflow-Schritts](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2_2/wan_2.2_14b_fun_inp.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=3d87de35d3eaa2f9599c35e9963c6c18)

Dieser Workflow verwendet LoRA. Bitte stellen Sie sicher, dass das entsprechende Diffusionsmodell und das LoRA aufeinander abgestimmt sind.

  1. **High-Noise** -Modell und **LoRA** laden 
     * Stellen Sie sicher, dass der Node `Load Diffusion Model` das Modell `wan2.2_fun_inpaint_high_noise_14B_fp8_scaled.safetensors` lädt
     * Stellen Sie sicher, dass der Node `LoraLoaderModelOnly` das LoRA `wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors` lädt
  2. **Low-Noise** -Modell und **LoRA** laden 
     * Stellen Sie sicher, dass der Node `Load Diffusion Model` das Modell `wan2.2_fun_inpaint_low_noise_14B_fp8_scaled.safetensors` lädt
     * Stellen Sie sicher, dass der Node `LoraLoaderModelOnly` das LoRA `wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors` lädt
  3. Stellen Sie sicher, dass der Node `Load CLIP` das Modell `umt5_xxl_fp8_e4m3fn_scaled.safetensors` lädt
  4. Stellen Sie sicher, dass der Node `Load VAE` das Modell `wan_2.1_vae.safetensors` lädt
  5. Laden Sie die Start- und End-Frame-Bilder als Materialien hoch
  6. Geben Sie Ihren Prompt in der Prompt-Gruppe ein
  7. Passen Sie die Größe und die Videolänge im Node `WanFunInpaintToVideo` an 
     * Passen Sie die Parameter `width` und `height` an. Der Standardwert ist `640`. Wir haben eine kleinere Größe eingestellt, Sie können sie aber nach Bedarf ändern.
     * Passen Sie den Parameter `length` an, der die Gesamtzahl der Frames angibt. Der aktuelle Workflow verwendet 16 fps. Wenn Sie beispielsweise ein 5-Sekunden-Video generieren möchten, sollten Sie den Wert auf 5*16 = 80 setzen.
  8. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung auszuführen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan2-2-fun-inp.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan2-2-fun-inp)

[Wan2.2 S2V](https://docs.comfy.org/de/tutorials/video/wan/wan2-2-s2v)[Wan2.2 Fun Control](https://docs.comfy.org/de/tutorials/video/wan/wan2-2-fun-control)
