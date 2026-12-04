---
url: https://docs.comfy.org/de/tutorials/video/zai/scail2/
title: SCAIL-2 in ComfyUI: Charakteranimation und -ersetzung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:57.532052+00:00
---

# SCAIL-2 in ComfyUI: Charakteranimation und -ersetzung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/zai/scail2/

## Auf dieser Seite

Nach oben

  * SCAIL-2-Workflow zur Figurenersetzung
    * SCAIL-2 Figurenersetzung
  * So funktioniert der Workflow
    * Lange Videos
  * Zwei Modi
  * Eingaben und Parameter
    * Gemeinsame Parameter (Base & Extend)
    * SAM3-Tracking (zwei Eingänge)
  * Modelle installieren
    * Erforderliche Modelle
    * Speicherorte der Dateien



ZAI

# SCAIL-2 in ComfyUI: Charakteranimation und -ersetzung

Seite kopierenSeite kopieren

Steuern Sie mit SCAIL-2 ein Referenzbild einer Figur per Treibervideo an, um sie zu animieren oder im Video zu ersetzen.

Seite kopierenSeite kopieren

**SCAIL-2** ist ein End-to-End-Modell für Charakteranimation auf Basis von Wan2.1. Es steuert ein Referenzbild eines Charakters mit einem Steuervideo und ermöglicht sowohl Charakteranimation (ein Charakter führt die Bewegung aus) als auch Charakterersetzung im Video (eine verfolgte Person in einem Video durch den Referenzcharakter ersetzen). **Wichtigste Funktionen** :

  * **End-to-End-Charakteranimation** : Steuern Sie ein Standbild eines Charakters mit der Bewegung aus einem Steuervideo
  * **Zwei Modi** : Animationsmodus (der Charakter führt die Bewegung aus) und Ersetzungsmodus (die verfolgte Person durch den Referenzcharakter ersetzen)
  * **Unterstützung für lange Videos** : Chunk-basierte erweiterte Generierung mit Frame-Überlappung zwischen den Segmenten
  * **Integrierte ComfyUI-Nodes** : Nutzt die nativen Nodes `WanSCAILToVideo`, `SCAIL2ColoredMask` und `SAM3` für das Tracking. Es sind keine Custom Nodes erforderlich, abgesehen von den üblichen Modell-Downloads.

