---
url: https://docs.comfy.org/de/tutorials/video/ltx/ltx-2-3/
title: LTX-2.3 in ComfyUI: Video- und Audio-Workflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:55.609411+00:00
---

# LTX-2.3 in ComfyUI: Video- und Audio-Workflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/ltx/ltx-2-3/

## Auf dieser Seite

Nach oben

  * Hauptmerkmale
  * Erste Schritte
  * Eine Vorlage auswählen
  * Native Workflows in ComfyUI
    * LTX-2.3: Text zu Video
    * Modelldownloads
    * Modellspeicher
    * Tipps zum Prompting
    * LTX-2.3: Bild zu Video
    * Modelle herunterladen
    * Modellspeicherung
    * LTX-2.3 Start- und Endbild zu Video
    * Modelle herunterladen
    * Modellspeicherung
    * LTX-2.3 Bild und Audio zu Video
    * Modelle herunterladen
    * Modellspeicher
    * LTX-2.3 IC-LoRA: Kombinierte Steuerung
    * Modell-Downloads
    * Modellspeicherung
    * Videos mit IC-LoRA bearbeiten
    * Untertitel aus einem Video entfernen
    * Ein Objekt aus einem Video entfernen
    * Archivmaterial wiederherstellen
    * Video-Outpainting
    * Googly Eyes anwenden
    * LTX-2.3 ID LoRA
    * Modelle herunterladen
    * Modellspeicherung
  * Tipps zum Prompting
  * Ressourcen



LTX

# LTX-2.3 in ComfyUI: Video- und Audio-Workflows

Seite kopierenSeite kopieren

LTX-2.3 in ComfyUI: native Workflows für Text zu Video, Bild zu Video, FLF2V, audiogesteuertes Video, IC-LoRA-Steuerung und ID-LoRA-Personalisierung.

Seite kopierenSeite kopieren

