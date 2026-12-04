---
url: https://docs.comfy.org/de/tutorials/image/nvidia/pid-latent-upscale/
title: PiD in ComfyUI: 4x Latent-Upscale ohne VAE-Dekodierung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:41.621801+00:00
---

# PiD in ComfyUI: 4x Latent-Upscale ohne VAE-Dekodierung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/nvidia/pid-latent-upscale/

## Auf dieser Seite

Nach oben

  * So funktioniert PiD
    * Verfügbare PiD-Checkpoints
    * Subgraph-Einstellungen
    * Schritte zum Ausführen
  * Modelle herunterladen
    * Speicherort der Modelle
    * Beispielausgabe



PixelDiT

# PiD in ComfyUI: 4x Latent-Upscale ohne VAE-Dekodierung

Seite kopierenSeite kopieren

PiD (Pixel Diffusion Decoder) macht aus einem Diffusions-Latent in 4 destillierten Schritten ein 4x hochskaliertes Bild. Ohne separate VAE-Dekodierung.

Seite kopierenSeite kopieren

**PiD (Pixel Diffusion Decoder)** wandelt ein Diffusions-**Latent** in 4 destillierten Schritten im Pixelraum in ein **4-fach hochskaliertes Bild** um. Ein separater VAE-Decode ist nicht nötig. Dieser Workflow zeigt, wie Sie mit PiD ein Z-Image-Turbo-Latent von **1024px auf 4096px** hochskalieren. **Verwandte Links** :

  * [Comfy-Org/PixelDiT auf Hugging Face](https://huggingface.co/Comfy-Org/PixelDiT)
  * [nvidia/PixelDiT-1300M-1024px (offizielle Version)](https://huggingface.co/nvidia/PixelDiT-1300M-1024px)

![PiD Latent Upscale Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_pid_latent_upscale_dit-1.webp)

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

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „Image Upscale: PiD Latent Decode“

## So funktioniert PiD

PiD ordnet Checkpoints über den **VAE-/Latent-Raum** des vorgelagerten Modells (die Encoder-Seite) zu, nicht allein über den Namen des Diffusionsmodells. Sie müssen den PiD-Checkpoint auswählen, der dem Latent-Raum des Modells entspricht, das für die initiale Generierung verwendet wurde. Dieser Workflow verwendet **Z-Image-Turbo** (1024 px Latent zu 4096 px Ausgabe), das denselben 16-Kanal-VAE wie Flux.1 nutzt.

## Mehr über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

### Verfügbare PiD-Checkpoints

Alle Checkpoints werden von [Comfy-Org/PixelDiT](https://huggingface.co/Comfy-Org/PixelDiT) nach `models/diffusion_models/` heruntergeladen.

Checkpoint| Eingabe zu Ausgabe| Kompatibles Latent (VAE-Backbone)  
---|---|---  
[`pid_flux1_512_to_2048_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_flux1_512_to_2048_4step_bf16.safetensors)| 512 bis 2048| Flux1-dev 16-Kanal-VAE (Flux.1, Z-Image)  
[`pid_flux1_1024_to_4096_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_flux1_1024_to_4096_4step_bf16.safetensors)| 1024 bis 4096| Flux1-dev 16-Kanal-VAE (Flux.1, Z-Image) **(dieser Workflow)**  
[`pid_flux2_512_to_2048_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_flux2_512_to_2048_4step_bf16.safetensors)| 512 bis 2048| Flux2-dev 128-Kanal-VAE (Flux.2)  
[`pid_flux2_1024_to_4096_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_flux2_1024_to_4096_4step_bf16.safetensors)| 1024 bis 4096| Flux2-dev 128-Kanal-VAE (Flux.2)  
[`pid_sd3_512_to_2048_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_sd3_512_to_2048_4step_bf16.safetensors)| 512 bis 2048| SD3 medium 16-Kanal-VAE  
[`pid_sd3_1024_to_4096_4step_bf16`](https://huggingface.co/Comfy-Org/PixelDiT/resolve/main/diffusion_models/pid_sd3_1024_to_4096_4step_bf16.safetensors)| 1024 bis 4096| SD3 medium 16-Kanal-VAE  
  
### Subgraph-Einstellungen

Konfigurieren Sie diese Einstellungen im Subgraph **Latent Upscale Decode (PiD)** :

Einstellung| Wert| Beschreibung  
---|---|---  
`latent_format`| `flux`| `flux` für Flux.1/Flux.2/Z-Image, `sd3` für SD3 (Flux.2 wird automatisch anhand der 128 Kanäle erkannt)  
`degrade_sigma`| `0.0`| Wie „abgeschlossen“ das Eingabe-Latent ist. `0.0` für vollständig entrauscht (Standard), `0.1–0.8` für teilweise entrauscht, `1.0` für reines Rauschen  
  
### Schritte zum Ausführen

  1. **Latent generieren**. Verwenden Sie einen T2I-Workflow (z. B. Z-Image-Turbo), um ein Latent-Bild zu erzeugen.
  2. **Mit PiD verbinden**. Führen Sie das Latent dem Subgraph-Node **Latent Upscale Decode (PiD)** zu.
  3. **Checkpoint auswählen**. Wählen Sie den PiD-Checkpoint, der zum VAE-Latent-Raum Ihres vorgelagerten Modells passt.
  4. **Ausgabegröße festlegen**. Stellen Sie die PiD-Ausgabegröße auf das **4-fache** der Auflösung des Eingabe-Latents ein.
  5. **Ausführen**. Der Subgraph dekodiert und skaliert in einem einzigen Durchlauf mit 4 Schritten hoch.



## Modelle herunterladen

PiD ist Teil der PixelDiT-Modellfamilie. Dieser Workflow benötigt außerdem das Modell Z-Image-Turbo für die initiale Generierung.

## PiD Flux.1 1024 to 4096

pid_flux1_1024_to_4096_4step_bf16.safetensors: PiD-Checkpoint für den Latent-Raum von Flux.1 / Z-Image

## Z-Image-Turbo diffusion

z_image_turbo_bf16.safetensors: wird für die initiale Generierung vor dem PiD-Upscale verwendet

## Text Encoder (Z-Image)

qwen_3_4b.safetensors: Text-Encoder für Z-Image-Turbo

## VAE (Z-Image)

ae.safetensors: VAE für Z-Image-Turbo

## Text Encoder (PiD)

gemma_2_2b_it_elm_fp8_scaled.safetensors: Text-Encoder für den CLIPLoader des PiD-Subgraph (Typ: pixeldit)

> PiD verwendet einen integrierten **pixel_space** -VAE. Für PiD selbst ist keine separate VAE-Datei erforderlich.

### Speicherort der Modelle
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      ├── qwen_3_4b.safetensors
    │   │      └── gemma_2_2b_it_elm_fp8_scaled.safetensors
    │   ├── 📂 diffusion_models/
    │   │      ├── pid_flux1_1024_to_4096_4step_bf16.safetensors
    │   │      └── z_image_turbo_bf16.safetensors
    │   └── 📂 vae/
    │          └── ae.safetensors
    

### Beispielausgabe

![PiD Beispielausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_pid_latent_upscale_dit-2.webp)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/nvidia/pid-latent-upscale.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/nvidia/pid-latent-upscale)

[PixelDiT](https://docs.comfy.org/de/tutorials/image/pixeldit/pixeldit)[Krea 2](https://docs.comfy.org/de/tutorials/image/krea/krea-2)
