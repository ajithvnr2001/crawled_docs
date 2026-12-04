---
url: https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image/
title: Grok Imagine Image in ComfyUI: KI-Bildgenerierung und -bearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.477949+00:00
---

# Grok Imagine Image in ComfyUI: KI-Bildgenerierung und -bearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image/

## Auf dieser Seite

Nach oben

  * Was Grok Imagine Image gut kann
  * Beispielausgaben
  * Grok: Text zu Bild
    * Workflow-Übersicht
    * Schritte zum Ausführen
  * Grok: Bildbearbeitung
    * Workflow-Übersicht
    * Schritte zum Ausführen



Grok

# Grok Imagine Image in ComfyUI: KI-Bildgenerierung und -bearbeitung

Seite kopierenSeite kopieren

Bilder mit dem Grok Imagine Image-Modell in ComfyUI generieren und bearbeiten: Text zu Bild und Bearbeitung per natürlicher Sprache

Seite kopierenSeite kopieren

Grok Image ist xAIs Bildgenerierungsmodell und in ComfyUI über die Grok Partner-Nodes verfügbar. Es erzeugt Bilder aus Text-Prompts und bearbeitet hochgeladene Bilder mit Anweisungen in natürlicher Sprache. Dabei werden 13 Seitenverhältnisse sowie eine Ausgabe in 1K oder 2K unterstützt.

## Was Grok Imagine Image gut kann

  * **Text zu Bild** : erzeugt einzelne Bilder aus einem Text-Prompt, der Szene und Stil beschreibt
  * **Bildbearbeitung in natürlicher Sprache** : bearbeitet ein hochgeladenes Bild anhand Ihres Prompts und behält dabei die ursprüngliche Komposition bei, während Szene, Beleuchtung oder Stil geändert werden
  * **Flexible Seitenverhältnisse** : unterstützt 13 Seitenverhältnisse, darunter `1:1`, `16:9` und `9:16`
  * **Auflösungsoptionen** : gibt Bilder in 1K oder 2K aus



## Beispielausgaben

Text zu Bild aus einem einzigen Prompt: ![Grok-Ausgabe für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_text_to_image.png) Bildbearbeitung mit Anweisungen in natürlicher Sprache, wobei die ursprüngliche Komposition erhalten bleibt: ![Grok-Ausgabe für Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_image_edit.png)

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

## Grok: Text zu Bild

Generieren Sie Bilder aus einem Text-Prompt mit dem Standardmodell `grok-imagine-image`. Dieser Workflow ist der schnellste Weg, einzelne Bilder in ComfyUI mit Grok zu erstellen, und unterstützt 13 Seitenverhältnisse sowie Ausgaben in 1K oder 2K. ![Vorschau des Grok-Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_grok_text_to_image-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Grok: Text to Image“ suchen

![Ausgabe von Grok Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_text_to_image.png)

### Workflow-Übersicht

Dieser Workflow verwendet zwei Nodes:

  * **GrokImageNode** : der zentrale Node, konfiguriert mit dem Modell `grok-imagine-image`
  * **SaveImage** : speichert das generierte Bild



### Schritte zum Ausführen

  1. **Prompt eingeben** : Beschreiben Sie Szene und Stil im **GrokImageNode**
  2. **Seitenverhältnis wählen** : Wählen Sie aus Seitenverhältnissen wie `1:1`, `16:9`, `9:16` und weiteren
  3. **Auflösung festlegen** : `1K` oder `2K`
  4. **Warteschlange anklicken** : Drücken Sie `Ctrl+Enter`, um zu generieren



## Grok: Bildbearbeitung

Bearbeiten Sie ein hochgeladenes Bild mit Anweisungen in natürlicher Sprache. Dieser Workflow behält die ursprüngliche Komposition bei und ändert Szene, Beleuchtung oder Stil basierend auf Ihrem Prompt. ![Vorschau des Grok-Bildbearbeitungs-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_grok_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Grok: Image Edit“ suchen

![Ausgabe der Grok-Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_grok_image_edit.png)

### Workflow-Übersicht

Dieser Workflow verwendet drei Nodes:

  * **LoadImage** : stellt das Quellbild für die Bearbeitung bereit
  * **GrokImageEditNode** : der zentrale Node, konfiguriert mit dem Modell `grok-imagine-image`
  * **SaveImage** : speichert das bearbeitete Bild



### Schritte zum Ausführen

  1. **Bild laden** : verbinden Sie Ihr Bild mit dem **LoadImage** -Node
  2. **Bearbeitung beschreiben** : teilen Sie dem Modell im Prompt des **GrokImageEditNode** mit, was geändert werden soll
  3. **Queue anklicken** : drücken Sie `Ctrl+Enter`, um zu generieren



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/grok/grok-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/grok/grok-image)

[Übersicht](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-overview)[Grok Image 2 0](https://docs.comfy.org/de/tutorials/partner-nodes/grok/grok-image-2-0)
