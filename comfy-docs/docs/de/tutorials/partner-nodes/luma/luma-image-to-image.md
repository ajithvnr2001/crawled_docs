---
url: https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-image-to-image/
title: Luma Bild zu Bild in ComfyUI: Prompt-gesteuerte Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:48.362829+00:00
---

# Luma Bild zu Bild in ComfyUI: Prompt-gesteuerte Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-image-to-image/

## Auf dieser Seite

Nach oben

  * Wofür Luma Bild zu Bild geeignet ist
  * Beispielausgaben
  * Workflow für Luma Bild zu Bild Partner-Nodes
    * 1\. Workflow-Datei herunterladen
    * 2\. Die Schritte des Workflows ausführen
    * 3\. Ergebnisse mit unterschiedlichen Werten für image_weight



Luma

# Luma Bild zu Bild in ComfyUI: Prompt-gesteuerte Bildbearbeitung

Seite kopierenSeite kopieren

Bestehende Bilder mit dem Luma Bild zu Bild Node in ComfyUI bearbeiten: Prompt-gesteuerte Änderungen, Bildgewicht steuert die Eingabe.

Seite kopierenSeite kopieren

Der Node Luma Bild zu Bild ermöglicht es Ihnen, bestehende Bilder anhand von Text-Prompts mit der Technologie von Luma AI zu verändern und dabei bestimmte Merkmale und Strukturen des Originalbilds zu erhalten.

## Wofür Luma Bild zu Bild geeignet ist

  * **Prompt-gesteuerte Bildbearbeitung** : Verändert bestehende Bilder anhand von Text-Prompts und bewahrt dabei bestimmte Merkmale und Strukturen des Originals
  * **Objekte und Formen ändern** : Der Node eignet sich gut für das Ändern von Objekten und Formen, ist aber für Farbänderungen möglicherweise nicht ideal
  * **Anpassbarer Einfluss der Eingabe** : Der Parameter `image_weight` steuert, wie stark das Eingabebild das Ergebnis prägt. Niedrigere Werte bleiben näher am Original



## Beispielausgaben

Ergebnisse mit unterschiedlichen Werten für `image_weight`, die zeigen, wie stark das Eingabebild die generierte Ausgabe beeinflusst: ![Gewichtsvergleich](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/i2i_image_weight.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=d6fc32e5bdbf4f1368f73cfac583643d)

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

## Workflow für Luma Bild zu Bild Partner-Nodes

Diese Funktion eignet sich gut für das Ändern von Objekten und Formen. Für Farbänderungen ist sie jedoch möglicherweise nicht ideal. Wir empfehlen niedrigere Gewichtswerte, etwa 0.0 bis 0.1.

### 1\. Workflow-Datei herunterladen

Laden Sie das folgende Bild herunter und ziehen Sie es in ComfyUI, um den Workflow zu laden (die Workflow-Informationen sind in den Metadaten des Bilds enthalten): ![Luma Bild zu Bild Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/luma/i2i/luma_i2i.png) Laden Sie dieses Bild herunter, um es als Eingabe zu verwenden: ![Eingabebild für den Luma Bild zu Bild Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/luma/i2i/input.png)

### 2\. Die Schritte des Workflows ausführen

![Schritte des Luma Bild zu Bild Workflows](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/luma_i2i_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=0169a042868519a3cd76ef832fdc714a) Folgen Sie diesen nummerierten Schritten:

  1. Klicken Sie auf **Upload** im Node `Load Image`, um Ihr Eingabebild hochzuladen
  2. (Optional) Ändern Sie die Prompts des Workflows
  3. (Optional) Passen Sie `image_weight` an, um den Einfluss des Eingabebilds zu verändern (niedrigere Werte bleiben näher am Original)
  4. Klicken Sie auf `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren
  5. Nachdem die API Ergebnisse zurückgegeben hat, sehen Sie das generierte Bild im Node `Save Image` an. Die Bilder werden im Verzeichnis `ComfyUI/output/` gespeichert



### 3\. Ergebnisse mit unterschiedlichen Werten für `image_weight`

![Gewichtsvergleich](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/i2i_image_weight.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=d6fc32e5bdbf4f1368f73cfac583643d)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/luma/luma-image-to-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/luma/luma-image-to-image)

[Luma Text To Image](https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-text-to-image)[Magnific AI](https://docs.comfy.org/de/tutorials/partner-nodes/magnific/overview)
