---
url: https://docs.comfy.org/de/tutorials/video/wan/wan-alpha/
title: Wan-Alpha in ComfyUI: Transparente Videogenerierung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:56.943977+00:00
---

# Wan-Alpha in ComfyUI: Transparente Videogenerierung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan-alpha/

## Auf dieser Seite

Nach oben

  * Video-Tutorial
  * Ressourcen
  * Wan-Alpha Text-zu-Video-Workflow (14B)
    * 1\. Workflow herunterladen
    * 2\. Modelle installieren
    * 3\. Workflow Schritt für Schritt abschließen



Wan2.1

# Wan-Alpha in ComfyUI: Transparente Videogenerierung

Seite kopierenSeite kopieren

Erzeugen Sie Videos mit Alpha-Kanal-Transparenz in ComfyUI mit Wan-Alpha auf Basis von Wan2.1-14B-T2V für Compositing und halbtransparente Effekte.

Seite kopierenSeite kopieren

Wan-Alpha ist ein spezialisiertes Text-zu-Video-Modell, das hochwertige Videos mit Alpha-Kanal-Transparenz erzeugt. Aufbauend auf dem Basismodell Wan2.1-14B-T2V erstellt es Videos mit transparentem Hintergrund und halbtransparenten Objekten und eignet sich damit ideal für Compositing-Workflows. Das Modell zeichnet sich bei der Erzeugung transparenter Hintergründe, halbtransparenter Objekte (Blasen, Glas, Wasser), leuchtender Effekte und feiner Details mit korrektem Alpha-Kanal (Haare, Rauch, Partikel) aus.

# Video-Tutorial

## Ressourcen

  * [Wan-Alpha GitHub](https://github.com/WeChatCV/Wan-Alpha)
  * [Hugging Face-Modell](https://huggingface.co/htdong/Wan-Alpha)
  * [ComfyUI-Version](https://huggingface.co/htdong/Wan-Alpha_ComfyUI)
  * [Forschungsarbeit](https://arxiv.org/pdf/2509.24979)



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

## Wan-Alpha Text-zu-Video-Workflow (14B)

### 1\. Workflow herunterladen

Aktualisieren Sie ComfyUI auf die neueste Version, laden Sie dann die Workflow-Datei herunter und ziehen Sie sie in ComfyUI, oder suchen Sie „Wan 2.1 Alpha T2V 14B“ in der Vorlagenbibliothek unter `Workflow` → `Browse Templates` → `Video`. ![Wan-Alpha T2V-Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2.1_alpha_t2v_14B-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan2.1 Alpha T2V“ suchen

### 2\. Modelle installieren

Alle genannten Modelle finden Sie unter [Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged). **Diffusionsmodelle** : Wählen Sie eine Version aus:

## wan2.1_t2v_14B_fp8_scaled.safetensors

FP8-skaliertes Diffusionsmodell. Ablegen in `ComfyUI/models/diffusion_models/`

## wan2.1_t2v_14B_bf16.safetensors

BF16-Diffusionsmodell. Ablegen in `ComfyUI/models/diffusion_models/`

**Text-Encoder**

## umt5_xxl_fp8_e4m3fn_scaled.safetensors

FP8-Text-Encoder. Ablegen in `ComfyUI/models/text_encoders/`

**VAE-Modelle**

## wan_alpha_2.1_vae_rgb_channel.safetensors

VAE für den RGB-Kanal. Ablegen in `ComfyUI/models/vae/`

## wan_alpha_2.1_vae_alpha_channel.safetensors

VAE für den Alpha-Kanal. Ablegen in `ComfyUI/models/vae/`

**LoRA-Modelle**

## wan_alpha_2.1_rgba_lora.safetensors

LoRA zur Alpha-Generierung. Ablegen in `ComfyUI/models/loras/`

## lightx2v_T2V_14B_cfg_step_distill_v2_lora_rank64_bf16.safetensors

Lightning-LoRA für schnelle Inferenz. Ablegen in `ComfyUI/models/loras/`

Speicherorte der Dateien:
    
    
    ComfyUI/
    ├── models/
    │   ├── diffusion_models/
    │   │   ├── wan2.1_t2v_14B_fp8_scaled.safetensors
    │   │   └── wan2.1_t2v_14B_bf16.safetensors
    │   ├── text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── vae/
    │   │   ├── wan_alpha_2.1_vae_rgb_channel.safetensors
    │   │   └── wan_alpha_2.1_vae_alpha_channel.safetensors
    │   └── loras/
    │       ├── wan_alpha_2.1_rgba_lora.safetensors
    │       └── lightx2v_T2V_14B_cfg_step_distill_v2_lora_rank64_bf16.safetensors
    

### 3\. Workflow Schritt für Schritt abschließen

  1. Stellen Sie sicher, dass im Node `Load Diffusion Model` das richtige Diffusionsmodell geladen ist
  2. Stellen Sie sicher, dass im Node `Load CLIP` die Datei `umt5_xxl_fp8_e4m3fn_scaled.safetensors` geladen ist
  3. Stellen Sie sicher, dass im Node `Load VAE` für RGB die Datei `wan_alpha_2.1_vae_rgb_channel.safetensors` geladen ist
  4. Stellen Sie sicher, dass im zweiten Node `Load VAE` für Alpha die Datei `wan_alpha_2.1_vae_alpha_channel.safetensors` geladen ist
  5. Stellen Sie sicher, dass im Node `LoRA Loader` die Datei `wan_alpha_2.1_rgba_lora.safetensors` geladen ist
  6. (Optional) Laden Sie `lightx2v_T2V_14B_cfg_step_distill_v2_lora_rank64_bf16.safetensors` im Lightning-LoRA-Node für eine schnellere Generierung
  7. Legen Sie Ihren positiven Prompt im Node `CLIP Text Encode (Positive Prompt)` fest
  8. (Optional) Ändern Sie die Videoabmessungen im Node `EmptyHunyuanLatentVideo`
  9. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie `Ctrl(Cmd) + Enter`, um die Generierung auszuführen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan-alpha.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan-alpha)

[Wan-Move](https://docs.comfy.org/de/tutorials/video/wan/wan-move)[WAN2l1 ATI](https://docs.comfy.org/de/tutorials/video/wan/wan-ati)
