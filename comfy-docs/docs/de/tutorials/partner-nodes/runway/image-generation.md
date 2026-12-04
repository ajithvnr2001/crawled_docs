---
url: https://docs.comfy.org/de/tutorials/partner-nodes/runway/image-generation/
title: Runway-Bildgenerierung in ComfyUI: Text zu Bild und Referenzbilder - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:51.402754+00:00
---

# Runway-Bildgenerierung in ComfyUI: Text zu Bild und Referenzbilder - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/runway/image-generation/

## Auf dieser Seite

Nach oben

  * Wofür sich die Bildgenerierung mit Runway eignet
  * Runway Text zu Bild Workflow
    * 1\. Workflow-Datei herunterladen
    * 2\. Workflow-Ausführung Schritt für Schritt abschließen
  * Workflow für Runway Image Reference-to-Image
    * 1\. Workflow und Eingabebild herunterladen
    * 2\. Workflow-Ausführung Schritt für Schritt abschließen



Runway

# Runway-Bildgenerierung in ComfyUI: Text zu Bild und Referenzbilder

Seite kopierenSeite kopieren

Runway-Partner-Nodes in ComfyUI für Bilder aus Text-Prompt oder Referenzbild, mit einstellbarem Seitenverhältnis.

Seite kopierenSeite kopieren

Runway ist ein Unternehmen mit Fokus auf generative KI und bietet leistungsstarke Bildgenerierungsfunktionen. Die Modelle unterstützen Funktionen wie Stilübertragung, Bildbereichserweiterung und Detailkontrolle. ComfyUI hat die Runway-API integriert, sodass Sie die zugehörigen Nodes direkt in ComfyUI für die Bildgenerierung verwenden können.

## Wofür sich die Bildgenerierung mit Runway eignet

  * **Text-zu-Bild-Generierung** : Erzeugt Bilder aus einem Text-Prompt mit dem Node `Runway Text to Image`, mit anpassbaren Seitenverhältnissen für die Ausgabe
  * **Referenz-zu-Bild-Generierung** : Erzeugt Bilder, gesteuert durch ein Referenzbild als Eingabe und einen Text-Prompt
  * **Stilübertragung, Bild-Erweiterung und Detailsteuerung** : Die Modelle von Runway unterstützen diese Funktionen für die Bildgenerierung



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

## Runway Text zu Bild Workflow

### 1\. Workflow-Datei herunterladen

Das folgende Bild enthält Workflow-Informationen in seinen `metadata`. Bitte laden Sie es herunter und ziehen Sie es in ComfyUI, um den entsprechenden Workflow zu laden. ![ComfyUI Runway Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/runway/image/text_to_image.png)

### 2\. Workflow-Ausführung Schritt für Schritt abschließen

![ComfyUI Runway Text zu Bild Schritt-für-Schritt-Anleitung](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/runway/runway_text_to_image_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=66f4bf5de975a5f0302d930e352605ff) Sie können die Zahlen im Bild verwenden, um die grundlegende Text-zu-Bild-Ausführung abzuschließen:

  1. Geben Sie im Node `Runway Text to Image` Ihren Prompt in das Feld `prompt` ein.
  2. (Optional) Passen Sie die Einstellung `ratio` an, um unterschiedliche Seitenverhältnisse für die Ausgabe festzulegen.
  3. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Bildgenerierung auszuführen.
  4. Nachdem die API die Ergebnisse zurückgegeben hat, können Sie das generierte Bild im Node `Save Image` ansehen (Rechtsklick zum Speichern). Das entsprechende Bild wird außerdem im Verzeichnis `ComfyUI/output/` gespeichert.



## Workflow für Runway Image Reference-to-Image

### 1\. Workflow und Eingabebild herunterladen

Das folgende Bild enthält die Workflow-Informationen in seinen `metadata`. Laden Sie es herunter und ziehen Sie es in ComfyUI, um den entsprechenden Workflow zu laden. ![ComfyUI Runway Image Reference to Image: Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/runway/image/reference_to_image/runway_reference_to_image.png) Laden Sie das folgende Bild als Eingabe herunter ![ComfyUI Runway Image Reference to Image: Eingabe](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/runway/image/reference_to_image/input.png)

### 2\. Workflow-Ausführung Schritt für Schritt abschließen

![ComfyUI Runway Image Reference to Image: Schritt-für-Schritt-Anleitung](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/runway/runway_reference_to_image_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=f0ce702cc2a6a03d887072416d78c241) Anhand der Nummern im Bild können Sie die grundlegende Ausführung des Reference-to-Image-Workflows abschließen:

  1. Laden Sie im Node `Load Image` das bereitgestellte Eingabebild.
  2. Geben Sie im Node `Runway Text to Image` Ihren Prompt in das Feld `prompt` ein und passen Sie die Abmessungen an.
  3. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Bildgenerierung auszuführen.
  4. Nachdem die API die Ergebnisse zurückgegeben hat, können Sie das generierte Bild im Node `Save Image` ansehen (Rechtsklick zum Speichern). Das entsprechende Bild wird außerdem im Verzeichnis `ComfyUI/output/` gespeichert.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/runway/image-generation.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/runway/image-generation)

[Reve Image](https://docs.comfy.org/de/tutorials/partner-nodes/reve/reve-image)[HY4](https://docs.comfy.org/de/tutorials/partner-nodes/tencent/hy-4)