**Verwandte Links** :

  * [Hugging Face: SCAIL-2](https://huggingface.co/zai-org/SCAIL-2)
  * [SCAIL-2 Diffusion Model](https://huggingface.co/Comfy-Org/SCAIL-2)



## SCAIL-2-Workflow zur Figurenersetzung

### SCAIL-2 Figurenersetzung

Ersetzen Sie eine Figur in einem Video und behalten Sie dabei die Bewegung und den Szenenkontext bei. ![Vorschau des SCAIL-2-Workflows zur Figurenersetzung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan21_scail2_character_replacement-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „SCAIL-2: Character Replacement“ suchen

**Eingabematerialien**

## Referenzbild

Laden Sie das standardmäßige Referenzbild der Figur herunter oder verwenden Sie Ihr eigenes.

## Steuerungsvideo

Laden Sie das standardmäßige Steuerungsvideo herunter oder verwenden Sie Ihr eigenes.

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

## So funktioniert der Workflow

Dieser Workflow verwendet zwei Subgraph-Nodes: einen **Base** -Subgraph (erstes Segment) und einen **Extend** -Subgraph (nachfolgende Segmente). Damit lassen sich Charakteranimationen für kurze und lange Videos erstellen.

  1. **Laden** Sie ein Driving-Video (`pose_video`) und ein Referenzbild der Figur.
  2. Der **Base** -Subgraph verarbeitet das erste Segment (standardmäßig 81 Frames).
  3. Der **Extend** -Subgraph verarbeitet die zusätzlichen Segmente ab Segment 2 und verkettet dabei `previous_frames` aus dem vorherigen Segment.
  4. Ergebnis in der Vorschau anzeigen und speichern.



## Mehr über Subgraph

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern können.

### Lange Videos

Berechnen Sie für längere Videos die Anzahl der Segmente: `ceil(total_frames / 76)`. Jedes Segment außer dem ersten verwendet den Extend-Subgraph. Duplizieren Sie den Extend-Node für weitere Segmente, verketten Sie die Ausgabe `previous_frames` und erhöhen Sie `segment_index`.

> **Hinweis:** `WanSCAILToVideo` kann nicht alle Segmente automatisch in die Warteschlange einreihen. Führen Sie jedes Segment manuell aus.

## Zwei Modi

Modus| `replace_mode`| Hintergrund der Steuerungsmaskierung| Zusammenfassung  
---|---|---|---  
**Ersetzung**| `true` (Standard)| Weiß| Die verfolgte Person im Steuervideo durch die Referenzfigur ersetzen  
**Animation**| `false`| Schwarz| Die Referenzfigur führt die Steuerbewegung aus  
  
Setzen Sie den Parameter `replace_mode` an beiden Subgraph-Nodes.

## Eingaben und Parameter

### Gemeinsame Parameter (Base & Extend)

Parameter| Beschreibung  
---|---  
`pose_video`| Das Driving-Video mit der zu übertragenden Bewegung  
`reference_image`| Das Charakterbild, das animiert oder eingefügt werden soll  
`prompt`| Beschreibung des Ausgabevideos  
`replace_mode`| `true` = Ersetzung, `false` = Animation  
`segment_index`| `1` für das erste Segment, `2+` für die Fortsetzung. Pose-Offset = `76 × (index − 1)`  
`width` / `height`| Ausgabeauflösung, z. B. `896×512`. Muss durch 16 teilbar sein  
`frame_count`| Frames pro Segment (Standard: 81)  
`previous_frame_count`| Überlappende Frames zwischen Segmenten (Standard: 5)  
`pose_strength` / `pose_start` / `pose_end`| Stärke und Timing der Pose-Konditionierung  
  
### SAM3-Tracking (zwei Eingänge)

Die Eingänge `sam3_video_object` und `sam3_image_object` steuern das Maskentracking von SAM3, **nicht** den Ausgabe-Prompt von SCAIL-2. Sie legen fest, welche Objekte für die farbigen Maskierungen verfolgt werden:

Eingabe| Ziel| Ausgabe  
---|---|---  
`sam3_video_object`| Driving-Video| `pose_video_mask`  
`sam3_image_object`| Referenzbild| `reference_image_mask`  
  
  * Verwenden Sie Open-Vocabulary-Text (Standard: `human`)
  * Verwenden Sie denselben Begriff, wenn das Motiv in Video und Referenz identisch ist
  * Verwenden Sie unterschiedliche Begriffe, wenn Video und Referenz einen unterschiedlichen Fokus benötigen (z. B. bei überfüllten Szenen)



## Modelle installieren

Aktualisieren Sie ComfyUI zuerst auf die neueste Version, damit die integrierten Nodes WanSCAILToVideo und SCAIL2ColoredMask verfügbar sind.

### Erforderliche Modelle

**diffusion_models**

  * [wan2.1_14B_SCAIL_2_fp16.safetensors](https://huggingface.co/Comfy-Org/SCAIL-2/blob/main/diffusion_models/wan2.1_14B_SCAIL_2_fp16.safetensors)

**text_encoders** (eine Option wählen)

  * [umt5_xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors)

**clip_vision**

  * [clip_vision_h.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/clip_vision/clip_vision_h.safetensors)

**vae**

  * [Wan2_1_VAE_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Wan2_1_VAE_bf16.safetensors)

**loras**

  * [lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Lightx2v/lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors)
  * [wan2.1_SCAIL_2_DPO_lora_bf16.safetensors](https://huggingface.co/Comfy-Org/SCAIL-2/blob/main/loras/wan2.1_SCAIL_2_DPO_lora_bf16.safetensors)

**checkpoints**

  * [sam3.1_multiplex_fp16.safetensors](https://huggingface.co/Comfy-Org/sam3.1/blob/main/checkpoints/sam3.1_multiplex_fp16.safetensors)



### Speicherorte der Dateien
    
    
    ComfyUI/
    ├── models/
    │   ├── diffusion_models/
    │   │   └── wan2.1_14B_SCAIL_2_fp16.safetensors
    │   ├── text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── clip_vision/
    │   │   └── clip_vision_h.safetensors
    │   ├── vae/
    │   │   └── Wan2_1_VAE_bf16.safetensors
    │   ├── loras/
    │   │   ├── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    │   │   └── wan2.1_SCAIL_2_DPO_lora_bf16.safetensors
    │   └── checkpoints/
    │       └── sam3.1_multiplex_fp16.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/zai/scail2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/zai/scail2)

[Kandinsky 5.0](https://docs.comfy.org/de/tutorials/video/kandinsky/kandinsky-5)[YuE2](https://docs.comfy.org/de/tutorials/audio/yue2/yue2)
