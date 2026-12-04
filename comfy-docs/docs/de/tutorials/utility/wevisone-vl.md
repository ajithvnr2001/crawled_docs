---
url: https://docs.comfy.org/de/tutorials/utility/wevisone-vl/
title: WeVisOne-VL in ComfyUI: Segmentierung und Erkennung per Text-Prompt - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:54.922969+00:00
---

# WeVisOne-VL in ComfyUI: Segmentierung und Erkennung per Text-Prompt - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/utility/wevisone-vl/

## Auf dieser Seite

Nach oben

  * Bildsegmentierung: WeVisOne-VL
  * Aufgaben
  * Modelle
  * Mehr Kontrolle über den Node



Segmentierung & Hintergrund

# WeVisOne-VL in ComfyUI: Segmentierung und Erkennung per Text-Prompt

Seite kopierenSeite kopieren

Segmentieren, erkennen, zählen und OCR in ComfyUI mit WeVisOne-VL: eine kurze Textabfrage hinein, Alpha-Mattes, Boxen, Punkte oder die Rohantwort heraus.

Seite kopierenSeite kopieren

WeVisOne-VL ist ein kompaktes Sprach-Bild-Modell, das in Formen statt in Prosa antwortet. Sie geben ihm ein Bild und eine kurze Textabfrage, und es liefert Boxen, Punkte oder eine Alpha-Matte pro Instanz in einem einzigen Durchlauf: keine Annotation, kein Prompting pro Objekt. In ComfyUI läuft es als Node **WeVisOne-VL Detect**. Die folgende Vorlage verpackt es in einen Subgraph und zeigt die Matte, die über das Quellbild gezeichneten Boxen sowie Freistellungen von Vordergrund und Hintergrund in der Vorschau an, sodass die Matte direkt in eine Kette zur Hintergrundentfernung, zum Masking oder zum Compositing passt. Die Gewichte sind die Apache-2.0-Releases von Tencent, für ComfyUI neu verpackt in [Comfy-Org/WeVisOne-VL](https://huggingface.co/Comfy-Org/WeVisOne-VL). Der Support ist in [ComfyUI #17632](https://github.com/Comfy-Org/ComfyUI/pull/17632) eingeflossen, und die Vorlage setzt ComfyUI 0.45.0 oder neuer voraus.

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

## Bildsegmentierung: WeVisOne-VL

Geben Sie in `query` ein, was ausgeschnitten werden soll, und führen Sie den Workflow aus. Mit der Standardaufgabe `segmentation` und der Abfrage `human` gibt der Graph eine kombinierte Maske der gefundenen Personen sowie deren Boxen zurück. Aktivieren Sie `individual_masks` am Node, um eine separate Maske pro Person zu erhalten. ![Vorschau des WeVisOne-VL-Segmentierungsworkflows mit Maske, Boxen und Ausschnitten](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_image_segment_wevisone_vl-1.webp)

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „Image Segmentation: WeVisOne-VL“

**Eingabematerial**

## utility_image_segment_wevisone_vl_input.png

In den `LoadImage`-Node laden

## Aufgaben

Das Widget `task` formuliert Ihre Abfrage in die Instruktion um, auf die der Checkpoint trainiert wurde. Jede Aufgabe erwartet ihre Abfrage in einer etwas anderen Form:

`task`| Abfrageform| Rückgabe  
---|---|---  
`segmentation`| Eine kurze Nominalphrase, etwa `human`| Alpha-Matte plus Rechtecke (eine kombinierte Matte, sofern `individual_masks` nicht aktiv ist)  
`detection`| Ein Label pro Zeile| Nur Rechtecke  
`referring`| Eine beschreibende Phrase, etwa `the cup on the left`| Rechtecke  
`point`| Ein Label pro Zeile| Mittelpunkte als JSON  
`count_box`| Das zu zählende Objekt| Eine Anzahl, mit einem Rechteck an jeder Instanz  
`count_point`| Das zu zählende Objekt| Eine Anzahl, mit einem Punkt an jeder Instanz  
`ocr`| Nichts| Ein Rechteck um jedes Wort im Bild  
`ocr_grounding`| Die exakt zu findende Zeichenkette| Ein Rechteck um diese Zeichenkette  
`visual_prompt`| Nichts, verwendet die Eingabe `bboxes`| Rechtecke für Objekte, die den Referenz-Rechtecken ähneln  
`freeform`| Beliebig| Die Rohantwort, wobei die Abfrage den gesamten Prompt bildet  
  
Halten Sie die Abfrage kurz. Ein vollständiger Satz lässt `segmentation` abschweifen, und eine Phrase, die das Objekt benennt, funktioniert besser als eine Beschreibung davon.

## Modelle

Der Workflow lädt den 2B-INT8-Textencoder. Die anderen drei Dateien sind Austauschvarianten für `clip_name` im Node `CLIPLoader` (Typ `stable_diffusion`): Das 4B-Paar ist schwerer und langsamer, und die BF16-Dateien tauschen Dateigröße gegen Präzision.

## 2B INT8 (dieser Workflow)

wevisone_vl_2b_int8_convrot.safetensors → ComfyUI/models/text_encoders/

## 2B BF16

wevisone_vl_2b_bf16.safetensors → ComfyUI/models/text_encoders/

## 4B INT8

wevisone_vl_4b_int8_convrot.safetensors → ComfyUI/models/text_encoders/

## 4B BF16

wevisone_vl_4b_bf16.safetensors → ComfyUI/models/text_encoders/

## Mehr Kontrolle über den Node

  * **`individual_masks`** : on, eine Maskierung pro Rechteck; off, eine kombinierte Maskierung pro Frame
  * **`max_length`** : Obergrenze für die Antwortlänge, standardmäßig 4096 Tokens und bis zu 32768
  * **Ausgänge** : `masks`, `bboxes`, `points` (JSON mit x, y, label und frame) und `text` (die unverarbeitete Antwort)



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/utility/wevisone-vl.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/utility/wevisone-vl)

[SAM 3.1-Segmentierung](https://docs.comfy.org/de/tutorials/utility/video-segment-sam3)[BiRefNet](https://docs.comfy.org/de/tutorials/utility/remove-background-birefnet)
