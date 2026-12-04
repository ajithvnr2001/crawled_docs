---
url: https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-3-image/
title: FLUX 3 Image in ComfyUI: Text zu Bild und Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:43.152878+00:00
---

# FLUX 3 Image in ComfyUI: Text zu Bild und Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-3-image/

## Auf dieser Seite

Nach oben

  * Was FLUX 3 Image gut kann
  * Verwenden
  * FLUX 3 Image Text-zu-Bild-Workflow
    * Schritte für Text zu Bild
  * Workflow zur Bildbearbeitung mit FLUX 3 Image
    * Schritte zur Bildbearbeitung
  * FLUX 3 Image: Workflow zum Bearbeiten mit Begrenzungsrahmen
    * Schritte zum Bearbeiten mit Begrenzungsrahmen
  * Loslegen



Black Forest Labs

# FLUX 3 Image in ComfyUI: Text zu Bild und Bildbearbeitung

Seite kopierenSeite kopieren

FLUX 3 Image in ComfyUI: Text zu Bild, Bearbeitung mit mehreren Referenzen und Layout-Steuerung per Rechteck, bis 4K mit Websuche.

Seite kopierenSeite kopieren

FLUX 3 ist das multimodale Grundlagenmodell von Black Forest Labs, angekündigt am 23. Juli 2026 und im Early Access verfügbar. Es lernt aus Bildern, Video und Audio in einer einzigen Architektur, die auf Self-Flow basiert, ihrem Ansatz, multimodale Generierung und Verständnis in einem Modell zu vereinen. FLUX 3 Image ist der Teil davon, der Standbilder generiert und bearbeitet. Funktionen und Grenzen können sich während der Early-Access-Phase noch ändern. FLUX 3 Image verwandelt einen Text-Prompt in ein Bild oder bearbeitet und kombiniert bis zu 10 Referenzbilder. Sie verweisen im Prompt mit `image 1`, `image 2` und so weiter auf die Referenzen; das Modell interpretiert und erweitert den Prompt, bevor es generiert. Grounding per Web- und Bildsuche ist standardmäßig aktiv, sodass es die von Ihnen genannten Motive nachschlagen kann. Es liefert ein einzelnes Bild in einem von sechzehn Seitenverhältnissen und in einer von fünf Auflösungsstufen, von 0.75K (etwa 0.6 Megapixel) bis 4K (etwa 16.8 Megapixel). In ComfyUI läuft FLUX 3 Image über den Partner-Node **FLUX 3 Image** und wird in Credits pro generiertem Bild abgerechnet, abhängig von der Auflösung. Drei Vorlagen decken Text zu Bild, Bearbeitung mit mehreren Referenzen und Layout-Steuerung per Rechteck ab.

## Was FLUX 3 Image gut kann

  * **Text zu Bild** : erzeugt ein Bild aus einem Prompt, den das Modell zuerst interpretiert und erweitert
  * **Bearbeitung mit mehreren Referenzen** : bearbeitet oder kombiniert bis zu 10 Referenzbilder, die im Prompt als `image 1` bis `image 10` adressiert werden
  * **Layoutsteuerung mit Begrenzungsrahmen** : platziert Objekte und Text mit den Rechtecken aus dem Node Create Bounding Boxes genau dort, wo Sie sie haben möchten
  * **Grounding über die Suche** : Web- und Bildersuche sind standardmäßig aktiviert, sodass das Modell benannte Motive recherchieren kann, bevor es zeichnet
  * **Flexible Ausgabe** : sechzehn Seitenverhältnisse und fünf Auflösungsstufen, von 0.75K bis 4K
  * **Typografie und Layout** : eignet sich für Poster, Überschriften, Bildunterschriften und layoutorientierte Designarbeit



## Verwenden

## Aus Code aufrufen

Über HTTP durch Comfy Router aufrufen, mit Python-, TypeScript-, Swift- und cURL-Snippets zum Kopieren und Einfügen

Dies läuft auf demselben Comfy-Konto und wird mit denselben Credits abgerechnet wie die Ausführung in ComfyUI weiter unten. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Preise pro Auflösung, und unter [Gleichzeitige Anfragen](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig ausführen können.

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

## FLUX 3 Image Text-zu-Bild-Workflow

Generieren Sie ein Bild aus einem Text-Prompt. FLUX 3 Image interpretiert und erweitert den Prompt und rendert ihn anschließend in der von Ihnen gewählten Auflösung. Es sind keine Eingabedateien erforderlich. ![FLUX 3 Image Text-zu-Bild-Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „FLUX 3 Image: Text to Image“ suchen

### Schritte für Text zu Bild

  1. Geben Sie einen Prompt im Node **FLUX 3 Image** ein
  2. Legen Sie `resolution` (0.75K bis 4K) und bei Bedarf ein von `auto` abweichendes `aspect_ratio` fest
  3. Lassen Sie `grounding` aktiviert, damit das Modell das Web und Bilder nach den von Ihnen genannten Motiven durchsuchen kann
  4. Klicken Sie auf **Queue** , um das Bild zu generieren



## Workflow zur Bildbearbeitung mit FLUX 3 Image

Bearbeiten Sie ein Bild oder kombinieren Sie mehrere Bilder anhand einer Textanweisung. Verbinden Sie bis zu 10 Referenzbilder und benennen Sie sie im Prompt als `image 1`, `image 2` und so weiter. ![FLUX 3 Image Edit Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „FLUX 3 Image: Image Edit“

### Schritte zur Bildbearbeitung

  1. Laden Sie Ihre Referenzbilder in den Node **Load Image** hoch und fügen Sie über die Autogrow-Slots bis zu 10 weitere hinzu
  2. Beschreiben Sie die Bearbeitung im Node **FLUX 3 Image** und benennen Sie jede Referenz als `image 1`, `image 2` und so weiter
  3. Legen Sie `resolution` und `aspect_ratio` für die Ausgabe fest
  4. Klicken Sie auf **Queue** , um das bearbeitete Bild zu generieren



## FLUX 3 Image: Workflow zum Bearbeiten mit Begrenzungsrahmen

Platzieren Sie Objekte und Text an exakten Positionen, indem Sie Rechtecke aus dem Node **Create Bounding Boxes** in den Node **FLUX 3 Image** einspeisen. Die Rechtecke beziehen sich auf den Canvas, stellen Sie die Ausgabe daher auf dasselbe Seitenverhältnis ein. Jedes Rechteck trägt eine eigene Beschreibung, die dem Prompt hinzugefügt wird. ![FLUX 3 Image: Workflow zum Bearbeiten mit Begrenzungsrahmen](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_image_bboxes-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „FLUX 3 Image: Bounding Box Edit“

### Schritte zum Bearbeiten mit Begrenzungsrahmen

  1. Laden Sie das Bild in den Node **Load Image** hoch
  2. Zeichnen Sie Rechtecke mit **Create Bounding Boxes** und geben Sie jedem eine Beschreibung
  3. Schreiben Sie die übergeordnete Anweisung in den Node **FLUX 3 Image**
  4. Setzen Sie `aspect_ratio` auf das Seitenverhältnis des Canvas, auf dem die Rechtecke gezeichnet wurden
  5. Klicken Sie auf **Queue** , um das Bild zu generieren



## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version (0.38.2 oder neuer)
  2. Öffnen Sie die Vorlagen-Bibliothek und suchen Sie nach `FLUX 3 Image`



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/black-forest-labs/flux-3-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/black-forest-labs/flux-3-image)

[FLUX 3.1 Image](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-3-1-image)[FLUX 1 1 Pro Ultra Image](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-1-1-pro-ultra-image)
