---
url: https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2-1/
title: Nano Banana 2.1: KI-Bildgenerierung und -bearbeitung in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.131637+00:00
---

# Nano Banana 2.1: KI-Bildgenerierung und -bearbeitung in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2-1/

## Auf dieser Seite

Nach oben

  * Was Nano Banana 2.1 gut kann
  * Beispielausgaben
  * Verwenden
  * Workflows
    * Text zu Bild
    * Bildbearbeitung
  * Wichtige Einstellungen
  * Welches Modell sollten Sie wählen?
  * Loslegen



Google

# Nano Banana 2.1: KI-Bildgenerierung und -bearbeitung in ComfyUI

Seite kopierenSeite kopieren

Bilder mit Nano Banana 2.1 in ComfyUI generieren und bearbeiten: 1K bis 4K, drei Denkstufen, bis zu 14 Referenzbilder

Seite kopierenSeite kopieren

Nano Banana 2.1 (`gemini-nano-banana-2.1`) ist in ComfyUI über Partner-Nodes verfügbar. Ein Node deckt sowohl die Text-zu-Bild-Generierung als auch die Bildbearbeitung ab: Starten Sie mit einem Prompt oder verbinden Sie Referenzbilder und beschreiben Sie die gewünschte Änderung.

## Was Nano Banana 2.1 gut kann

  * **Generierung und Bearbeitung in einem Node** : Derselbe Node übernimmt Text zu Bild und Bildbearbeitung, sodass Sie ein Ergebnis iterativ verbessern können, ohne den Workflow neu aufzubauen
  * **1K-, 2K- und 4K-Ausgabe** : Wählen Sie die Auflösung, die zur Aufgabe passt, von schnellen Entwürfen bis zu großen, detaillierten Bildern
  * **Anpassbare Denkstufe** : `MINIMAL`, `MEDIUM` und `HIGH` steuern, wie viel das Modell vor dem Zeichnen nachdenkt. Nano Banana 2.1 startet bei `MEDIUM`, die beiden anderen Modelle starten bei `MINIMAL`
  * **Bis zu 14 Referenzbilder** : Verbinden Sie mehrere Bilder in einem Aufruf, um Motiv, Stil oder Layout zu steuern
  * **Modellwechsel ohne Neuverdrahtung** : Über die Modellauswahl lassen sich außerdem Nano Banana 2 und Nano Banana 2 Lite im selben Node ausführen



## Beispielausgaben

Text zu Bild mit dem Standard-Prompt des Workflows: ![Poster mit übergroßer weißer Schrift NANO BANANA 2.1 über einer gelben Banane, die von durchscheinenden Glasringen umschlossen ist, auf schwarzem Hintergrund](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_2_1_t2i.png) Bildbearbeitung aus einem Eingabebild plus der Anweisung „Ändern Sie den Hintergrund auf dunkel und beleuchten Sie dieses Porträt mit dramatischem blauem Licht von vorne und einem warmen bernsteinfarbenen Kantenlicht von hinten”:

![Profilporträt eines bärtigen Mannes mit silberner Sportsonnenbrille und silberner Kette vor einem hellgrauen Himmel](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/silver_frame_profile.png)![Dasselbe Porträt vor dunklem Hintergrund, beleuchtet von warmem bernsteinfarbenem Kantenlicht von hinten und kühlem blauem Licht von vorne](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_2_1_image_edit.png)

## Verwenden

## Per Code aufrufen

Rufen Sie es per HTTP über Comfy Router auf, mit Python-, TypeScript-, Swift- und cURL-Snippets zum Kopieren und Einfügen

