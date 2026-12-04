---
url: https://docs.comfy.org/de/tutorials/video/wan/wan-animate-2/
title: Wan Animate 2: Motionstransfer - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:56.397806+00:00
---

# Wan Animate 2: Motionstransfer - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/wan/wan-animate-2/

## Auf dieser Seite

Nach oben

  * Modellhighlights
  * Wan Animate 2 Workflow
    * Modelle herunterladen
    * Workflow-Anweisungen
    * Auf längere Videos erweitern



Wan Video

# Wan Animate 2: Motionstransfer

Seite kopierenSeite kopieren

Animieren Sie ein Standbild mit Wan Animate 2 in ComfyUI: Bewegung direkt aus einem Steuervideo übertragen, ohne Pose-Extraktion oder Skelett-Vorverarbeitung.

Seite kopierenSeite kopieren

Wan Animate 2 ist ein End-to-End-Framework für Charakteranimation vom Wan-Team, das Driving-Videos direkt in einem neu gestalteten Diffusion Transformer verarbeitet. Durch den Verzicht auf zwischengeschaltete Bewegungsextraktoren erreicht es eine hochgetreue Bewegungserzeugung und eine starke Identitätstreue: Eine Posenerkennung oder Skelettvorverarbeitung ist nicht erforderlich. Das Modell ergänzt außerdem eine textgesteuerte Kontrolle des Blickwinkels, wodurch die Kameraperspektive der Ausgabe vom Driving-Video entkoppelt wird. So können Sie eine unbewegte Figur mithilfe eines Driving-Videos animieren, dabei die Kamera unabhängig steuern und sogar einen neuen Hintergrund aus Ihrem Prompt generieren.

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

## Modellhighlights

  * **Direkte Bewegungsübertragung** : Animiert eine statische Figur anhand eines Steuervideos, ohne Pose-Extraktion oder Skelettvorverarbeitung
  * **Bewahrung der Identität** : Bewahrt Identität, Erscheinungsbild und Details der Referenzfigur unverändert
  * **Kamerasteuerung per Text** : Entkoppelt die Kameraperspektive der Ausgabe vom Steuervideo
  * **Neue Hintergründe** : Erzeugt aus Ihrem Text-Prompt einen neuen Hintergrund, statt den Hintergrund des Steuervideos zu kopieren
  * **Bewegung mit hoher Wiedergabetreue** : Reproduziert komplexe Bewegungen und Gesichtsausdrücke aus dem Steuervideo



## Wan Animate 2 Workflow

Animieren Sie eine unbewegte Figur anhand eines Driving-Videos und übertragen Sie die Bewegung direkt aus den Videoframes. Die Ausgabe bewahrt die Identität der Referenzfigur und erzeugt zugleich einen neuen Hintergrund sowie eine Kamerabewegung aus Ihrem Text-Prompt.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan Animate 2: Motion Transfer“ suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden Nodes hoch:

## Referenzbild

`LoadImage`-Node: pink_hair_mech_arms_ref.png (die zu animierende Figur)

## Driving-Video

`LoadVideo`-Node: street_dance_drive.mp4 (die Bewegungsquelle)

### Modelle herunterladen

