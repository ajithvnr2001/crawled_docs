---
url: https://docs.comfy.org/de/tutorials/utility/video-segment-sam3/
title: SAM 3.1 in ComfyUI: Segment Anything in Bildern und Videos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:54.743763+00:00
---

# SAM 3.1 in ComfyUI: Segment Anything in Bildern und Videos - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/utility/video-segment-sam3/

## Auf dieser Seite

Nach oben

  * Wichtige Stärken
  * SAM 3.1 Segment-Workflows
    * 1\. Workflow herunterladen
    * SAM3: Videosegmentierung
    * SAM3: Bildsegmentierung
    * 2\. Modelle herunterladen
    * 3\. Workflows verwenden
  * Zusätzliche Hinweise



Segmentierung & Hintergrund

# SAM 3.1 in ComfyUI: Segment Anything in Bildern und Videos

Seite kopierenSeite kopieren

Objekte in Bildern und Videos mit Metas SAM 3.1 in ComfyUI segmentieren und verfolgen, per Text-, Punkt-, Rechteck- oder Maskierungs-Prompt.

Seite kopierenSeite kopieren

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

[SAM 3](https://ai.meta.com/sam3) (Segment Anything Model 3) ist Metas einheitliches Foundation-Modell für promptbare Segmentierung in Bildern und Videos. Es kann Objekte mithilfe von Text- oder visuellen Prompts wie Punkten, Rechtecken und Masken erkennen, segmentieren und verfolgen. Im Vergleich zu seinem Vorgänger [SAM 2](https://github.com/facebookresearch/sam2) führt SAM 3 die Möglichkeit ein, alle Instanzen eines Open-Vocabulary-Konzepts, das durch eine kurze Textphrase angegeben wird, vollständig zu segmentieren. [SAM 3.1 Multiplex](https://github.com/facebookresearch/sam3) ist das neueste Checkpoint-Release, das einen Shared-Memory-Ansatz für gemeinsames Multi-Objekt-Tracking einführt: deutlich schneller, ohne Genauigkeit einzubüßen. SAM 3.1 wird in ComfyUI nativ unterstützt (PR [#13408](https://github.com/Comfy-Org/ComfyUI/pull/13408)), und die Modellgewichte sind unter der [SAM License](https://github.com/facebookresearch/sam3/blob/main/LICENSE) verfügbar. [SAM 3 GitHub](https://github.com/facebookresearch/sam3) | [Paper (arXiv)](https://arxiv.org/abs/2604.02296) | [🤗 Model Hub](https://huggingface.co/Comfy-Org/sam3.1) SAM 3.1 segmentiert und verfolgt Objekte über Videoframes hinweg auf Basis von Text-Prompts. Das obige Beispiel zeigt die Segmentierungsausgabe mit Masken, die im gesamten Video auf die Zielobjekte angewendet werden.

### Wichtige Stärken

  * **Textgesteuerte Segmentierung** : Beschreiben Sie in natürlicher Sprache, was segmentiert werden soll. Manuelle Punkt- oder Rechteck-Annotationen sind nicht erforderlich.
  * **Unterstützung für Bilder und Videos** : funktioniert sowohl bei einzelnen Bildern als auch bei Videosequenzen mit Tracking über Frames hinweg
  * **Multi-Objekt-Unterstützung** : segmentieren und verfolgen Sie mehrere Objekte gleichzeitig mit durch Kommas getrennten Prompts
  * **Open-Vocabulary** : verarbeitet eine deutlich größere Menge an Open-Vocabulary-Konzepten als frühere Arbeiten



> **Einschränkungen:** Das Modell hat ein maximales Token-Limit von 32 für Text-Prompts. Für beste Ergebnisse halten Sie Prompts kurz und spezifisch für das Zielobjekt.

## SAM 3.1 Segment-Workflows

### 1\. Workflow herunterladen

Aktualisieren Sie Ihr ComfyUI auf die neueste Version, gehen Sie dann zu `Workflow` -> `Vorlagen durchsuchen` und suchen Sie die SAM 3.1 Workflows in der Kategorie Utility.

### SAM3: Videosegmentierung

Verwenden Sie das SAM3-Modell, um das Hauptmotiv oder den Inhalt aus einem Video zu segmentieren und bestimmte Objekte oder Bereiche zu isolieren. ![Vorschau des SAM3-Workflows zur Videosegmentierung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_video_segment_sam3-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video Segmentation: SAM3“ suchen

**Eingabedateien** Laden Sie diese Datei in den passenden `LoadVideo` Node hoch:

## drinking_unicorn.mp4

`LoadVideo` Node 115 · `drinking_unicorn.mp4`

**Beispielausgabe**

### SAM3: Bildsegmentierung

Verwenden Sie das SAM3-Modell, um das Hauptmotiv oder den Inhalt aus einem Foto oder Bild zu segmentieren und bestimmte Objekte oder Bereiche zu isolieren. ![Vorschau des SAM3-Workflows zur Bildsegmentierung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_image_segment_sam3-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Image Segmentation: SAM3“ suchen

**Eingabedateien** Laden Sie diese Datei in den passenden `LoadImage` Node hoch:

## neon_guitarist.png

`LoadImage` Node 79 · `neon_guitarist.png`

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/neon_guitarist.png)

### 2\. Modelle herunterladen

Das SAM 3.1 Modell wird im [Comfy-Org SAM 3.1 Modell-Repository](https://huggingface.co/Comfy-Org/sam3.1) gehostet.

  * [sam3.1_multiplex_fp16.safetensors](https://huggingface.co/Comfy-Org/sam3.1/blob/main/checkpoints/sam3.1_multiplex_fp16.safetensors)

Platzieren Sie es in der folgenden Verzeichnisstruktur:
    
    
    📂 ComfyUI/
    └── 📂 models/
        └── 📂 checkpoints/
            └── sam3.1_multiplex_fp16.safetensors
    

### 3\. Workflows verwenden

**Bildsegmentierung:**

  * **Bild** : Laden Sie ein Bild über den `Load Image` Node (legen Sie es im Ordner `input/` von ComfyUI ab)
  * **Objekt-Prompt** : Eine kurze Textbeschreibung des zu segmentierenden Objekts bzw. der Objekte, z. B. `person`, `car`, `cat`
  * Die Ausgabe ist eine auf das Bild angewendete Maske, mit einer RGBA-Vorschau, die das Segmentierungsergebnis zeigt

**Videosegmentierung:**

  * **Video** : Laden Sie ein Video über den `Load Video` Node
  * **Objekt-Prompt** : Wie beim Bild ein kurzer Text-Prompt, der beschreibt, was über die Frames hinweg verfolgt und segmentiert werden soll
  * Die Ausgabe liefert Masken und Begrenzungsrahmen für jedes Frame

**Prompt-Format:**

Prompt| Rolle  
---|---  
SAM3-Objekt-Prompt| Kurze Beschreibung davon, **was** segmentiert werden soll. Max. 32 Tokens.  
  
Um mehrere Motive getrennt anzugeben, trennen Sie sie durch Kommas und verwenden Sie `:N`, um die maximale Anzahl der pro Prompt erkannten Objekte festzulegen: `eye:2, window panels:4`

## Mehr über Subgraph erfahren

Dieser Workflow verwendet Subgraph Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

## Zusätzliche Hinweise

  * **Prompts kurz und spezifisch halten** : Das Modell hat ein Limit von 32 Tokens pro Prompt
  * **Erkennung mehrerer Objekte** : Verwenden Sie Kommas, um verschiedene Objekttypen zu trennen, und `:N`, um die Erkennungen pro Typ zu begrenzen
  * **Segmentierungsmasken** : Die Ausgabemaske kann als Eingabe für andere Workflows verwendet werden (z. B. Inpainting, Hintergrundentfernung)
  * **Aktualisierung erforderlich** : Stellen Sie sicher, dass ComfyUI auf die neueste Version aktualisiert ist, um die Unterstützung für SAM 3.1 zu nutzen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/utility/video-segment-sam3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/utility/video-segment-sam3)

[RelayVSR](https://docs.comfy.org/de/tutorials/utility/relayvsr)[WeVisOne-VL](https://docs.comfy.org/de/tutorials/utility/wevisone-vl)
