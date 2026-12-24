---
url: https://docs.comfy.org/de/tutorials/video/wan/wan2-1-id-v2v/
title: Wan 2.1 ID-V2V in ComfyUI: Ein Video anhand eines bearbeiteten Frames neu gestalten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:44.567133+00:00
---

# Wan 2.1 ID-V2V in ComfyUI: Ein Video anhand eines bearbeiteten Frames neu gestalten - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan2-1-id-v2v/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
  * Wan 2.1 ID-V2V: Video-Restyling
    * Modelle herunterladen
    * So führen Sie den Workflow aus
  * Verwandte Seiten



Wan2.1

# Wan 2.1 ID-V2V in ComfyUI: Ein Video anhand eines bearbeiteten Frames neu gestalten

Seite kopierenSeite kopieren

Wan 2.1 ID-V2V lokal in ComfyUI: Erstes Frame bearbeiten; das Modell baut Szene, Beleuchtung und Stil neu auf, Personen behalten Identität und Bewegung.

Seite kopierenSeite kopieren

Wan 2.1 ID-V2V gestaltet ein Video neu, ohne die darin gezeigten Personen zu verlieren. Geben Sie ihm einen Quellclip und einen bearbeiteten Frame dieses Clips, und es erzeugt ein neues Video, dessen Szene, Beleuchtung und Stil der Bearbeitung folgen. Gesicht, Haare, Blick und Bewegung der Person stammen aus dem Originalmaterial und nicht aus der Bearbeitung. Das Modell ist ein Wan 2.1 Image-to-Video-Checkpoint mit VACE-Steuerung, veröffentlicht von Eyeline Labs als Forschungsartefakt. Es läuft mit offenen Gewichten auf Ihrer eigenen GPU, sodass der Clip das Gerät nie verlässt. Der Workflow ist für den Fall gedacht, dass Sie die Performance bereits gedreht haben und sie nun irgendwo anders stattfinden lassen möchten.

## Modell-Highlights

  * **Restyle mit einem einzelnen Frame** : Ändern Sie die Szene, das Licht oder den Look im ersten Frame des Clips, und die gesamte Aufnahme folgt
  * **Identität und Performance bleiben erhalten** : Das Motiv behält Gesicht, Haare, Blick und Bewegung des Quellclips, statt neu gezeichnet zu werden
  * **Das Timing bleibt unverändert** : Die Ausgabe läuft so lange wie der Quellclip und übernimmt dessen Bildrate
  * **Zwei Builds des Modells** : Der Standard-Build konditioniert auf das segmentierte Motiv, und eine zweite Version ergänzt Oberflächennormalen und Tiefe für eine präzisere Geometrie
  * **Vier Schritte pro Durchlauf** : Die Vorlage kombiniert das Modell mit einem destillierten LoRA, sodass ein Sample vier Schritte benötigt

**Lizenz** : Apache 2.0. **Herkunft der Gewichte** : Die Forschungs-Checkpoints werden in [Eyeline-Labs/ID-V2V](https://huggingface.co/Eyeline-Labs/ID-V2V) veröffentlicht. Der Single-File-Build, den diese Workflows laden, befindet sich in [Kijai/Wan_ID_V2V_comfy](https://huggingface.co/Kijai/Wan_ID_V2V_comfy), und der gemeinsam genutzte Text-Encoder sowie CLIP Vision befinden sich in [Comfy-Org/Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged).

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

## Wan 2.1 ID-V2V: Video-Restyling

Verwandeln Sie eine sonnige Küstenfahrt in eine regnerische Neon-Nacht. Das bearbeitete erste Einzelbild legt die neue Beleuchtung fest, während der Quellclip die Bewegung des Fahrers liefert.

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 2.1 ID-V2V: Video Restyling“ suchen

**Eingabematerialien**

## wan_coastal_rider_source.mp4

In `LoadVideo` laden. Der Clip, der neu gestaltet werden soll, und die Quelle der Bewegung

## wan_rider_midnight.png

In `LoadImage` laden. Das bearbeitete erste Einzelbild, das die neue Szene festlegt

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, werden beide Dateien für Sie geladen. Wenn Sie stattdessen die heruntergeladene JSON importieren, laden Sie die beiden Dateien herunter und wählen Sie sie in `LoadVideo` und `LoadImage` aus. Das bearbeitete Einzelbild gelangt zweimal in den Graph: als Startbild der Ausgabe und als Identitätsanker, der die Padding-Frames der Konditionierung füllt. Behalten Sie das Motiv beim Bearbeiten in derselben Pose und Position und ändern Sie, was es umgibt.

### Modelle herunterladen

Der Text-Encoder und der CLIP-Vision-Encoder stammen aus dem Repackage von Comfy-Org. Das Diffusionsmodell, der VAE und die destillierte LoRA sind Single-File-Builds derselben Version.

## Diffusionsmodell: wan_2.1_idv2v_int8_convrot.safetensors

In `ComfyUI/models/diffusion_models/` ablegen. Der INT8-ConvRot-Build, den die Vorlage lädt

## Text-Encoder: umt5_xxl_fp8_e4m3fn_scaled.safetensors

In `ComfyUI/models/text_encoders/` ablegen

## VAE: Wan2_1_VAE_bf16.safetensors

In `ComfyUI/models/vae/` ablegen

## CLIP Vision: clip_vision_h.safetensors

In `ComfyUI/models/clip_vision/` ablegen

## LoRA: lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors

In `ComfyUI/models/loras/` ablegen. Die LoRA zur Beschleunigung in vier Schritten
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── wan_2.1_idv2v_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── 📂 vae/
    │   │   └── Wan2_1_VAE_bf16.safetensors
    │   ├── 📂 clip_vision/
    │   │   └── clip_vision_h.safetensors
    │   └── 📂 loras/
    │       └── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    

### So führen Sie den Workflow aus

  1. ComfyUI auf 0.38.0 oder später aktualisieren: Der Workflow verwendet die Eingabe `ref_pad_image`.
  2. Die Vorlage aus der Vorlagenbibliothek öffnen oder die JSON importieren und die beiden Eingabedateien laden
  3. Das erste Einzelbild Ihres eigenen Clips bearbeiten, die neue Szene im positiven Prompt beschreiben und dann den Workflow in die Warteschlange einreihen

Legen Sie **Width** , **Height** und **Length (frames)** einmal fest: Die Vorlage steuert beide Wan-Nodes mit denselben drei Werten. Verwenden Sie für die Abmessungen Vielfache von 16 und 4n + 1 Frames. Der Clip liefert die Bildrate, und die Ausgabe ist stumm.

## Verwandte Seiten

  * [Wan2.1 VACE](https://docs.comfy.org/de/tutorials/video/wan/vace): das Control-Modell, auf dem dieser Checkpoint basiert
  * [Wan2.1](https://docs.comfy.org/de/tutorials/video/wan/wan-video): die Text-zu-Video- und Bild-zu-Video-Workflows für das Basismodell



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan2-1-id-v2v.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan2-1-id-v2v)

[Wan2.2 Fun Camera](https://docs.comfy.org/de/tutorials/video/wan/wan2-2-fun-camera)[Wan2.1](https://docs.comfy.org/de/tutorials/video/wan/wan-video)