[LTX-2.3](https://huggingface.co/Lightricks/LTX-2.3) ist die neueste Weiterentwicklung des quelloffenen Audio-Video-Generierungsmodells von Lightricks und wird jetzt nativ in ComfyUI unterstützt. Aufbauend auf LTX-2 bietet diese Version deutliche Qualitätsverbesserungen bei feinen Details, Portraitvideos, der Audioqualität, der Konsistenz von Bild zu Video, beim Prompt-Verständnis und bei der Textwiedergabe. ComfyUI enthält sechs native Workflows für LTX-2.3, die jeweils für einen bestimmten Generierungsmodus ausgelegt sind:

  * **Text-to-Video** (T2V): Videos aus Text-Prompts generieren
  * **Image-to-Video** (I2V): Videos aus einem Eingabebild generieren
  * **FLF2V** : Zwischen einem Start- und einem Endbild interpolieren
  * **Image-Audio-to-Video** (IA2V): Lippensynchronisierte Videos aus einem Bild und Audio generieren
  * **IC-LoRA Union Control** : Die Videogenerierung mit Tiefen-, Posen- oder Kanten-Guidance steuern
  * **ID-LoRA** : Personalisierte Videos mit synchronisiertem Audio aus einem Referenzbild und einem Audioclip generieren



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

## Hauptmerkmale

  * **Feinere Details** : Neuer Latent-Raum und aktualisierter VAE für schärfere Texturen, sauberere Kanten und präzisere Bilder
  * **9:16-Porträt-Support** : Deutlich verbesserte Qualität für vertikale Porträt-Videos
  * **Besseres Audio** : Klarerer Ton mit weniger Rauschen und verbesserten Dialogen
  * **Verbessertes Bild zu Video** : Konsistentere Bewegungen und weniger Störungen
  * **Intelligenteres Prompt-Verständnis** : Verbesserter Text-Encoder für eine genauere Interpretation
  * **Nativer ComfyUI-Support** : Alle Workflows sind integriert, keine Custom Nodes erforderlich



## Erste Schritte

LTX-2.3 wird in ComfyUI nativ unterstützt. So starten Sie:

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Gehen Sie zu **Vorlagenbibliothek** > **Video** > wählen Sie einen beliebigen LTX-2.3-Workflow
  3. Folgen Sie dem Pop-up, um die Modelle herunterzuladen und den Workflow auszuführen



## Eine Vorlage auswählen

Sechs native LTX-2.3-Vorlagen sind in **Template Library** > **Video** verfügbar (Beispiele, keine vollständige Liste).

## Text to Video (T2V)

Text-Prompts mit verbessertem Prompt-Verständnis und Text-Rendering.

## Image to Video (I2V)

Animieren Sie ein Standbild mit flüssigerer Bewegung.

## First-Last Frame (FLF2V)

Interpolieren Sie zwischen einem Startbild und einem Endbild.

## Image + Audio (IA2V)

Lippensynchrones Video aus einem Bild und einem Audioclip.

## IC-LoRA Union Control

Guidance für Tiefen-, Posen-, Kanten- oder andere Steuerungsvideos.

## ID-LoRA

Personalisiertes Video mit synchronisiertem Audio aus Referenzbild und Stimme.

## Native Workflows in ComfyUI

### LTX-2.3: Text zu Video

Generieren Sie Videos aus Text-Prompts mit verbessertem Prompt-Verständnis und verbesserter Textdarstellung. ![Vorschau des Workflows LTX-2.3 Text to Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „LTX-2.3 T2V“ suchen

#### Modelldownloads

## Checkpoint: ltx-2.3-22b-dev-fp8

Ablegen in `ComfyUI/models/checkpoints/`

## LoRA: distilled 1.1

Ablegen in `ComfyUI/models/loras/`

## LoRA: gemma abliterated

Ablegen in `ComfyUI/models/loras/`

## Text Encoder: gemma 12B

Ablegen in `ComfyUI/models/text_encoders/`

## Upscaler: spatial x2

Ablegen in `ComfyUI/models/latent_upscale_models/`

#### Modellspeicher
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-dev-fp8.safetensors
    │   ├── 📂 loras/
    │   │   ├── ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors
    │   │   └── gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── gemma_3_12B_it_fp4_mixed.safetensors
    │   └── 📂 latent_upscale_models/
    │       └── ltx-2.3-spatial-upscaler-x2-1.1.safetensors
    

#### Tipps zum Prompting

  1. **Kernaktionen** : Beschreiben Sie Ereignisse und Aktionen so, wie sie im zeitlichen Verlauf stattfinden
  2. **Visuelle Details** : Beschreiben Sie alle visuellen Details, die im Video erscheinen sollen
  3. **Audio** : Beschreiben Sie Geräusche und Dialoge, die für die Szene benötigt werden



### LTX-2.3: Bild zu Video

Generieren Sie Videos aus einem Eingabebild mit verbesserter Bewegungskonsistenz. ![LTX-2.3 Image to Video Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_i2v-1.webp)

## Run on Comfy Cloud

In Comfy Cloud öffnen

## Download Workflow

JSON herunterladen oder in der Vorlagenbibliothek nach „LTX-2.3 I2V“ suchen

## Input Image: egyptian_queen.png

Laden Sie das standardmäßige Eingabebild herunter oder verwenden Sie Ihr eigenes Bild.

#### Modelle herunterladen

Der I2V-Workflow verwendet denselben Modellsatz wie Text zu Video.

## Checkpoint: ltx-2.3-22b-dev-fp8

In `ComfyUI/models/checkpoints/` ablegen

## LoRA: distilled 1.1

In `ComfyUI/models/loras/` ablegen

## LoRA: gemma abliterated

In `ComfyUI/models/loras/` ablegen

## Text Encoder: gemma 12B

In `ComfyUI/models/text_encoders/` ablegen

## Upscaler: spatial x2

In `ComfyUI/models/latent_upscale_models/` ablegen

#### Modellspeicherung
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-dev-fp8.safetensors
    │   ├── 📂 loras/
    │   │   ├── ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors
    │   │   └── gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── gemma_3_12B_it_fp4_mixed.safetensors
    │   └── 📂 latent_upscale_models/
    │       └── ltx-2.3-spatial-upscaler-x2-1.1.safetensors
    

* * *

### LTX-2.3 Start- und Endbild zu Video

Interpolieren Sie zwischen einem Startbild und einem Endbild, um einen glatten Videoübergang zu generieren. ![Vorschau des Workflows LTX-2.3 Start- und Endbild zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_flf2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „LTX-2.3 FLF2V“ suchen

## Startbild: high_view_classic_car.png

Erstes Einzelbild des Videos.

## Endbild: low_view_classic_car.png

Letztes Einzelbild des Videos.

#### Modelle herunterladen

Der FLF2V-Workflow verwendet den destillierten Checkpoint anstelle des Dev-Checkpoints.

## Checkpoint: ltx-2.3-22b-distilled-fp8

Ablegen in `ComfyUI/models/checkpoints/`

## Text Encoder: gemma 12B

Ablegen in `ComfyUI/models/text_encoders/`

#### Modellspeicherung
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-distilled-fp8.safetensors
    │   └── 📂 text_encoders/
    │       └── gemma_3_12B_it_fp4_mixed.safetensors
    

* * *

### LTX-2.3 Bild und Audio zu Video

Laden Sie ein Bild und eine Audiodatei hoch, um ein lippensynchrones Video mit synchronisierten Lippenbewegungen zu generieren. ![Vorschau des Workflows LTX-2.3 Bild und Audio zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_ia2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „LTX-2.3 IA2V“.

## Eingabebild: cactus_man.png

Referenzbild für die sprechende Figur.

## Referenzaudio: ltx_23_audio.mp3

Audiospur für die Lippensynchronisation.

#### Modelle herunterladen

Der IA2V-Workflow verwendet dieselben Modelle wie Text zu Video.

## Checkpoint: ltx-2.3-22b-dev-fp8

In `ComfyUI/models/checkpoints/` ablegen

## LoRA: distilled 1.1

In `ComfyUI/models/loras/` ablegen

## LoRA: gemma abliterated

In `ComfyUI/models/loras/` ablegen

## Text Encoder: gemma 12B

In `ComfyUI/models/text_encoders/` ablegen

## Upscaler: spatial x2

In `ComfyUI/models/latent_upscale_models/` ablegen

#### Modellspeicher
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-dev-fp8.safetensors
    │   ├── 📂 loras/
    │   │   ├── ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors
    │   │   └── gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── gemma_3_12B_it_fp4_mixed.safetensors
    │   └── 📂 latent_upscale_models/
    │       └── ltx-2.3-spatial-upscaler-x2-1.1.safetensors
    

* * *

### LTX-2.3 IC-LoRA: Kombinierte Steuerung

Generieren Sie LTX-2.3-Videos mit IC-LoRA und ausgerichteten Steuerungseingaben wie Tiefe, Pose oder Kanten. IC-LoRA ist ein In-Context-LoRA, das auf LTX-2.3 aufsetzt und strukturelle Guidance aus einem Referenzvideo anwendet. Es akzeptiert Steuerungssignale von verschiedenen Vorverarbeitungsschritten, darunter Tiefenkarten, Canny-Kanten und Posenskelette. Dieser Workflow verwendet einen Subgraph für die modulare Verarbeitung. ![LTX-2.3 IC-LoRA-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_ic_lora-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „LTX-2.3 IC-LoRA“ suchen

## Mehr über Subgraphs erfahren

Dieser Workflow verwendet einen Subgraph-Node für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

**Eingabematerialien**

## Steuerungsvideo: stone_ruins.mp4

Video, aus dem das Steuerungssignal extrahiert wird.

## Referenzbild: the_forgotten_gate.png

Referenzbild für Stil und Inhalt.

#### Modell-Downloads

## Checkpoint: ltx-2.3-22b-distilled-fp8

In `ComfyUI/models/checkpoints/` ablegen

## LoRA: IC-LoRA Union Control

In `ComfyUI/models/loras/` ablegen

## LoRA: gemma abliterated

In `ComfyUI/models/loras/` ablegen

## Text Encoder: gemma 12B

In `ComfyUI/models/text_encoders/` ablegen

## Geometrie: MoGe Normal

In `ComfyUI/models/geometry_estimation/` ablegen

#### Modellspeicherung
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-distilled-fp8.safetensors
    │   ├── 📂 loras/
    │   │   ├── ltx-2.3-22b-ic-lora-union-control-ref0.5.safetensors
    │   │   └── gemma-3-12b-it-abliterated_lora_rank64_bf16.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── gemma_3_12B_it_fp4_mixed.safetensors
    │   └── 📂 geometry_estimation/
    │       └── moge_2_vitl_normal_fp16.safetensors
    

* * *

### Videos mit IC-LoRA bearbeiten

IC-LoRA-Gewichte sind nicht auf die Steuerung der Generierung beschränkt. Die Vorlagenbibliothek enthält fertige LTX-2.3 IC-LoRA-Workflows zum Bearbeiten vorhandenen Materials, und jeder davon läuft in Comfy Cloud oder lokal in ComfyUI. Community-IC-LoRA-Checkpoints, die auf Basis von LTX-2.3 trainiert wurden (zum Beispiel die Familie [LTX2.3-ICEdit-Insight](https://huggingface.co/joyfox/LTX2.3-ICEdit-Insight)), sind ebenfalls mit dem nativen LTX-2.3-Modell kompatibel.

#### Untertitel aus einem Video entfernen

Entfernen Sie Untertitel, Bildunterschriften, Wasserzeichen oder andere Texteinblendungen aus einem Video: ![LTX-2.3 Vorschau des Workflows zum Entfernen von Untertiteln](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_ltx2_3_lora_remove_subtitles_from_video-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Remove Subtitles“ suchen

#### Ein Objekt aus einem Video entfernen

Entfernen Sie ein bestimmtes Objekt aus dem Vordergrund eines Videos, indem Sie es im Prompt beschreiben: ![LTX-2.3 Vorschau des Workflows zum Entfernen von Objekten](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_ltx2_3_obscura_remova_lora_remove_object_from_video-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Remove Object“ suchen

#### Archivmaterial wiederherstellen

Stellen Sie altes oder beschädigtes Archivmaterial wieder her: ![LTX-2.3 Vorschau des Workflows zum Wiederherstellen von Archivmaterial](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_ltx2_3_lora_restore_archival_footage-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Restore Archival“ suchen

#### Video-Outpainting

Erweitern Sie ein Video mit der LTX-2.3 Video Outpainting IC-LoRA in jede Richtung: ![LTX-2.3 Vorschau des Video-Outpainting-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_ltx2_3_lora_video_outpainting-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video Outpainting“ suchen

#### Googly Eyes anwenden

Wenden Sie die Googlyeyes LTX-2.3 LoRA auf ein Eingabevideo an, damit alle Personen im Bild Googly Eyes erhalten: ![LTX-2.3 Vorschau des Googly-Eyes-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/template_ltx2_3_lora_googly_eyes-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Googly Eyes“ suchen

Bei IC-LoRAs aus der Community legen Sie das Editing-LoRA in `ComfyUI/models/loras/` ab und laden es mit einem LoRA-Loader zusammen mit dem LTX-2.3 Checkpoint. Führen Sie den Workflow anschließend mit Ihrem Video als Eingabe und einem Prompt wie dem folgenden aus:
    
    
    Remove subtitles, captions, and related text occlusions from the video, restoring a clean and natural underlying image.
    

* * *

### LTX-2.3 ID LoRA

Generieren Sie personalisierte Videos mit synchronisiertem Audio aus einem Text-Prompt, einem Referenzbild und einem kurzen Audioclip. ID-LoRA passt das Erscheinungsbild und die Stimme einer Person in einem einzigen generativen Modell an. ![Vorschau des LTX-2.3 ID LoRA Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_3_id_lora-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „LTX-2.3 ID-LoRA“ suchen

## Referenzbild: vintage_thinker.png

Referenzbild für das Erscheinungsbild der Figur.

## Referenzaudio: ltx23_reference_audio.mp3

Audioclip zum Klonen der Stimme und für Lip-Sync.

#### Modelle herunterladen

## Checkpoint: ltx-2.3-22b-dev-fp8

Unter `ComfyUI/models/checkpoints/` ablegen

## LoRA: distilled 1.1

Unter `ComfyUI/models/loras/` ablegen

## LoRA: ID-LoRA TalkVid

Unter `ComfyUI/models/loras/` ablegen

## Text Encoder: gemma 12B

Unter `ComfyUI/models/text_encoders/` ablegen

## Upscaler: spatial x2

Unter `ComfyUI/models/latent_upscale_models/` ablegen

#### Modellspeicherung
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ltx-2.3-22b-dev-fp8.safetensors
    │   ├── 📂 loras/
    │   │   ├── ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors
    │   │   └── ltx-2.3-id-lora-talkvid-3k.safetensors
    │   ├── 📂 text_encoders/
    │   │   └── gemma_3_12B_it_fp4_mixed.safetensors
    │   └── 📂 latent_upscale_models/
    │       └── ltx-2.3-spatial-upscaler-x2-1.1.safetensors
    

## Tipps zum Prompting

Wenn Sie Prompts für LTX-2.3 schreiben, konzentrieren Sie sich auf detaillierte, chronologische Beschreibungen von Aktionen und Szenen:

  1. **Kernaktionen** : Beschreiben Sie Ereignisse und Aktionen so, wie sie im Laufe der Zeit ablaufen
  2. **Visuelle Details** : Beschreiben Sie alle visuellen Details, die im Video erscheinen sollen
  3. **Audio** : Beschreiben Sie Geräusche und Dialoge, die für die Szene benötigt werden



## Ressourcen

  * [Hugging Face Modell](https://huggingface.co/Lightricks/LTX-2.3)
  * [GitHub-Repository](https://github.com/Lightricks/LTX-2)
  * [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo/)
  * [IC-LoRA Modell](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Union-Control)



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/ltx/ltx-2-3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/ltx/ltx-2-3)

[LTX-2.5](https://docs.comfy.org/de/tutorials/video/ltx/ltx-2-5)[LTX-2.0](https://docs.comfy.org/de/tutorials/video/ltx/ltx-2)
