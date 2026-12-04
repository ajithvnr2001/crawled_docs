---
url: https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-text-to-image/
title: Luma Text zu Bild in ComfyUI: Stil- und Charakterreferenzen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:48.530342+00:00
---

# Luma Text zu Bild in ComfyUI: Stil- und Charakterreferenzen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-text-to-image/

## Auf dieser Seite

Nach oben

  * Was Luma Text to Image besonders gut kann
  * Beispielausgaben
  * Workflow für Luma Text to Image Partner-Nodes
    * 1\. Workflow-Dateien herunterladen
    * 2\. Schritte zum Ausführen des Workflows befolgen
    * 3\. Zusätzliche Hinweise



Luma

# Luma Text zu Bild in ComfyUI: Stil- und Charakterreferenzen

Seite kopierenSeite kopieren

Mit dem Luma Text to Image Node in ComfyUI Bilder aus Text erzeugen: Stilbilder, Stilgewichtung und bis zu vier Referenz- oder Charakterbilder.

Seite kopierenSeite kopieren

Der Node `Luma Text to Image` ermöglicht es Ihnen, hochwertige Bilder aus Text-Prompts mit der fortschrittlichen Technologie von Luma AI zu generieren. Er ist in der Lage, fotorealistische Inhalte und Bilder im künstlerischen Stil zu erstellen.

## Was Luma Text to Image besonders gut kann

  * **Hochwertige Text-zu-Bild-Generierung** : Erzeugt fotorealistische Inhalte und Bilder im künstlerischen Stil aus Text-Prompts
  * **Stilreferenzen** : Eine `style_image`-Eingabe steuert die Optik des Ergebnisses, wobei `style_image_weight` den Einfluss des Stilreferenzbilds festlegt
  * **Bild- und Charakterreferenzen** : Die `image_luma_ref`-Eingabe unterstützt referenzgesteuerte Generierung, wobei bis zu 4 Referenzbilder und Charakterreferenzen gleichzeitig verwendet werden können



## Beispielausgaben

Stilgesteuerte Generierung mit unterschiedlichen Werten für `style_image_weight`, die den Einfluss des Stilreferenzbilds zeigt: ![Vergleich der Stilbild-Gewichtung](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/t2i_style_image_weight.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=7f47d2d3a6acdde87df046460afa393f)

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

## Workflow für Luma Text to Image Partner-Nodes

Wenn der Node `Luma Text to Image` ohne Bildeingänge verwendet wird, fungiert er als Text-zu-Bild-Workflow. In dieser Anleitung haben wir Beispiele mit `style_image` und `image_luma_ref` erstellt, um die hervorragenden Bildverarbeitungsfähigkeiten von Luma AI zu zeigen.

### 1\. Workflow-Dateien herunterladen

Die Workflow-Informationen sind in den Metadaten des folgenden Bildes enthalten. Laden Sie es herunter und ziehen Sie es in ComfyUI, um den Workflow zu laden. ![Luma Text zu Bild Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/luma/t2i/luma_t2i.png) Bitte laden Sie diese Bilder als Eingabe herunter: ![Eingabebild: Referenz](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/luma/t2i/input_ref.png) ![Eingabebild: Stil](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/luma/t2i/input_style.png)

### 2\. Schritte zum Ausführen des Workflows befolgen

![Schritte im Workflow für Luma Text zu Bild](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/luma_t2i_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=e3122c711034e8270d086ae8c139cb64) Befolgen Sie die nummerierten Schritte im Bild, um den Basis-Workflow abzuschließen:

  1. Laden Sie das Referenzbild im Node `Load image` hoch
  2. Laden Sie das Stil-Referenzbild im Node `Load image (renamed to styleref)` hoch
  3. (Optional) Ändern Sie die Prompts im Node `Luma Text to Image`
  4. (Optional) Passen Sie `style_image_weight` an, um den Einfluss des Stil-Referenzbildes zu steuern
  5. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren
  6. Nachdem die API Ergebnisse zurückgegeben hat, sehen Sie sich das generierte Bild im Node `Save Image` an. Die Bilder werden im Verzeichnis `ComfyUI/output/` gespeichert

![Vergleich der Gewichtung des Stilbildes](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/luma/t2i_style_image_weight.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=7f47d2d3a6acdde87df046460afa393f)

### 3\. Zusätzliche Hinweise

  * Der Node erlaubt bis zu 4 Referenzbilder und Charakter-Referenzen gleichzeitig.
  * Um mehrere Bildeingänge zu aktivieren, klicken Sie mit der rechten Maustaste auf die lila Nodes mit dem Status „Bypassed“ und setzen Sie deren `mode` auf `always`



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/luma/luma-text-to-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/luma/luma-text-to-image)

[Luma Uni 1](https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-uni-1)[Luma Bild zu Bild](https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-image-to-image)
