---
url: https://docs.comfy.org/de/tutorials/partner-nodes/meta/muse-image/
title: Meta Muse Image in ComfyUI: Text zu Bild und Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:49.074956+00:00
---

# Meta Muse Image in ComfyUI: Text zu Bild und Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/meta/muse-image/

## Auf dieser Seite

Nach oben

  * Was Meta Muse Image besonders gut kann
  * Beispielausgaben
  * Meta Muse Image Workflow für Text zu Bild
  * Meta Muse Bildbearbeitung Workflow
    * Eingabedateien
  * Loslegen
    * Tipps zum Prompting
  * Preise



Meta

# Meta Muse Image in ComfyUI: Text zu Bild und Bildbearbeitung

Seite kopierenSeite kopieren

Meta Muse Image 1.0 in ComfyUI: Text zu Bild mit integrierter Websuche und Bearbeitung per Anweisung mit bis zu 10 Referenzbildern.

Seite kopierenSeite kopieren

Meta Muse Image 1.0 ist das erste Bildgenerierungsmodell von Meta Superintelligence Labs und wurde am 7. Juli 2026 angekündigt. Es erzeugt Bilder mit etwa 2,5 Megapixeln und zeichnet sich durch seinen agentischen Ansatz aus: VOR dem Rendern kann das Modell im Web nach Fakten suchen, nach Referenzbildern suchen und sogar Code ausführen, um Mengen, Layouts, Diagramme und Schaubilder präzise zu erhalten. ComfyUI stellt Muse Image über zwei Partner-Nodes bereit: Meta Muse Image Text zu Bild für die Generierung und Meta Muse Bildbearbeitung für anweisungsbasierte Bearbeitung und Kombination.

## Was Meta Muse Image besonders gut kann

  * **Agentisches Rendering** : Das Modell plant, bevor es zeichnet, und nutzt die integrierte Websuche, Bildsuche und Codeausführung (alle drei Schalter sind in den erweiterten Optionen des Nodes standardmäßig aktiviert)
  * **Präzise Mengen und Layouts** : Textlastige Poster, Diagramme, Schaubilder und Layouts profitieren vom Pfad zur Codeausführung; wenn Sie ihn deaktivieren, wird auf eine Näherung zurückgegriffen
  * **Bearbeitung mit mehreren Referenzen** : Der `Edit`-Node akzeptiert 1 bis 10 Referenzbilder. Verweisen Sie im Prompt mit `@Image1`, `@Image2` usw. auf sie; die Nummerierung folgt der Reihenfolge der Eingaben
  * **Flexible Bildformate** : 14 Seitenverhältnisse von 1:1 bis 21:9 und 9:21 sowie `auto`, wodurch das Modell anhand des Prompts wählen kann (Generierung) oder das Seitenverhältnis der Eingabe beibehalten wird (Bearbeitung)
  * **Reasoning-Steuerung** : Wählen Sie `high` oder `low` für die Reasoning-Stärke, je nachdem, wie viel Planung das Bild erfordert



## Beispielausgaben

Text zu Bild aus einem einzelnen Prompt: ![Muse Image Ausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/muse_image_1.0.png)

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

## Meta Muse Image Workflow für Text zu Bild

Generieren Sie ein Bild aus einer Textbeschreibung mit dem Modell Muse Image 1.0 von Meta. Es wird ein Text-Prompt akzeptiert und ein Bild ausgegeben. ![Vorschau des Meta Muse Image Workflows für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_image_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Muse Image 1.0: Text to Image“ suchen

![Ausgabe von Muse Image Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/muse_image_1.0.png)

## Meta Muse Bildbearbeitung Workflow

Bis zu 10 Referenzbilder bearbeiten oder kombinieren, gesteuert durch einen Text-Prompt. Referenzbilder werden mit den Eingängen `image_1` bis `image_10` verbunden, und der Prompt adressiert jedes davon als `@Image1`, `@Image2` und so weiter, nummeriert in der Reihenfolge der Eingänge. Ein gebündelter Eingang zählt einmal pro Bild. ![Vorschau des Workflows Meta Muse Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meta_muse_image_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Muse Image 1.0: Image Edit“ suchen

### Eingabedateien

## Walfigur

deep_blue_whale_swim_scene.png

## Modernes Haus

desert_red_modern_house.png

Der Beispiel-Workflow kombiniert die beiden Eingaben mit dem Prompt: „Use the whale figure from @image1 and make it roam across the sky above the picture in @image2“. ![Ausgabe von Muse Image Edit](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_meta_muse_image_image_edit.png)

## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `Muse Image`



### Tipps zum Prompting

  * Geben Sie explizit an, was korrekt bleiben muss: Muse Image folgt Anweisungen sehr genau, nennen Sie daher Mengen, Positionen und Beschriftungen direkt im Prompt
  * Bei Postern und Diagrammen sollten Sie den Schalter für die Codeausführung (erweiterte Optionen) eingeschaltet lassen, damit Mengen und Ausrichtung berechnet statt angenähert werden
  * Benennen Sie im Edit-Workflow jede Referenz, die Sie verbinden. Ein `@Image`-Tag ohne verbundene Eingabe lässt die Ausführung fehlschlagen
  * Verwenden Sie das Seitenverhältnis `auto`, wenn das Modell den Bildausschnitt anhand des Prompts festlegen soll; verwenden Sie ein festes Seitenverhältnis für konsistente Serienausgaben



## Preise

Node| Credits  
---|---  
Meta Muse Image Text to Image| 3.017 / Bild  
Meta Muse Image Edit| 3.017 / Bild  
  
War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/meta/muse-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/meta/muse-image)

[Magnific Creative Tools](https://docs.comfy.org/de/tutorials/partner-nodes/magnific/magnific-creative-tools)[MiniMax H3 Image](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3-image)
