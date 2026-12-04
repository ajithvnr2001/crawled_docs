---
url: https://docs.comfy.org/de/tutorials/video/wan/wan2_2/
title: Wan2.2-Videogenerierung: offizielles natives ComfyUI-Workflow-Beispiel - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:57.468538+00:00
---

# Wan2.2-Videogenerierung: offizielles natives ComfyUI-Workflow-Beispiel - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan2_2/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
  * Open-Source-Modellversionen von Wan2.2
  * ComfyOrg Wan2.2 Live Streams
  * Wan2.2 TI2V 5B Workflow-Beispiel (Hybridversion)
    * Wan 2.2 5B Videogenerierung
    * 2\. Modelle manuell herunterladen
    * 3\. Befolgen Sie die Schritte
  * Wan2.2 14B T2V Text-zu-Video-Workflow-Beispiel
    * Wan 2.2 14B Text zu Video
    * 2\. Modelle manuell herunterladen
    * 3\. Die Schritte befolgen
  * Wan2.2 14B I2V Workflow-Beispiel für Bild zu Video
    * Wan 2.2 14B Bild zu Video
    * 2\. Modelle manuell herunterladen
    * 3\. Den Schritten folgen
  * Wan2.2 14B FLF2V Workflow-Beispiel
    * Wan 2.2 14B: Erstes und letztes Bild zu Video
    * 2\. Den Schritten folgen
  * Community-Ressourcen
    * GGUF-Versionen
    * WanVideoWrapper



Wan Video

# Wan2.2-Videogenerierung: offizielles natives ComfyUI-Workflow-Beispiel

Seite kopierenSeite kopieren

Wan2.2-Videoworkflows in ComfyUI ausführen: 5B-Hybrid-TI2V-Modell und 14B-Beispiele für Text zu Video, Bild zu Video sowie First-Last-Frame, mit Downloads.

Seite kopierenSeite kopieren