Dieser Workflow verwendet das Diffusion-Modell `wan_animate_2_int8_convrot.safetensors`. Das Repository enthält außerdem BF16- und destillierte Varianten. Wenn Sie diese stattdessen verwenden möchten, ändern Sie die Modellauswahl im `UNETLoader`-Node. Alle Dateien sind im Repository [Comfy-Org/Wan-Animate-2](https://huggingface.co/Comfy-Org/Wan-Animate-2) verfügbar:

## Diffusion-Modell (INT8, erforderlich)

wan_animate_2_int8_convrot.safetensors: INT8-convrot-quantisiertes Diffusion-Modell, das dieser Workflow verwendet

## Diffusion-Modell (BF16, optional)

wan_animate_2_bf16.safetensors: Basismodell in voller Präzision. Erfordert eine Änderung der Modellauswahl im UNETLoader.

## Diffusion-Modell (Distill INT8, optional)

wan_animate_2_distill_int8_convrot.safetensors: Destillierte INT8-Variante. Erfordert eine Änderung der Modellauswahl im UNETLoader.

## Diffusion-Modell (Distill BF16, optional)

wan_animate_2_distill_bf16.safetensors: Destillierte BF16-Variante. Erfordert eine Änderung der Modellauswahl im UNETLoader.

## LoRA

lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors: LoRA zur Beschleunigung mit LightX2V

## Text Encoder

umt5_xxl_fp8_e4m3fn_scaled.safetensors: UMT5-XXL FP8 Text-Encoder

## CLIP Vision

clip_vision_h.safetensors: CLIP-Vision-Encoder

## VAE

Wan2_1_VAE_bf16.safetensors: Wan2.1 VAE zum Kodieren und Dekodieren

Legen Sie die Dateien in den folgenden Verzeichnissen ab:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   ├── wan_animate_2_bf16.safetensors
    │   │   ├── wan_animate_2_distill_bf16.safetensors
    │   │   ├── wan_animate_2_distill_int8_convrot.safetensors
    │   │   └── wan_animate_2_int8_convrot.safetensors
    │   ├── 📂 loras/
    │   │   └── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── 📂 clip_vision/
    │   │   └── clip_vision_h.safetensors
    │   └── 📂 vae/
    │       └── Wan2_1_VAE_bf16.safetensors
    

### Workflow-Anweisungen

  1. Stellen Sie sicher, dass alle Modelle korrekt geladen sind.
  2. Laden Sie das Referenzbild hoch: Die Figur in diesem Bild ist die Ziel-Figur, die animiert werden soll.
  3. Laden Sie das Steuervideo hoch: Seine Bewegung wird auf die Referenz-Figur übertragen.
  4. Aktualisieren Sie den Prompt, um die gewünschte Szene, den Hintergrund und die Kamerabewegung zu beschreiben.
  5. Klicken Sie auf `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Video zu generieren.



### Auf längere Videos erweitern

Längere Videos werden innerhalb des Workflows verarbeitet: Der Subgraph `Motion Transfer (Wan Animate 2)` läuft in einer Schleife (`StartLoop` / `EndLoop`) und generiert so lange weiter, bis das gesamte Driving-Video abgedeckt ist. Ein einziger Subgraph reicht also aus. Nichts muss dupliziert oder neu verdrahtet werden. Eine Schleifeniteration generiert 81 Frames, bei 24 fps etwa 3.4 Sekunden. Das ist der Wert `Int (fragment_length)` innerhalb des Subgraphs. Sie können ihn erhöhen, aber er muss eine zulässige Wan-Länge bleiben: 81, 85, 89 und so weiter, also `4n + 1`. Die Schleifenlogik liest die Frame-Anzahl des Driving-Videos, ermittelt, wie viele Fortsetzungen benötigt werden, und der Überhang wird gekürzt, sodass die Ausgabe genau so viele Frames enthält wie das Driving-Video. Jede Fortsetzung wiederholt das letzte Frame des vorherigen Segments, und dieses Duplikat wird entfernt. Dadurch fügt jedes zusätzliche Segment `fragment_length - 1` neue Frames hinzu. Die Schleifenverarbeitung nutzt die Kern-Loop-Nodes, daher benötigt der Workflow ComfyUI 0.36.0 oder neuer. Der Subgraph `Video Stitch` ist die Vergleichsvorschau: Er platziert das generierte Video neben dem Driving-Video. Er ist nicht Teil des Erweiterungspfads.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/wan/wan-animate-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/wan/wan-animate-2)

[LTX-0.9.5](https://docs.comfy.org/de/tutorials/video/ltxv)[Wan2.2](https://docs.comfy.org/de/tutorials/video/wan/wan2_2)
