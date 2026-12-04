---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedream-5-flash/
title: ByteDance Seedream 5.0 Flash: schnelle Bildgenerierung in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:44.611428+00:00
---

# ByteDance Seedream 5.0 Flash: schnelle Bildgenerierung in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedream-5-flash/

## Auf dieser Seite

Nach oben

  * Wofür Seedream 5.0 Flash geeignet ist
  * Beispielausgaben
  * Seedream 5.0 Flash Text-zu-Bild-Workflow
  * Seedream 5.0 Flash Workflow zur Bildbearbeitung
  * Loslegen



ByteDance

# ByteDance Seedream 5.0 Flash: schnelle Bildgenerierung in ComfyUI

Seite kopierenSeite kopieren

Bilder bis 2K mit Seedream 5.0 Flash in ComfyUI generieren und bearbeiten: die Flatrate-Stufe der ByteDance-Seedream-5.0-Bildfamilie

Seite kopierenSeite kopieren

Seedream 5.0 Flash ist die schnelle Stufe aus ByteDances Seedream-5.0-Bildfamilie, neben Seedream 5.0 Pro und Seedream 5.0 Lite. Das Modell generiert ein Bild aus einem Text-Prompt und bearbeitet ein vorhandenes Bild mit einer einzigen Anweisung im selben Node. Die Abrechnung erfolgt mit einem Pauschalpreis pro generiertem Bild, und zwar in jeder unterstützten Auflösung. Ein Lauf liefert ein Bild zwischen 1K und 2K. In jeder Stufe (1K, 1.5K und 2K) stehen acht Seitenverhältnisse zur Verfügung, dazu eine `Auto`-Voreinstellung pro Stufe, mit der das Modell das Seitenverhältnis selbst wählt. Bis zu 10 Referenzbilder lassen sich für Kompositionen mit mehreren Referenzen anhängen, etwa für ein Produktfoto, das in ein neues Layout gesetzt wird. Dasselbe Modell können Sie auch im Node für die Ebenentrennung auswählen, der ein flaches Bild in bearbeitbare transparente Ebenen zerlegt.

## Wofür Seedream 5.0 Flash geeignet ist

  * **Pauschalpreis für jede Auflösung** : Ein Preis pro generiertem Bild bei 1K, 1.5K und 2K, sodass die gewählte Auflösung die Kosten nicht verändert
  * **Generierung und Bearbeitung in einem Node** : Generieren Sie aus einem Prompt, oder hängen Sie ein Referenzbild an und beschreiben Sie die Änderung in einem Satz
  * **Eingabe mit mehreren Referenzen** : Akzeptiert bis zu 10 Referenzbilder, genug, um mehrere Motive, Produkte oder Stile in einer Komposition zu kombinieren
  * **Textdarstellung** : Verarbeitet Bildunterschriften, Beschriftungen und Layouttext im generierten Bild
  * **Ein Bild pro Ausführung** : Jede Ausführung liefert ein Bild. Die bei anderen Seedream-Modellen verfügbaren Optionen für Batch- und sequenzielle Generierung werden für dieses Modell nicht angeboten
  * **Ebenentrennung** : Als Modell im Node Layer Separation auswählbar, um ein flaches Bild in einen editierbaren Ebenenstapel zu verwandeln



## Beispielausgaben

Text zu Bild: Es wird ein Bild in der ausgewählten Größen-Voreinstellung erzeugt: ![Seedream 5.0 Flash Beispiel für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_bytedance_seedream_5_0_flash_t2i.png) Bildbearbeitung anhand eines einzelnen Referenzbilds und einer Textanweisung: ![Seedream 5.0 Flash Beispiel für Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_bytedance_seedream_5_0_flash_image_edit.png)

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

## Seedream 5.0 Flash Text-zu-Bild-Workflow

Generieren Sie ein Bild aus einem Text-Prompt. Der Workflow gibt ein einzelnes Bild in der am Node ausgewählten Größenvorgabe zurück. ![Vorschau des Seedream 5.0 Flash Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seedream_5_0_flash_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Seedream 5.0 Flash: Text to Image“ suchen

## Seedream 5.0 Flash Workflow zur Bildbearbeitung

Bearbeiten Sie ein vorhandenes Bild mit einer Textanweisung. Verbinden Sie das Quellbild mit dem Eingang `image_1` des Nodes und beschreiben Sie die gewünschte Änderung, vom Austauschen eines Hintergrunds bis zum Neuerstellen eines Produktsets rund um das Motiv in der Referenz. ![Vorschau des Seedream 5.0 Flash Workflows zur Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seedream_5_0_flash_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Seedream 5.0 Flash: Image Edit“ suchen

## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version. Die Auto-Voreinstellungen sind neuer als 0.47.0.
  2. Gehen Sie zur Vorlagenbibliothek und suchen Sie nach `Seedream 5.0 Flash`



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bytedance/seedream-5-flash.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bytedance/seedream-5-flash)

[FIBO 2.0](https://docs.comfy.org/de/tutorials/partner-nodes/bria/fibo)[Seedream 5.5](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedream-5-5)
