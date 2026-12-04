---
url: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/image-enhance-wonder-3-5/
title: Topaz Image Enhance Wonder 3.5: KI-Bildverbesserung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.197625+00:00
---

# Topaz Image Enhance Wonder 3.5: KI-Bildverbesserung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/image-enhance-wonder-3-5/

## Auf dieser Seite

Nach oben

  * Was Topaz Image Enhance Wonder 3.5 gut kann
  * Beispielausgaben
  * Topaz Image Enhance Wonder 3.5
    * Workflow-Übersicht
    * Schritte zum Ausführen
  * Loslegen



Topaz

# Topaz Image Enhance Wonder 3.5: KI-Bildverbesserung

Seite kopierenSeite kopieren

Bilder mit Topaz Image Enhance Wonder 3.5 in ComfyUI hochskalieren und verbessern: generative Detailwiederherstellung, Rauschunterdrückung und Textschärfung

Seite kopierenSeite kopieren

Topaz Image Enhance Wonder 3.5 ist ein generatives Verbesserungsmodell, das in ComfyUI über die Topaz Partner-Nodes verfügbar ist. Es ergänzt feine Details, reduziert Rauschen und schärft Text und strukturierte Grafiken, mit niedriger, mittlerer und hoher Verbesserungsstärke. Es behält das Seitenverhältnis der Eingabe bei und unterstützt Upscale-Faktoren von 1x bis 6x.

## Was Topaz Image Enhance Wonder 3.5 gut kann

  * **Generative Detailwiederherstellung** : Fügt dem Quellbild feine Details hinzu
  * **Rauschunterdrückung** : Entfernt Rauschen während der Verbesserung
  * **Schärfung von Text und Grafiken** : Schärft Text und strukturierte Grafiken
  * **Einstellbare Stärke** : Wählen Sie eine niedrige, mittlere oder hohe Verbesserungsstärke
  * **Flexible Ausgabe** : Behält das Seitenverhältnis der Eingabe bei und unterstützt Upscale-Faktoren von 1x bis 6x

Wonder 4 hat einen eigenen Workflow und eigene Einstellungen. Weitere Informationen finden Sie unter [Topaz Image Enhance Wonder 4](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/image-enhance-wonder-4).

## Beispielausgaben

Bildverbesserung mit hinzugefügten feinen Details und reduziertem Rauschen: ![Ausgabe von Topaz Image Enhance Wonder 3.5](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_topaz_image_enhance_wonder3_5.png)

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

## Topaz Image Enhance Wonder 3.5

Verbessern und upscalen Sie ein einzelnes Bild mit dem generativen Modell von Wonder 3.5: Es ergänzt feine Details, reduziert Rauschen und schärft Text und strukturierte Grafiken. Der Workflow nimmt 1 Eingabebild entgegen und erzeugt 1 verbesserte Ausgabe zusammen mit einem direkten Vergleich nebeneinander. ![Vorschau des Workflows Topaz Image Enhance Wonder 3.5](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_image_enhance_wonder3_5-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Image Upscale: Topaz Wonder 3.5“ suchen

![Ausgabe von Topaz Image Enhance Wonder 3.5](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_topaz_image_enhance_wonder3_5.png)

### Workflow-Übersicht

Dieser Workflow verwendet vier Nodes:

  * **LoadImage** : stellt das Quellbild bereit
  * **TopazImageEnhanceV2** : der zentrale Node, konfiguriert mit dem Verbesserungsmodell `Wonder 3.5`
  * **SaveImageAdvanced** : speichert die verbesserte Ausgabe als PNG
  * **ImageCompare** : zeigt das verbesserte Ergebnis zum Vergleich neben dem Original



### Schritte zum Ausführen

  1. **Bild laden** : Laden Sie Ihr Eingabebild im **LoadImage** -Node hoch oder wählen Sie es dort aus
  2. **Modell auswählen** : Behalten Sie `Wonder 3.5` im **TopazImageEnhanceV2** -Node bei
  3. **Verbesserungsstärke wählen** : `low`, `medium` oder `high`
  4. **Ausgabegröße festlegen** : Geben Sie im erweiterten Feld `output_width` oder `output_height` eine Pixelgröße zwischen dem 1- und 6-Fachen der Eingabe ein (belassen Sie beide bei 0 für die Originalgröße)
  5. **Warteschlange starten** : Drücken Sie `Ctrl+Enter`, um zu generieren



## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version.
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `Topaz Image Enhance Wonder 3.5`.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/topaz/image-enhance-wonder-3-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/topaz/image-enhance-wonder-3-5)

[Topaz Labs](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/overview)[Image Enhance Wonder 4](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/image-enhance-wonder-4)
