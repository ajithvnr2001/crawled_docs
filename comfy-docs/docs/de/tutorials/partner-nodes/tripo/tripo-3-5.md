---
url: https://docs.comfy.org/de/tutorials/partner-nodes/tripo/tripo-3-5/
title: Tripo H3.5 in ComfyUI: 3D aus Text, Bild und Ansichten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.599505+00:00
---

# Tripo H3.5 in ComfyUI: 3D aus Text, Bild und Ansichten - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/tripo/tripo-3-5/

## Auf dieser Seite

Nach oben

  * Tripo H3.5: Text zu Modell
  * Tripo H3.5: Bild zu Modell
  * Tripo H3.5: Multi-View to Model
  * Wissenswertes



Tripo

# Tripo H3.5 in ComfyUI: 3D aus Text, Bild und Ansichten

Seite kopierenSeite kopieren

Erzeugen Sie 3D-Modelle mit Tripo H3.5 Partner-Nodes in ComfyUI: bessere dünne Teile und vertiefte Formen als 3.1, plus Eingabe-Upscaling in allen 3 Vorlagen.

Seite kopierenSeite kopieren

Tripo H3.5 ist eine neue Modellversion innerhalb der Tripo Partner-Nodes, kein eigener Node. Wählen Sie `v3.5-20261108` in `model_version`, und dieselben Text-, Bild- und Multiview-Nodes führen das neuere Modell aus. Es bildet dünne Teile und vertiefte Formen besser ab als `v3.1-20260211`.

Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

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

## Tripo H3.5: Text zu Modell

Beschreiben Sie das Objekt: Der Node zeichnet zunächst ein Konzeptbild und modelliert daraus anschließend die Geometrie. Die Vorlage schreibt einen detaillierten Prompt und gibt ein GLB- oder FBX-Mesh plus eine Task-ID für die Nodes Tripo Rig und Retarget zurück. ![Vorschau des Workflows Tripo H3.5: Text zu Modell](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_5_text_to_model-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Tripo H3.5: Text to Model“ suchen

## Tripo H3.5: Bild zu Modell

Laden Sie ein Referenzbild hoch. Eine einzelne klare Ansicht des Motivs funktioniert am besten. ![Vorschau des Workflows Tripo H3.5: Bild zu Modell](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_5_image_to_model-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Tripo H3.5: Image to Model“ suchen

**Eingabematerial**

## api_tripo3_5_image_to_model_input.png

In den `LoadImage`-Node laden

## Tripo H3.5: Multi-View to Model

Laden Sie bis zu vier Ansichten desselben Objekts hoch. Zusätzliche Ansichten erfassen die Form vollständiger, einschließlich vertiefter und verdeckter Bereiche. ![Vorschau des Workflows Tripo H3.5: Multiview zu Modell](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_5_multiview_to_model-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Tripo H3.5: Multiview to Model“ suchen

**Eingabematerialien**

## front.png

Vorderansicht

## left.png

Linke Ansicht

## right.png

Rechte Ansicht

## back.png

Rückansicht

## Wissenswertes

  * **Versions-IDs** : `v3.5-20261108` ist H3.5, `v3.1-20260211` ist das vorherige Modell, und `v3.0-20250812` ist die leichteste Option.
  * **Eingabe-Upscaling** : `upscale` vergrößert die Eingabe vor der Modellierung. Es gibt dies nur bei H3.5, und der echte Gewinn zeigt sich bei Quellen unter etwa 256 px.
  * **Geometrie-Budget** : Mit `face_limit` auf -1 überlässt Tripo die Entscheidung. Bei H3.5 sind das etwa 1.9M Flächen für Standardgeometrie und etwa 4.7M für detaillierte Geometrie. Standard akzeptiert bis zu 2M Flächen und detailliert bis zu 5M.
  * **Quad-Ausgabe** : `quad` fordert ein Quad-Mesh an, das Tripo auf 150,000 Flächen begrenzt.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/tripo/tripo-3-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/tripo/tripo-3-5)

[Modellgenerierung](https://docs.comfy.org/de/tutorials/partner-nodes/rodin/model-generation)[Tripo P2](https://docs.comfy.org/de/tutorials/partner-nodes/tripo/tripo-p2)
