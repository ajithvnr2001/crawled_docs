---
url: https://docs.comfy.org/de/tutorials/partner-nodes/recraft/recraft-text-to-image/
title: Recraft Text zu Bild in ComfyUI: Bilder mit voreingestellten Stilen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:51.105524+00:00
---

# Recraft Text zu Bild in ComfyUI: Bilder mit voreingestellten Stilen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/recraft/recraft-text-to-image/

## Auf dieser Seite

Nach oben

  * Was Recraft Text to Image besonders gut kann
  * Workflow mit den Partner-Nodes von Recraft Text to Image
    * 1\. Workflow-Datei herunterladen
    * 2\. Schritte zum Ausführen des Workflows befolgen
    * 3\. Zusätzliche Hinweise



Recraft

# Recraft Text zu Bild in ComfyUI: Bilder mit voreingestellten Stilen

Seite kopierenSeite kopieren

Erzeugen Sie Bilder aus Text in ComfyUI mit dem Partner-Node Recraft Text zu Bild: voreingestellte Stile, RGB-Farbsteuerung und optionale SVG-Vektorisierung.

Seite kopierenSeite kopieren

Der Node Recraft Text to Image ermöglicht es Ihnen, mit der Bildgenerierungstechnologie von Recraft AI auf Basis von Textbeschreibungen hochwertige Bilder in verschiedenen Stilen zu erstellen.

## Was Recraft Text to Image besonders gut kann

  * **Hochwertige Generierung** : Erstellt Bilder aus Textbeschreibungen mit der Bildgenerierungstechnologie von Recraft AI
  * **Stilsteuerung** : Voreingestellte Stile wie digitale Kunst, realistische Fotos und Logodesigns über den Node `Recraft Style`
  * **Farbsteuerung** : Legen Sie mit dem Node `Recraft Color RGB` eine gewünschte Farbe fest
  * **Anpassbare Ausgabegröße** : Ändern Sie den Parameter `size`, um die Abmessungen der Ausgabe zu steuern
  * **SVG-Konvertierung** : Ein optionaler Node `Recraft Vectorize Image` konvertiert das generierte Bild ins SVG-Format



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

## Workflow mit den Partner-Nodes von Recraft Text to Image

### 1\. Workflow-Datei herunterladen

Die Workflow-Informationen sind in den Metadaten des untenstehenden Bildes enthalten. Laden Sie es herunter und ziehen Sie es in ComfyUI, um den Workflow zu laden. ![Recraft Text zu Bild Workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/recraft/t2i/recraft_t2i.png)

### 2\. Schritte zum Ausführen des Workflows befolgen

![Schritte im Workflow Recraft Text zu Bild](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/recraft/recraft_t2v_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=26e3744a4e7c44a1d72840e8ffef5c3c) Befolgen Sie diese nummerierten Schritte, um den Basis-Workflow auszuführen:

  1. (Optional) Ändern Sie `Recraft Color RGB` im Node `Color` auf Ihre Wunschfarbe
  2. (Optional) Passen Sie den Node `Recraft Style` an, um den visuellen Stil zu steuern, etwa digitale Kunst, realistisches Foto oder Logodesign. Diese Gruppe enthält weitere Stil-Nodes, die Sie bei Bedarf aktivieren können
  3. (Optional) Bearbeiten Sie den Parameter `prompt` im Node `Recraft Text to Image`. Sie können auch den Parameter `size` ändern
  4. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren
  5. Nachdem die API das Ergebnis zurückgegeben hat, können Sie das generierte Bild im Node `Save Image` ansehen. Das Bild wird außerdem im Verzeichnis `ComfyUI/output/` gespeichert



> (Optional) Wir haben eine Gruppe **Convert to SVG** in den Workflow eingebunden. Da der Node `Recraft Vectorize Image` in dieser Gruppe zusätzliche Credits verbraucht, aktivieren Sie diese nur, wenn Sie das generierte Bild ins SVG-Format konvertieren möchten

### 3\. Zusätzliche Hinweise

  * **Recraft Style** : Bietet verschiedene voreingestellte Stile wie realistische Fotos, digitale Kunst und Logodesigns
  * **Recraft Vectorize Image** : Mit `version` legen Sie `v1` (Standard) oder `v1_pro` fest; `v1_pro` liefert sauberere Kurven, gerade Linien und scharfe Ecken für Beschriftungen und komplexe Formen. `shape_stacking` legt fest, wie die Formen angeordnet sind: `hierarchical` stapelt sie übereinander, `cut_out` verhindert Überschneidungen für Plotter, Vinylschneider und Siebdruck
  * **Seed-Parameter** : Dient nur dazu, festzustellen, ob der Node erneut ausgeführt werden soll; das eigentliche Generierungsergebnis wird vom Seed-Wert nicht beeinflusst



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/recraft/recraft-text-to-image.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/recraft/recraft-text-to-image)

[Recraft V4](https://docs.comfy.org/de/tutorials/partner-nodes/recraft/recraft-v4)[Reve Image](https://docs.comfy.org/de/tutorials/partner-nodes/reve/reve-image)