Wan 2.2 ist ein neues multimodales generatives Modell, das WAN AI veröffentlicht hat. Das Modell verwendet eine innovative MoE-Architektur (Mixture of Experts), die aus High-Noise- und Low-Noise-Expertenmodellen besteht. Es kann die Expertenmodelle anhand der Denoising-Zeitschritte aufteilen und so Videoinhalte in höherer Qualität erzeugen. Wan 2.2 hat drei Kernfunktionen: ästhetische Steuerung auf Kinoniveau, die die ästhetischen Standards der professionellen Filmbranche tief integriert und mehrdimensionale visuelle Steuerung wie Licht, Farbe und Bildkomposition unterstützt; komplexe Bewegungen in großem Maßstab, die verschiedene komplexe Bewegungen mühelos wiedergeben und die Flüssigkeit und Kontrollierbarkeit der Bewegung verbessern; präzise semantische Umsetzung, die sich in komplexen Szenen und bei der Generierung mehrerer Objekte auszeichnet und die kreativen Absichten der Nutzer besser wiedergibt. Das Modell unterstützt mehrere Generierungsmodi wie Text zu Video und Bild zu Video und eignet sich für Content-Erstellung, künstlerisches Schaffen, Aus- und Weiterbildung und weitere Anwendungsszenarien. [Wan2.2 Prompt Guide](https://alidocs.dingtalk.com/i/nodes/EpGBa2Lm8aZxe5myC99MelA2WgN7R35y)

## Modell-Highlights

  * **Ästhetische Steuerung auf Kinoniveau** : Professionelle Kamerasprache, unterstützt mehrdimensionale visuelle Steuerung wie Beleuchtung, Farbe und Komposition
  * **Groß angelegte komplexe Bewegungen** : Stellt verschiedene komplexe Bewegungen flüssig wieder her und verbessert die Steuerbarkeit und Natürlichkeit der Bewegung
  * **Präzise semantische Umsetzung** : Komplexes Szenenverständnis, Generierung mehrerer Objekte, bessere Umsetzung kreativer Absichten
  * **Effiziente Kompressionstechnologie** : 5B-Version mit VAE mit hoher Kompressionsrate, Speicheroptimierung, unterstützt gemischtes Training



## Open-Source-Modellversionen von Wan2.2

Die Modelle der Wan2.2-Serie basieren auf der Open-Source-Lizenz Apache 2.0 und sind für die kommerzielle Nutzung freigegeben. Die Apache-2.0-Lizenz erlaubt es Ihnen, diese Modelle frei zu verwenden, zu verändern und weiterzugeben, auch zu kommerziellen Zwecken, solange Sie den ursprünglichen Copyright-Hinweis und den Lizenztext beibehalten.

Modelltyp| Modellname| Parameter| Hauptfunktion| Modell-Repository  
---|---|---|---|---  
Hybridmodell| Wan2.2-TI2V-5B| 5B| Hybridversion, die sowohl Text zu Video als auch Bild zu Video unterstützt; ein einziges Modell erfüllt zwei zentrale Aufgabenstellungen| 🤗 [Wan2.2-TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)  
Bild zu Video| Wan2.2-I2V-A14B| 14B| Wandelt statische Bilder in dynamische Videos um und bewahrt dabei die inhaltliche Konsistenz sowie einen glatten dynamischen Verlauf| 🤗 [Wan2.2-I2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B)  
Text zu Video| Wan2.2-T2V-A14B| 14B| Erzeugt hochwertige Videos aus Textbeschreibungen, mit ästhetischer Steuerung auf Kinoniveau und präziser semantischer Treue| 🤗 [Wan2.2-T2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B)  
  
## ComfyOrg Wan2.2 Live Streams

Zur Nutzung von ComfyUI Wan2.2 haben wir Live Streams durchgeführt. Sie können sie sich ansehen, um zu lernen, wie Sie Wan2.2 verwenden.

Dieses Tutorial verwendet die Version [🤗 Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged).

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

![Wan2.2-Vorlage](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2_2/template.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=ccf5d56775dac715ac40f767978d4371)

## Wan2.2 TI2V 5B Workflow-Beispiel (Hybridversion)

Die Wan2.2 5B Version sollte mit dem nativen Offloading von ComfyUI gut auf 8 GB VRAM passen.

### Wan 2.2 5B Videogenerierung

Schnelle Generierung von Text zu Video und Bild zu Video mit 5B Parametern. Optimiert für schnelles Prototyping und kreatives Experimentieren. ![Vorschau des Wan 2.2 5B Workflows zur Videogenerierung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_5B_ti2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 2.2 5B Video Generation“ suchen

### 2\. Modelle manuell herunterladen

Alle genannten Modelle finden Sie unter [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged). **Diffusionsmodell**

## wan2.2_ti2v_5B_fp16.safetensors

Hybrides 5B-Diffusionsmodell. Nach `ComfyUI/models/diffusion_models/` legen

**VAE**

## wan2.2_vae.safetensors

Wan2.2 VAE. Nach `ComfyUI/models/vae/` legen

**Text-Encoder**

## umt5_xxl_fp8_e4m3fn_scaled.safetensors

FP8 Text-Encoder. Nach `ComfyUI/models/text_encoders/` legen
    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   └───wan2.2_ti2v_5B_fp16.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp8_e4m3fn_scaled.safetensors 
    │   └───📂 vae/
    │       └── wan2.2_vae.safetensors
    

### 3\. Befolgen Sie die Schritte

![Schrittdiagramm](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2_2/wan_2.2_5b_t2v.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=964289dd7f3c51119c95f98372dbd209)

  1. Stellen Sie sicher, dass der Node `Load Diffusion Model` das Modell `wan2.2_ti2v_5B_fp16.safetensors` lädt.
  2. Stellen Sie sicher, dass der Node `Load CLIP` das Modell `umt5_xxl_fp8_e4m3fn_scaled.safetensors` lädt.
  3. Stellen Sie sicher, dass der Node `Load VAE` das Modell `wan2.2_vae.safetensors` lädt.
  4. (Optional) Wenn Sie eine Bild-zu-Video-Generierung durchführen möchten, können Sie mit dem Tastenkürzel Ctrl+B den Node `Load image` aktivieren, um ein Bild hochzuladen.
  5. (Optional) Im Node `Wan22ImageToVideoLatent` können Sie die Größe und die Gesamtzahl der Videoframes (`length`) anpassen.
  6. (Optional) Wenn Sie die Prompts (Positiv und Negativ) ändern möchten, tun Sie dies im Node `CLIP Text Encoder` in Schritt 5.
  7. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie das Tastenkürzel `Ctrl(cmd) + Enter`, um die Videogenerierung auszuführen.



## Wan2.2 14B T2V Text-zu-Video-Workflow-Beispiel

### Wan 2.2 14B Text zu Video

Generieren Sie mit Wan 2.2 hochwertige Videos aus Text-Prompts mit filmischer Bildästhetik und dynamischer Bewegungsgenerierung. ![Vorschau des Workflows Wan 2.2 14B Text zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_14B_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 2.2 14B Text to Video“ suchen

### 2\. Modelle manuell herunterladen

Alle genannten Modelle finden Sie unter [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged). **Diffusionsmodelle**

## wan2.2_t2v_high_noise_14B_fp8_scaled.safetensors

Diffusionsmodell mit hohem Rauschen. Ablegen in `ComfyUI/models/diffusion_models/`

## wan2.2_t2v_low_noise_14B_fp8_scaled.safetensors

Diffusionsmodell mit niedrigem Rauschen. Ablegen in `ComfyUI/models/diffusion_models/`

**VAE**

## wan_2.1_vae.safetensors

Wan2.1 VAE (kompatibel mit Wan2.2). Ablegen in `ComfyUI/models/vae/`

**Textencoder**

## umt5_xxl_fp8_e4m3fn_scaled.safetensors

FP8-Textencoder. Ablegen in `ComfyUI/models/text_encoders/`
    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   ├─── wan2.2_t2v_low_noise_14B_fp8_scaled.safetensors
    │   │   └─── wan2.2_t2v_high_noise_14B_fp8_scaled.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp8_e4m3fn_scaled.safetensors 
    │   └───📂 vae/
    │       └── wan_2.1_vae.safetensors
    

### 3\. Die Schritte befolgen

![Schrittdiagramm](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2_2/wan_2.2_14b_t2v.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=0ce44ad0e8f5e8dff6c9324404ee5e46)

  1. Stellen Sie sicher, dass der erste Node `Load Diffusion Model` das Modell `wan2.2_t2v_high_noise_14B_fp8_scaled.safetensors` lädt.
  2. Stellen Sie sicher, dass der zweite Node `Load Diffusion Model` das Modell `wan2.2_t2v_low_noise_14B_fp8_scaled.safetensors` lädt.
  3. Stellen Sie sicher, dass der Node `Load CLIP` das Modell `umt5_xxl_fp8_e4m3fn_scaled.safetensors` lädt.
  4. Stellen Sie sicher, dass der Node `Load VAE` das Modell `wan_2.1_vae.safetensors` lädt.
  5. (Optional) Im Node `EmptyHunyuanLatentVideo` können Sie die Einstellungen für die Größe und die Gesamtzahl der Videoframes (`length`) anpassen.
  6. (Optional) Wenn Sie die Prompts (Positiv und Negativ) ändern möchten, tun Sie dies im Node `CLIP Text Encoder` in Schritt 5.
  7. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung auszuführen.



## Wan2.2 14B I2V Workflow-Beispiel für Bild zu Video

### Wan 2.2 14B Bild zu Video

Mit Wan 2.2 verwandeln Sie statische Bilder in dynamische Videos, mit präziser Steuerung der Bewegung und Beibehaltung des Stils. ![Vorschau des Workflows Wan 2.2 14B Bild zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_14B_i2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 2.2 14B Image to Video“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## video_wan2_2_14B_i2v_input_image.jpg

`LoadImage`-Node 97 · `video_wan2_2_14B_i2v_input_image.jpg`

**Beispielausgabe**

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/video_wan2_2_14B_i2v_input_image.jpg)

### 2\. Modelle manuell herunterladen

Alle genannten Modelle finden Sie unter [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged). **Diffusionsmodelle**

## wan2.2_i2v_high_noise_14B_fp16.safetensors

I2V-Diffusionsmodell für hohes Rauschen. Ablegen in `ComfyUI/models/diffusion_models/`

## wan2.2_i2v_low_noise_14B_fp16.safetensors

I2V-Diffusionsmodell für niedriges Rauschen. Ablegen in `ComfyUI/models/diffusion_models/`

**VAE**

## wan_2.1_vae.safetensors

Wan2.1 VAE (kompatibel mit Wan2.2). Ablegen in `ComfyUI/models/vae/`

**Textencoder**

## umt5_xxl_fp8_e4m3fn_scaled.safetensors

FP8-Textencoder. Ablegen in `ComfyUI/models/text_encoders/`
    
    
    ComfyUI/
    ├───📂 models/
    │   ├───📂 diffusion_models/
    │   │   ├─── wan2.2_i2v_low_noise_14B_fp16.safetensors
    │   │   └─── wan2.2_i2v_high_noise_14B_fp16.safetensors
    │   ├───📂 text_encoders/
    │   │   └─── umt5_xxl_fp8_e4m3fn_scaled.safetensors 
    │   └───📂 vae/
    │       └── wan_2.1_vae.safetensors
    

### 3\. Den Schritten folgen

![Schrittdiagramm](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2_2/wan_2.2_14b_i2v.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=a9c4c6cfa365f7a0e4d7274b6c799316)

  1. Stellen Sie sicher, dass der erste `Load Diffusion Model`-Node das Modell `wan2.2_t2v_high_noise_14B_fp8_scaled.safetensors` lädt.
  2. Stellen Sie sicher, dass der zweite `Load Diffusion Model`-Node das Modell `wan2.2_t2v_low_noise_14B_fp8_scaled.safetensors` lädt.
  3. Stellen Sie sicher, dass der `Load CLIP`-Node das Modell `umt5_xxl_fp8_e4m3fn_scaled.safetensors` lädt.
  4. Stellen Sie sicher, dass der `Load VAE`-Node das Modell `wan_2.1_vae.safetensors` lädt.
  5. Laden Sie im `Load Image`-Node das Bild hoch, das als erstes Frame verwendet werden soll.
  6. Wenn Sie die Prompts (positiv und negativ) ändern müssen, tun Sie dies im `CLIP Text Encoder`-Node in Schritt 6.
  7. (Optional) In `EmptyHunyuanLatentVideo` können Sie die Einstellungen für die Größe und die Gesamtzahl der Videoframes (`length`) anpassen.
  8. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung auszuführen.



## Wan2.2 14B FLF2V Workflow-Beispiel

Der Workflow für erstes und letztes Frame verwendet dieselben Modellspeicherorte wie der I2V-Abschnitt.

### Wan 2.2 14B: Erstes und letztes Bild zu Video

Generieren Sie glatte Videotransitionen, indem Sie Start- und Endframe festlegen. ![Vorschau des Workflows Wan 2.2 14B First-Last Frame to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_14B_flf2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 2.2 14B First-Last Frame to Video“ suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## video_wan2_2_14B_flf2v_start_image.png

`LoadImage`-Node 62 · `video_wan2_2_14B_flf2v_start_image.png`

## video_wan2_2_14B_flf2v_end_image.png

`LoadImage`-Node 68 · `video_wan2_2_14B_flf2v_end_image.png`

![video_wan2_2_14B_flf2v_start_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/video_wan2_2_14B_flf2v_start_image.png)![video_wan2_2_14B_flf2v_end_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/video_wan2_2_14B_flf2v_end_image.png)

### 2\. Den Schritten folgen

![Schrittdiagramm](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/video/wan/wan2_2/wan_2.2_14b_flf2v.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=6def22f3de024219e66dd4ea7cae7c03)

  1. Laden Sie das Bild, das als Startframe dienen soll, in den ersten `Load Image`-Node hoch.
  2. Laden Sie das Bild, das als Endframe dienen soll, in den zweiten `Load Image`-Node hoch.
  3. Passen Sie die Größeneinstellungen im `WanFirstLastFrameToVideo`-Node an. 
     * Standardmäßig ist eine relativ kleine Größe eingestellt, damit Nutzer mit wenig VRAM nicht zu viele Ressourcen verbrauchen.
     * Wenn Sie genügend VRAM haben, können Sie eine Auflösung um 720P ausprobieren.
  4. Schreiben Sie passende Prompts, die zu Ihrem ersten und letzten Frame passen.
  5. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Videogenerierung auszuführen.



## Community-Ressourcen

### GGUF-Versionen

  * [bullerwins/Wan2.2-I2V-A14B-GGUF/](https://huggingface.co/bullerwins/Wan2.2-I2V-A14B-GGUF/)
  * [bullerwins/Wan2.2-T2V-A14B-GGUF](https://huggingface.co/bullerwins/Wan2.2-T2V-A14B-GGUF)
  * [QuantStack/Wan2.2 GGUFs](https://huggingface.co/collections/QuantStack/wan22-ggufs-6887ec891bdea453a35b95f3)

**Custom Node** [City96/ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF)

### WanVideoWrapper

[Kijai/ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) **Wan2.2-Modelle** [Kijai/WanVideo_comfy_fp8_scaled](https://hf-mirror.com/Kijai/WanVideo_comfy_fp8_scaled) **Wan2.1-Modelle** [Kijai/WanVideo_comfy/Lightx2v](https://huggingface.co/Kijai/WanVideo_comfy/tree/main/Lightx2v) **Lightx2v 4steps LoRA**

  * [Wan2.2-T2V-A14B-4steps-lora-rank64-V1](https://huggingface.co/lightx2v/Wan2.2-Lightning/tree/main/Wan2.2-T2V-A14B-4steps-lora-rank64-V1)



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan2_2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan2_2)

[Wan Animate 2](https://docs.comfy.org/de/tutorials/video/wan/wan-animate-2)[Wan2.2 Animate](https://docs.comfy.org/de/tutorials/video/wan/wan2-2-animate)
