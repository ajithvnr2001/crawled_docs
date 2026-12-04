---
url: https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3-multiframe/
title: MiniMax H3 Multiframe: Videofortsetzungen und Multi-Shot-Szenen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:55.668510+00:00
---

# MiniMax H3 Multiframe: Videofortsetzungen und Multi-Shot-Szenen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3-multiframe/

## Auf dieser Seite

Nach oben

  * Modelle herunterladen
  * Modellspeicherung
  * Tipps zum Prompting
  * Prompts schreiben



MiniMax H3

# MiniMax H3 Multiframe: Videofortsetzungen und Multi-Shot-Szenen

Seite kopierenSeite kopieren

Erstellen Sie mit MiniMax H3 in ComfyUI Videofortsetzungen und Multi-Shot-Szenen, indem Sie Referenzframes mit Add Guide an festen Punkten der Zeitachse setzen.

Seite kopierenSeite kopieren

Generieren Sie Videofortsetzungen und Multi-Shot-Szenen, indem Sie Referenzframes an bestimmten Punkten der Ausgabe-Zeitachse verankern. Der Workflow kombiniert den Node Reference to Video mit verketteten Add Guide-Nodes: Jeder Add Guide fixiert ein Standbild (plus optionales Audio) an einem Frame-Index, sodass das Video in diesem Moment genau diese Komposition durchläuft. ![Vorschau des Workflows MiniMax H3 Multiframe Reference](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_minimax_h3_multiframe_reference-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MiniMax H3: Multiframe Reference“ suchen

## Frame-Referenz 1: h3_frame_ref_1.png

Identitätsreferenz und erstes Frame von Shot 1, oder verwenden Sie eigene Bilder.

## Frame-Referenz 2: h3_frame_ref_2.png

Keyframe, verankert bei 1.5s (Shot 2), oder verwenden Sie eigene Bilder.

## Frame-Referenz 3: h3_frame_ref_3.png

Keyframe, verankert bei 3.0s (Shot 3), oder verwenden Sie eigene Bilder.

## Frame-Referenz 4: h3_frame_ref_4.png

Erstes Frame, verankert bei 5.0s (Shot 4), oder verwenden Sie eigene Bilder.

## Modelle herunterladen

## Diffusion Model: minimax_h3_ref2va_pruned_int8_convrot

In `ComfyUI/models/diffusion_models/` ablegen

## Text Encoder: qwen3vl_32b_minimax_h3_nvfp4_awq

In `ComfyUI/models/text_encoders/` ablegen

## VAE: minimax_h3_video_vae_int8_convrot

In `ComfyUI/models/vae/` ablegen

## VAE: minimax_h3_audio_vae_fp32

In `ComfyUI/models/vae/` ablegen

## LoRA: minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16

Ermöglicht den optionalen Turbo-Modus per Lightning-LoRA. In `ComfyUI/models/loras/` ablegen

## Modellspeicherung
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── minimax_h3_ref2va_pruned_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
    │   ├── 📂 vae/
    │   │   ├── minimax_h3_video_vae_int8_convrot.safetensors
    │   │   └── minimax_h3_audio_vae_fp32.safetensors
    │   └── 📂 loras/
    │       └── minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors
    

## Tipps zum Prompting

  1. **Referenz per Tag** : `<Picture 1>` ist das Bild, das mit dem ersten `ref_images`-Slot verbunden ist, `<Picture 2>` mit dem zweiten und so weiter. In diesem Workflow ist `<Picture 1>` sowohl die Identitätssperre als auch das erste Frame des Videos
  2. **Zeitachsen-Anker vs. Referenzen** : Bilder, die nur mit Guide-Nodes verbunden sind, heften Kompositionen an bestimmte Frames an, sind aber für den Text-Encoder nicht sichtbar. Verbinden Sie sie zusätzlich mit weiteren `ref_images`-Slots, wenn der Prompt sie als `<Picture N>` sehen soll
  3. **Frame-Index** : Jeder Guide-Node übernimmt `frame_idx` in Frames bei 24fps; die Vorlage berechnet ihn aus Sekunden mit `round(seconds * 24)`. Negative Werte zählen vom Ende des Videos. Der Index plus die Länge des Guides muss innerhalb der generierten Dauer bleiben
  4. **Weitere Keyframes hinzufügen** : Kopieren Sie einen Guide-Block (Load Image + Frame Index + Math Expression + Add Guide for MiniMax H3) und halten Sie die `positive`-Ausgänge in Reihe in den Basic Guider geschaltet
  5. **Turbo-Modus (optional)** : Aktivieren Sie das Kontrollkästchen **Lightning LoRA** , um das 4-Schritt-Turbo-LoRA für eine deutlich schnellere Generierung zu nutzen, mit etwas geringerer Audio- und Bewegungsqualität



## Prompts schreiben

Der Prompt in der Vorlage folgt dem [Prompt-Leitfaden für den Full-Reference-Modus](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md): Er definiert jedes Motiv, ordnet jedes `<Picture N>` dem ersten Frame oder einem Keyframe eines Shots zu und schneidet an expliziten Zeitstempeln zwischen den Shots. Verwenden Sie dieselbe Struktur, wenn Sie eigene Multi-Shot-Prompts schreiben. Der Leitfaden ist im [Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3-prompt-guide) zusammengefasst.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/minimax/minimax-h3-multiframe.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/minimax/minimax-h3-multiframe)

[Native Workflows](https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3-native)[Fun ControlNet Union](https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3-fun-controlnet)
