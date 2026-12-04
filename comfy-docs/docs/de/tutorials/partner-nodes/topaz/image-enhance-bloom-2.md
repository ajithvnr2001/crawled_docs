---
url: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/image-enhance-bloom-2/
title: Topaz Image Enhance Bloom 2 - kreatives KI-Upscaling von Bildern - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:52.148545+00:00
---

# Topaz Image Enhance Bloom 2 - kreatives KI-Upscaling von Bildern - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/topaz/image-enhance-bloom-2/

## Auf dieser Seite

Nach oben

  * Wofür Topaz Image Enhance Bloom 2 geeignet ist
  * Beispielausgaben
  * Topaz Image Enhance Bloom 2
    * Workflow-Überblick
    * Schritte zum Ausführen
  * Loslegen



Topaz

# Topaz Image Enhance Bloom 2 - kreatives KI-Upscaling von Bildern

Seite kopierenSeite kopieren

Bilder mit Topaz Image Enhance Bloom 2 in ComfyUI hochskalieren und verbessern: kreatives Upscaling mit neuen Details, Texturen und visuellen Elementen

Seite kopierenSeite kopieren

Topaz Image Enhance Bloom 2 ist ein kreatives Upscaling-Modell, das in ComfyUI über die Topaz Partner-Nodes verfügbar ist. Es fügt Ihren Bildern neue Details, Texturen und visuelle Elemente hinzu, mit einer Kreativitätssteuerung von 1 bis 9 für dezente Verfeinerung oder kühne Neuinterpretation. Es behält das Seitenverhältnis der Eingabe bei und unterstützt Upscale-Faktoren von 1x bis 6x.

## Wofür Topaz Image Enhance Bloom 2 geeignet ist

  * **Kreatives Upscaling** : Fügt Ihren Bildern neue Details, Texturen und visuelle Elemente hinzu
  * **Anpassbare Kreativität** : Ein Regler von 1 für zurückhaltende Verbesserung bis 9 für ausgeprägte Neuinterpretation
  * **Automatische Prompterstellung** : Ist der Prompt leer, erstellt das Modell automatisch einen
  * **Flexible Ausgabe** : Behält das Seitenverhältnis der Eingabe bei und unterstützt Upscaling-Faktoren von 1x bis 6x



## Beispielausgaben

Kreatives Upscaling eines KI-generierten Bildes mit zusätzlichen Details und Texturen: ![Ausgabe von Topaz Image Enhance Bloom 2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/Upscaled_topaz_bloom2.png)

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

## Topaz Image Enhance Bloom 2

Verbessern Sie KI-generierte Bilder mit dem kreativen Upscaling-Modell von Bloom 2, das neue Details, Texturen und Bildbestandteile ergänzt. Die Steuerung Creativity reicht von 1 für zurückhaltende Verbesserung bis 9 für ausgeprägte Neuinterpretation. Bleibt der Prompt leer, erstellt das Modell automatisch einen. ![Vorschau des Workflows Topaz Image Enhance Bloom 2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_image_enhance_bloom2-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Image Upscale: Topaz Bloom 2“ suchen

![Topaz Image Enhance Bloom 2: Ausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/Upscaled_topaz_bloom2.png)

### Workflow-Überblick

Dieser Workflow verwendet vier Nodes:

  * **LoadImage** : stellt das Ausgangsbild bereit
  * **TopazImageEnhanceV2** : der zentrale Node, konfiguriert mit dem Verbesserungsmodell `Bloom 2`
  * **SaveImageAdvanced** : speichert die verbesserte Ausgabe als PNG
  * **ImageCompare** : zeigt das verbesserte Ergebnis neben dem Original zum Vergleich



### Schritte zum Ausführen

  1. **Bild laden** : Laden Sie Ihr Eingabebild im Node **LoadImage** hoch oder wählen Sie es dort aus
  2. **Modell auswählen** : belassen Sie `Bloom 2` im Node **TopazImageEnhanceV2**
  3. **Creativity festlegen** : von 1 für zurückhaltende Verbesserung bis 9 für ausgeprägte Neuinterpretation
  4. **Optionaler Prompt** : leer lassen, damit das Modell automatisch einen erstellt
  5. **Queue anklicken** : mit `Ctrl+Enter` generieren



## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version.
  2. Wechseln Sie zur Vorlagenbibliothek und suchen Sie nach `Topaz Image Enhance Bloom 2`.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/topaz/image-enhance-bloom-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/topaz/image-enhance-bloom-2)

[Image Enhance Wonder 4](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/image-enhance-wonder-4)[Übersicht](https://docs.comfy.org/de/tutorials/partner-nodes/video/overview)
