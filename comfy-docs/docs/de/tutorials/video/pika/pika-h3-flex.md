---
url: https://docs.comfy.org/de/tutorials/video/pika/pika-h3-flex/
title: Pika H3 Flex: ComfyUI-Workflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:56.218175+00:00
---

# Pika H3 Flex: ComfyUI-Workflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/pika/pika-h3-flex/

## Auf dieser Seite

Nach oben

  * Wichtigste Funktionen
  * Vorlagen-Workflow auswählen
  * Text zu Video (T2V)
    * Modelle herunterladen
  * Referenz zu Video (Ref2VA)
    * Modelle herunterladen
  * Erstes und letztes Frame (FL2VA)
    * Modelle herunterladen
  * Modellspeicher
  * Prompting
  * FAQ



Pika

# Pika H3 Flex: ComfyUI-Workflows

Seite kopierenSeite kopieren

Pika H3 Flex in ComfyUI: Text zu Video, Referenz zu Video und Workflows für erstes und letztes Frame in sechs Schritten, mit synchronem Stereo-Audio.

Seite kopierenSeite kopieren

![Pika H3 Flex](https://mintcdn.com/dripart/icfaG51neLouz0RW/images/pika/pika-h3-flex-logo-black.png?fit=max&auto=format&n=icfaG51neLouz0RW&q=85&s=728a44c1e60884f629fd3785193d68b2) ![Pika H3 Flex](https://mintcdn.com/dripart/icfaG51neLouz0RW/images/pika/pika-h3-flex-logo-white.png?fit=max&auto=format&n=icfaG51neLouz0RW&q=85&s=3816cb5dde6a980b9edf9607ffc19d10) [Pika H3 Flex](https://github.com/Pika-Labs/Pika-H3-Flex) ist eine nachtrainierte Version von [MiniMax H3](https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3). Pika hat H3 auf einem kuratierten Multi-Task-Korpus aus Video-, Audio- und Referenzbeispielen feinabgestimmt, den 50-Schritte-Generator auf **sechs Schritte** herunterdestilliert und ihn anschließend mit Reward-Feedback und Präferenzoptimierung verfeinert. Ausgeliefert wird das Ganze als zwei LoRA-Adapter, die auf der MiniMax H3-Basis laufen, die Sie bereits in ComfyUI haben. Eine neue Modellarchitektur ist dafür also nicht erforderlich.

Die Adapter werden unter der [MiniMax H3 Community License Agreement](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) vertrieben. Lesen Sie die Nutzungsbedingungen, einschließlich der territorialen Bedingungen und der Bedingungen für die kommerzielle Nutzung, bevor Sie Ausgänge kommerziell verwenden.

## Wichtigste Funktionen

  * **Sechs Schritte, gleiches Niveau** : Ein 5-Sekunden-Clip mit 1344x768 ist auf einer einzelnen Karte in etwa einer Minute fertig, statt der 20 bis 50 Schritte, die ein nicht destillierter H3-Lauf benötigt
  * **Natives Stereo-Audio** : Dialog, SFX und Musik werden im selben Durchlauf wie das Bild generiert
  * **Referenzgesteuerte Kontrolle** : bis zu 12 Referenzen pro Generierung (9 Bilder, 3 Videos, 3 Audioclips), einschließlich Bewegungsreferenz-Video und Sprachproben
  * **Regie über mehrere Einstellungen** : Beschreiben Sie harte Schnitte, Kamerachoreografie und Dialog in einem einzigen Prompt
  * **Offene Gewichte** : Die beiden Adapter sind öffentlich und werden über den Standard-Node `LoraLoaderModelOnly` geladen



## Vorlagen-Workflow auswählen

In der **Vorlagenbibliothek** > **Video** stehen drei `video_pika_h3_flex_*` Vorlagen-Workflows zur Verfügung. Alle drei laden die H3-Basis plus einen Adapter und verwenden Pikas Sampling-Zeitplan mit sechs Schritten.

## Text zu Video

Nur Prompt, keine Bildeingabe. ComfyUI **0.44.0+**.

## Referenz zu Video

Zwei oder mehr Bildreferenzen steuern Identität, Requisiten und Szene. ComfyUI **0.44.0+**.

## Erstes und letztes Frame

Zwei Frames verankern den Anfang und das Ende der Aufnahme. ComfyUI **0.44.0+**.

Die drei Vorlagen nutzen Pikas veröffentlichten Sampling-Zeitplan mit sechs Schritten: `lcm` mit `ManualSigmas` und CFG 1.0 über `BasicGuider`. Behalten Sie die Sigma-Liste bei, belassen Sie die Adapterstärke bei 1.0 und stapeln Sie kein Turbo- oder Lightning-LoRA darüber, denn der Adapter ist bereits auf sechs Schritte destilliert und ein zweites Beschleunigungs-LoRA zerstört die Ausgabe.

## Text zu Video (T2V)

Generieren Sie ein Video mit synchronisiertem Audio allein aus einem Prompt.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Pika H3 Flex: Text to Video“ suchen

### Modelle herunterladen

## Diffusion Model: minimax_h3_fl2va_pruned_int8_convrot

In `ComfyUI/models/diffusion_models/` ablegen

## LoRA: pika_h3_flex_fl2va_v1_bf16

In `ComfyUI/models/loras/` ablegen

## Text Encoder: qwen3vl_32b_minimax_h3_nvfp4_awq

In `ComfyUI/models/text_encoders/` ablegen

## VAE: minimax_h3_video_vae_int8_convrot

In `ComfyUI/models/vae/` ablegen

## VAE: minimax_h3_audio_vae_fp32

In `ComfyUI/models/vae/` ablegen

## Referenz zu Video (Ref2VA)

Generieren Sie ein Video mit synchronisiertem Audio aus Referenzbildern. Die Referenzen tragen Identität, Kostüm, Objektform und Umgebung, während der Prompt die Aktion und die Einstellung liefert.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Pika H3 Flex: Reference to Video“ suchen

## Eingabebild: ref_pilot_profile.png

Referenz 1 in der Vorlage. Ersetzen Sie sie durch Ihr eigenes Motiv.

## Eingabebild: ref_subject_station.png

Referenz 2 in der Vorlage. Ersetzen Sie sie durch ein zweites Motiv oder eine Szene.

### Modelle herunterladen

## Diffusionsmodell: minimax_h3_ref2va_pruned_int8_convrot

In `ComfyUI/models/diffusion_models/` ablegen

## LoRA: pika_h3_flex_ref2va_v1_bf16

In `ComfyUI/models/loras/` ablegen

## Text Encoder: qwen3vl_32b_minimax_h3_nvfp4_awq

In `ComfyUI/models/text_encoders/` ablegen

## VAE: minimax_h3_video_vae_int8_convrot

In `ComfyUI/models/vae/` ablegen

## VAE: minimax_h3_audio_vae_fp32

In `ComfyUI/models/vae/` ablegen

## Erstes und letztes Frame (FL2VA)

Animieren Sie zwischen zwei Standbildern. Das erste Bild eröffnet die Einstellung, das zweite schließt sie, und der Prompt beschreibt den Weg dazwischen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Pika H3 Flex: FL2VA“ suchen

## Eingabebild: ref_popart_woman.png

Erstes Bild der Einstellung.

## Eingabebild: lastP_spin_jump_hole.png

Letztes Bild der Einstellung.

### Modelle herunterladen

## Diffusion-Modell: minimax_h3_fl2va_pruned_int8_convrot

Ablegen in `ComfyUI/models/diffusion_models/`

## LoRA: pika_h3_flex_fl2va_v1_bf16

Ablegen in `ComfyUI/models/loras/`

## Text Encoder: qwen3vl_32b_minimax_h3_nvfp4_awq

Ablegen in `ComfyUI/models/text_encoders/`

## VAE: minimax_h3_video_vae_int8_convrot

Ablegen in `ComfyUI/models/vae/`

## VAE: minimax_h3_audio_vae_fp32

Ablegen in `ComfyUI/models/vae/`

## Modellspeicher

Alle drei Vorlagen setzen diese Verzeichnisstruktur voraus. Die H3-Basisdateien werden mit den bestehenden MiniMax H3-Vorlagen gemeinsam genutzt; neu hinzu kommen nur die beiden Adapter.
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   ├── minimax_h3_fl2va_pruned_int8_convrot.safetensors
    │   │   └── minimax_h3_ref2va_pruned_int8_convrot.safetensors
    │   ├── 📂 loras/
    │   │   ├── pika_h3_flex_fl2va_v1_bf16.safetensors
    │   │   └── pika_h3_flex_ref2va_v1_bf16.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
    │   └── 📂 vae/
    │       ├── minimax_h3_video_vae_int8_convrot.safetensors
    │       └── minimax_h3_audio_vae_fp32.safetensors
    

## Prompting

Prompts folgen derselben Struktur wie der Rest von H3. Für T2V und FL2VA beschreiben Sie den Stil, dann jede Einstellung mit ihrer Kamerabewegung und anschließend die beiden Tonfelder. Für Ref2VA verwenden Sie die Vollreferenzform mit `subject_definitions`, `summary`, `retention_analysis`, `detailed_description`, `overall_soundscape` und `non_diegetic_music` und kennzeichnen Sie jede Referenz als `<Subject 1>`, `<Picture 1>`, `<Video 1>` oder `<Audio 1>`. Lesen Sie den [Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3-prompt-guide) für die vollständige Syntax, einschließlich Kameravokabular und Dialog-Tags. Praktische Hinweise aus den Tests der veröffentlichten Adapter:

  * **Die Kameraamplitude ist ein Richtwert.** Beschreiben Sie die Bewegung als Teil des Einstellungssatzes und geben Sie ihr immer einen Stopp-Punkt an. Explizite Gradangaben und Schnittzeitstempel können um 0.2 bis 0.3 Sekunden danebenliegen oder in die entgegengesetzte Richtung gehen.
  * **Beschreiben Sie den Bildausschnitt als Inhalt.** „Totale“ allein wird tendenziell als Halbnah gerendert; die Aussage, dass das Motiv klein in einem großen leeren Raum ist, hält die Totale besser.
  * **Feine Kontaktvorgaben sind unzuverlässig.** Eine Hand, die einige Zentimeter entfernt stoppen sollte, berührt in der Regel doch; sorgen Sie also dafür, dass der Moment auch dann funktioniert, wenn es zum Kontakt kommt.
  * **Gerenderter Text bleibt erhalten.** Kurze Beschriftungen auf Requisiten und Produkten bleiben bei Kamerabewegungen lesbar.



## FAQ

Kann ich diese Adapter mit den bestehenden MiniMax H3-Vorlagen verwenden?

Ja. Die [MiniMax H3-Vorlagen](https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3) verwenden `res_multistep` mit `BasicScheduler`, also den 20-Schritte-Pfad. Laden Sie den Pika-Adapter im LoRA-Node der Vorlage, wechseln Sie den Sampler auf `lcm` und ersetzen Sie den Scheduler durch `ManualSigmas`.

Warum sechs Schritte?

Pika hat den 50-Schritte-H3-Generator mit Distribution Matching Distillation destilliert und anschließend mit Reward-Feedback verfeinert. Sechs Schritte sind der trainierte Ablauf, daher bringt eine höhere Schrittzahl keinen zusätzlichen Detailgewinn, und eine Sigma-Liste mit weniger als sieben Werten bricht den Ablauf.

Wie viele Referenzen kann ich verbinden?

Der Ref2VA-Adapter akzeptiert bis zu 9 Bilder, 3 Videos und 3 eigenständige Audioclips, insgesamt 12 Dateien. Video- und Audioreferenzen müssen jeweils 2 bis 15 Sekunden lang sein, und die Gesamtdauer jedes Typs bleibt innerhalb von 15 Sekunden.

Woher stammen die Adapter?

Pika veröffentlicht sie unter [Pika-Labs/Pika-H3-Flex](https://huggingface.co/Pika-Labs/Pika-H3-Flex), und Comfy veröffentlicht die für ComfyUI bereiten Dateien unter denselben Dateinamen in [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/loras) erneut. Die Nodes der Vorlage verweisen auf das Comfy-Repack.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/pika/pika-h3-flex.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/pika/pika-h3-flex)

[Prompt-Leitfaden](https://docs.comfy.org/de/tutorials/video/minimax/minimax-h3-prompt-guide)[LTX-2.5 DFR](https://docs.comfy.org/de/tutorials/video/ltx/ltx-2-5-dfr)