Dies läuft über dasselbe Comfy-Konto und wird mit denselben Credits abgerechnet wie die Ausführung in ComfyUI weiter unten. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Preise pro Modell, unter [Parallelitätsgrenzen](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig ausführen können.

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

## Workflows

### Text zu Bild

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Nano Banana 2.1: Text to Image“ suchen

Beschreiben Sie das gewünschte Bild und führen Sie den Workflow aus. Es sind keine Eingabedateien nötig: Der Prompt ist die einzige Eingabe, `aspect_ratio` bestimmt die Form (siehe unten), und das Ergebnis wird als PNG gespeichert.

### Bildbearbeitung

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Nano Banana 2.1: Image Edit“ suchen

## Beispielbild herunterladen

Das Beispiel-Eingabebild für diesen Workflow abrufen

Laden Sie ein Bild in den `Load Image` Node und beschreiben Sie die Bearbeitung im Prompt. Der Workflow führt das Bild in die Referenz-Eingabe des Modells ein und fügt einen `Image Compare` Node hinzu, sodass Sie das Original und das Ergebnis im selben Canvas vergleichen können.

## Wichtige Einstellungen

Einstellung| Funktion  
---|---  
`aspect_ratio`| `auto` übernimmt das Seitenverhältnis des ersten Referenzbildes; ohne Referenzbild wird in der Regel ein Bild im Format 16:9 zurückgegeben. Die übrigen Werte sind feste Seitenverhältnisse: `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`, `1:4`, `4:1`, `8:1`, `1:8`  
`resolution`| Ausgabe in `1K`, `2K` oder `4K`. Höhere Auflösungen kosten mehr pro Bild  
`thinking_level`| `MINIMAL` ist am schnellsten und verursacht keine Reasoning-Kosten; `MEDIUM` und `HIGH` investieren mehr Zeit und Credits in das Reasoning des Modells, bevor es zeichnet. Nano Banana 2.1 startet mit `MEDIUM`  
`response_modalities`| `IMAGE` liefert das Bild. `IMAGE+TEXT` liefert zusätzlich den Text des Modells, der an den Ausgängen `text` und `thought_image` erscheint  
`seed`| Legen Sie einen Wert fest, damit wiederholte Läufe so identisch ausfallen, wie es das Modell zulässt  
  
`temperature` und `top_p` stellt der Node bereit, Nano Banana 2.1 sendet sie jedoch nicht. Sie greifen, wenn Sie im Modell-Dropdown auf Nano Banana 2 oder Nano Banana 2 Lite wechseln.

## Welches Modell sollten Sie wählen?

Modell| Ausgabeauflösungen| Thinking-Stufen| Ideal für  
---|---|---|---  
**Nano Banana 2.1**|  1K, 2K, 4K| MINIMAL, MEDIUM, HIGH| Bearbeitung und Generierung, wenn Layout und Details wichtig sind  
**[Nano Banana 2](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2)**|  1K, 2K, 4K| MINIMAL, HIGH| Ausgewogene Qualität und Geschwindigkeit bei größeren Größen  
**[Nano Banana 2 Lite](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-2-lite)**|  1K| MINIMAL, HIGH| Die schnellste und günstigste Option für Entwürfe und Durchläufe mit hohem Volumen  
  
## Loslegen

  1. ComfyUI auf 0.39.1 oder neuer aktualisieren: Die Workflows verwenden den Node `Nano Banana 2.1`
  2. Doppelklicken Sie auf den Canvas und suchen Sie nach „Nano Banana 2.1“, oder öffnen Sie die Vorlagenbibliothek und wählen Sie Text zu Bild oder Image Edit
  3. Geben Sie einen Prompt ein. Für die Bearbeitung laden Sie zuerst ein Bild in den Node `Load Image`
  4. Wählen Sie die Auflösung und die Thinking-Stufe, dann führen Sie den Workflow aus



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/google/nano-banana-2-1.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/google/nano-banana-2-1)

[Gemini 4 Hydrogen](https://docs.comfy.org/de/tutorials/partner-nodes/google/gemini-4-hydrogen)[Nano Banana Pro](https://docs.comfy.org/de/tutorials/partner-nodes/google/nano-banana-pro)
