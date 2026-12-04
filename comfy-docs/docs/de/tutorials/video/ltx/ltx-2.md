---
url: https://docs.comfy.org/de/tutorials/video/ltx/ltx-2/
title: LTX-2 in ComfyUI: Synchronisierte Audio-Video-Workflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:55.456871+00:00
---

# LTX-2 in ComfyUI: Synchronisierte Audio-Video-Workflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/ltx/ltx-2/

## Auf dieser Seite

Nach oben

  * Hauptmerkmale
  * Modell-Checkpoints
  * Erste Schritte
  * Workflows
    * Text zu Video
    * Bild zu Video
    * Steuerung zu Video
  * Prompting-Tipps
  * Ressourcen



LTX

# LTX-2 in ComfyUI: Synchronisierte Audio-Video-Workflows

Seite kopierenSeite kopieren

Mit LTX-2 in ComfyUI synchron Video und Audio erzeugen: Text zu Video, Bild zu Video, Video-zu-Video, Keyframe-Interpolation und 2x-Upscaler.

Seite kopierenSeite kopieren

[LTX-2](https://huggingface.co/Lightricks/LTX-2) ist ein auf DiT basierendes Audio-Video-Grundlagenmodell von Lightricks mit 19B Parametern. Es erzeugt synchronisiertes Video und Audio in einem einzigen Durchlauf und schafft so zusammenhängende Erlebnisse, bei denen Bewegung, Dialog, Hintergrundgeräusche und Musik gemeinsam entstehen.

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

  * **Synchronisierte Audio-Video-Generierung** : Erzeugt Bewegung, Dialoge, SFX und Musik in einem Durchlauf
  * **Mehrere Generierungsmodi** : Text zu Video, Bild zu Video und Video zu Video
  * **Steuerungsoptionen** : Canny-, Depth- und Pose-Steuerung für Video zu Video über IC-LoRAs
  * **Keyframe-gesteuerte Generierung** : Zwischen Keyframe-Bildern interpolieren
  * **Natives Upscaling** : Räumliche (2x) und zeitliche (2x) Upscaler für höhere Auflösung und FPS
  * **Prompt-Optimierung** : Unterstützung für automatische Prompt-Optimierung



## Modell-Checkpoints

Name| Beschreibung  
---|---  
ltx-2-19b-dev| Vollständiges Modell in bf16, flexibel und trainierbar  
ltx-2-19b-dev-fp8| Vollständiges Modell in fp8-Quantisierung  
ltx-2-19b-distilled| Destillierte Version, 8 Schritte, CFG=1  
ltx-2-spatial-upscaler-x2-1.0| 2x räumlicher Upscaler für höhere Auflösung  
ltx-2-temporal-upscaler-x2-1.0| 2x zeitlicher Upscaler für höhere FPS  
  
## Erste Schritte

LTX-2 wird in ComfyUI nativ unterstützt. So gehen Sie vor:

  1. Aktualisieren Sie ComfyUI auf die neueste Version.
  2. Öffnen Sie die **Vorlagenbibliothek** > **Video** > und wählen Sie einen beliebigen LTX-2-Workflow.
  3. Folgen Sie dem Pop-up, um Modelle herunterzuladen und den Workflow auszuführen.



## Workflows

### Text zu Video

Generieren Sie Videos aus Text-Prompts. ![ComfyUI-Workflow: LTX-2 T2V](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_t2v-1.webp)

## Text zu Video

Workflow herunterladen

## Auf Comfy Cloud ausführen

In Cloud öffnen

**Distillierte Version** (schneller, 8 Schritte): ![ComfyUI-Workflow: LTX-2 T2V Distilled](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_t2v_distilled-1.webp)

## Text zu Video (Distilled)

Workflow herunterladen

## Auf Comfy Cloud ausführen

In Cloud öffnen

### Bild zu Video

Generieren Sie Videos aus einem Eingabebild. ![ComfyUI-Workflow: LTX-2 I2V](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_i2v-1.webp)

## Bild zu Video

Workflow herunterladen

## Auf Comfy Cloud ausführen

In Cloud öffnen

**Eingabematerialien**

## Eingabebild

Laden Sie das standardmäßige Eingabebild herunter oder verwenden Sie Ihr eigenes Bild.

**Destillierte Version** (schneller, 8 Schritte): ![ComfyUI-Workflow: LTX-2 I2V Distilled](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_i2v_distilled-1.webp)

## Bild zu Video (destilliert)

Workflow herunterladen

## Auf Comfy Cloud ausführen

In Cloud öffnen

**Eingabematerialien**

## Eingabebild

Laden Sie das standardmäßige Eingabebild herunter oder verwenden Sie Ihr eigenes Bild.

### Steuerung zu Video

Generieren Sie Videos mit struktureller Steuerung mithilfe von IC-LoRAs. **Tiefensteuerung:** ![ComfyUI Workflow - LTX-2 Tiefe zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_depth_to_video-1.webp)

## Tiefe zu Video

Workflow herunterladen

## Auf Comfy Cloud ausführen

In Cloud öffnen

**Eingabematerialien**

## Eingabebild

Laden Sie das standardmäßige Tiefen-Eingabebild herunter oder verwenden Sie Ihr eigenes.

## Eingabevideo

Laden Sie das standardmäßige Eingabevideo herunter oder verwenden Sie Ihr eigenes.

**Canny-Steuerung:** ![ComfyUI Workflow - LTX-2 Canny zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_canny_to_video-1.webp)

## Canny zu Video

Workflow herunterladen

## Auf Comfy Cloud ausführen

In Cloud öffnen

**Eingabematerialien**

## Eingabebild

Laden Sie das standardmäßige Canny-Eingabebild herunter oder verwenden Sie Ihr eigenes.

## Eingabevideo

Laden Sie das standardmäßige Eingabevideo herunter oder verwenden Sie Ihr eigenes.

**Posen-Steuerung:** ![ComfyUI Workflow - LTX-2 Pose zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_ltx2_pose_to_video-1.webp)

## Pose zu Video

Workflow herunterladen

## Auf Comfy Cloud ausführen

In Cloud öffnen

**Eingabematerialien**

## Eingabebild

Laden Sie das standardmäßige Posen-Eingabebild herunter oder verwenden Sie Ihr eigenes.

## Eingabevideo

Laden Sie das standardmäßige Eingabevideo herunter oder verwenden Sie Ihr eigenes.

## Prompting-Tipps

Wenn Sie Prompts für LTX-2 schreiben, konzentrieren Sie sich auf detaillierte, chronologische Beschreibungen von Aktionen und Szenen. Fassen Sie konkrete Bewegungen, Erscheinungsbilder, Kamerawinkel und Umgebungsdetails in einem einzigen fließenden Absatz zusammen. Beginnen Sie direkt mit der Aktion und halten Sie die Beschreibungen wörtlich und präzise. Strukturieren Sie Ihre Prompts so:

  * Hauptaktion in einem einzigen Satz
  * Konkrete Details zu Bewegungen und Gesten
  * Aussehen von Charakteren und Objekten
  * Details zu Hintergrund und Umgebung
  * Kamerawinkel und Kamerabewegungen
  * Beleuchtung und Farben
  * Alle Änderungen oder plötzlichen Ereignisse

Halten Sie Prompts für beste Ergebnisse unter 200 Wörtern.

## Ressourcen

  * [GitHub-Repository](https://github.com/Lightricks/LTX-2)
  * [Hugging Face Modell](https://huggingface.co/Lightricks/LTX-2)
  * [LTX-2 Prompting-Leitfaden](https://ltx.video/blog/how-to-prompt-for-ltx-2)
  * [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo/)



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/ltx/ltx-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/ltx/ltx-2)

[LTX-2.3](https://docs.comfy.org/de/tutorials/video/ltx/ltx-2-3)[LTX-0.9.5](https://docs.comfy.org/de/tutorials/video/ltxv)
