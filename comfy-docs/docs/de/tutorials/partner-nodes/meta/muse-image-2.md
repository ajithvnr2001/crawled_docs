---
url: https://docs.comfy.org/de/tutorials/partner-nodes/meta/muse-image-2/
title: Muse Image 2.0: KI-Bildgenerierung und -bearbeitung mit 2,5 MP in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:43.685882+00:00
---

# Muse Image 2.0: KI-Bildgenerierung und -bearbeitung mit 2,5 MP in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/meta/muse-image-2/

## Auf dieser Seite

Nach oben

  * Was Muse Image 2.0 gut kann
  * Verwenden
  * Workflows
    * Muse Image 2.0: Text zu Bild
    * Muse Image 2.0: Bildbearbeitung



Meta

# Muse Image 2.0: KI-Bildgenerierung und -bearbeitung mit 2,5 MP in ComfyUI

Seite kopierenSeite kopieren

Metas Muse Image 2.0 in ComfyUI: Text zu Bild mit ca. 2,5 MP in 13 Seitenverhältnissen plus Automatisch und Anweisungsbearbeitung mit bis zu 10 Referenzbildern.

Seite kopierenSeite kopieren

Meta Muse Image 2.0 ist die aktuelle Version des Muse Image-Modells von Meta, und ComfyUI führt es über dieselben zwei Partner-Nodes wie bisher aus: Meta Muse Image Text to Image für die Generierung und Meta Muse Image Edit für die Bearbeitung per Anweisung. Beide Nodes besitzen einen `model`-Selektor, der `muse-image-2.0` neben `muse-image-1.0` aufführt, sodass für den Versionswechsel nur ein Widget notwendig ist. Bilder werden mit etwa 2,5 Megapixeln gerendert. Die 1.0-Vorlagen sind auf der Seite [Muse Image](https://docs.comfy.org/de/tutorials/partner-nodes/meta/muse-image) dokumentiert.

## Was Muse Image 2.0 gut kann

  * **Generierung und Bearbeitung mit denselben zwei Nodes** : `Meta Muse Image Text to Image` erzeugt aus einem Prompt ein Bild, und `Meta Muse Image Edit` wandelt Referenzbilder plus eine Anweisung in ein neues Bild um
  * **Etwa 2,5 Megapixel pro Bild** : Die Ausgabegröße ergibt sich aus dem gewählten Seitenverhältnis und liegt bei etwa 2,5 Megapixeln
  * **13 Seitenverhältnisse plus`auto`**: von 2:1 bis 1:2, einschließlich 21:9 und 9:21. Beim Generieren lässt `auto` das Modell den Bildausschnitt anhand des Prompts wählen; bei einer Bearbeitung behält `auto` das Seitenverhältnis der Eingabe bei
  * **Bearbeitung mit mehreren Referenzen** : Verbinden Sie 1 bis 10 Bilder und benennen Sie sie im Prompt als `@Image1`, `@Image2` usw., nummeriert in der Reihenfolge der Verbindungen. Eine Batch-Eingabe zählt einmal pro Bild, und ein Tag ohne passende Eingabe lässt den Lauf fehlschlagen
  * **Reasoning-Stärke** : `high` plant vor dem Rendern mehr, `low` investiert weniger. Der Tooltip des Prompt-Felds weist darauf hin, dass das Modell über den Prompt nachdenkt und möglicherweise zuerst seine integrierte Web- und Bildsuche verwendet
  * **Keine Werkzeugschalter in 2.0** : Die drei erweiterten Umschalter, die 1.0 für Websuche, Bildsuche und Codeausführung bietet, sind nicht Teil der Option 2.0



## Verwenden

Beide Vorlagen sind Cloud-API-Vorlagen: Sie benötigen ein Comfy-Konto mit Credits, laden keine Modelldateien herunter und setzen ComfyUI 0.49.4 oder neuer voraus. Die [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) enthält die Preise pro Modell, und unter [Parallelitätsgrenzen](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig ausführen können.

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

### Muse Image 2.0: Text zu Bild

Generieren Sie ein Bild aus einem Text-Prompt. Der Beispiel-Prompt baut Tiefe Schicht für Schicht auf: Blumen im Vordergrund, eine Figur in der Mitte und Balkone hinter ihr, mit der Kamera knapp über der Wasserlinie. ![Eine Frau in einem wallenden, trägerlosen burgunderroten Kleid, die zwischen schwebenden weißen Lilien im türkisfarbenen Hochwasser einer verfallenden vergoldeten barocken Palasthalle steht](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_meta_muse_image_2_t2i.png)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Muse Image 2.0: Text to Image“ suchen

Die Vorlage wird mit `model` auf `muse-image-2.0` und ohne Eingabedateien ausgeliefert, sodass Sie nur den Prompt schreiben müssen. Der `seed`-Wert löst nur eine neue Anfrage aus: Die API hat keinen seed-Parameter, daher liefert derselbe Prompt bei jedem Lauf ein anderes Bild.

### Muse Image 2.0: Bildbearbeitung

Bearbeiten oder kombinieren Sie bis zu 10 Referenzbilder mit einer Anweisung; hier wird ein Studio-Porträt in geschichtete Scherenschnittkunst verwandelt, während Identität und Ausdruck der Person erhalten bleiben. **Eingabematerialien**

## Eingabebild: saffron_studio_portrait.png

Eine Nahaufnahme eines Studio-Porträts einer Frau in einem gerippten safrangelben Rollkragenpullover vor einem schieferblauen Hintergrund

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, wird das Porträt für Sie geladen; wenn Sie das heruntergeladene JSON importieren, laden Sie `saffron_studio_portrait.png` herunter und wählen Sie es im Node `LoadImage` aus. ![Dasselbe Porträt, neu aufgebaut als geschichtetes Scherenschnitt-Relief, mit einem matten korallfarbenen Hintergrund und kobaltblauen Papierblättern, die sich um die Silhouette fächern](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_meta_muse_image_2_edit.png)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Muse Image 2.0: Image Edit“ suchen

Referenzbilder werden an die Eingänge `image_1` bis `image_10` angehängt, und der Prompt spricht sie in Verbindungsreihenfolge als `@Image1`, `@Image2` und so weiter an. Legen Sie fest, was unverändert bleiben muss, bevor Sie die Änderung beschreiben, damit die Bearbeitung Gesicht, Pose und Bildausschnitt beibehält, wie Sie es möchten.

Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/meta/muse-image-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/meta/muse-image-2)

[Magnific Creative Tools](https://docs.comfy.org/de/tutorials/partner-nodes/magnific/magnific-creative-tools)[Muse Image](https://docs.comfy.org/de/tutorials/partner-nodes/meta/muse-image)
