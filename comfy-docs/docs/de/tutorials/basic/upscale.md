---
url: https://docs.comfy.org/de/tutorials/basic/upscale/
title: ComfyUI-Workflow zum Upscale von Bildern - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:39.500959+00:00
---

# ComfyUI-Workflow zum Upscale von Bildern - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/basic/upscale/

## Auf dieser Seite

Nach oben

  * Was ist Bild-Upscaling?
  * Upscaling-Workflow
    * Modellinstallation
    * Workflow und Assets
    * Workflow Schritt für Schritt abschließen
  * Kombinierter Text-zu-Bild-Workflow
  * Zusätzliche Tipps



Einfache Beispiele

# ComfyUI-Workflow zum Upscale von Bildern

Seite kopierenSeite kopieren

Bilder in ComfyUI per Upscale vergrößern: Modell laden, Workflow erstellen und nach Text zu Bild für höhere Auflösungen anhängen.

Seite kopierenSeite kopieren

## Was ist Bild-Upscaling?

Bild-Upscaling ist der Prozess, bei dem niedrig aufgelöste Bilder mithilfe von Algorithmen in hochauflösende Bilder umgewandelt werden. Anders als traditionelle Interpolationsmethoden können KI-Upscaling-Modelle (wie ESRGAN) Details intelligent rekonstruieren und dabei die Bildqualität erhalten. Das Standardmodell SD1.5 hat beispielsweise oft Schwierigkeiten mit der Generierung großer Bilder. Um hochauflösende Ergebnisse zu erzielen, generieren wir in der Regel zunächst kleinere Bilder und setzen dann Upscaling-Techniken ein. Dieser Artikel behandelt eine von vielen Upscaling-Methoden in ComfyUI. In diesem Tutorial führen wir Sie durch:

  1. Herunterladen und Installieren von Upscaling-Modellen
  2. Durchführen eines einfachen Bild-Upscalings
  3. Kombinieren von Text-zu-Bild-Workflows mit Upscaling



Suchen Sie nach erweiterten Upscaling-Optionen? Sehen Sie sich unseren umfassenden [Bild-Upscaling-Leitfaden](https://docs.comfy.org/de/tutorials/utility/image-upscale) an, der verschiedene Modelle und Anwendungsfälle behandelt, darunter Porträtverbesserung, Produktfotografie und mehr.

## Upscaling-Workflow

### Modellinstallation

Laden Sie die erforderlichen ESRGAN-Modelle herunter:

1

OpenModelDB besuchen

Besuchen Sie [OpenModelDB](https://openmodeldb.info/), um nach Upscaling-Modellen zu suchen und diese herunterzuladen (z. B. RealESRGAN).![openmodeldb](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/upscale/upscale_OpenModelDB.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=e5a63a5efe9b72af78d7331179cef6ba)Wie in der Abbildung zu sehen:

  1. Filtern Sie Modelle nach Bildtyp mit der Kategorieauswahl.
  2. Der Vergrößerungsfaktor des Modells wird oben rechts angezeigt (z. B. 2x im Screenshot).

Für dieses Tutorial verwenden wir das Modell [4x-ESRGAN](https://openmodeldb.info/models/4x-ESRGAN). Klicken Sie auf der Modell-Detailseite auf die Schaltfläche `Download`.![OpenModelDB_download](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/upscale/upscale_OpenModelDB_download.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=678b9869dfcf612056bdc38fcec2f8f4)

2

Modelldateien im Verzeichnis speichern

Speichern Sie die Modelldatei (.pth) im Verzeichnis `ComfyUI/models/upscale_models`.

### Workflow und Assets

Laden Sie das folgende Bild herunter und ziehen Sie es in ComfyUI, um den grundlegenden Upscaling-Workflow zu laden: ![Upscale workflow](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/image/basic/upscale_workflow.png)

Bilder, deren Metadaten Workflow-JSON enthalten, können direkt in ComfyUI gezogen oder über das Menü `Workflows` -> `Open (ctrl+o)` geladen werden.

Verwenden Sie dieses Bild in kleinerer Größe als Eingabe: ![Upscale-input](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/upscale/upscale-input.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=ce8c5f3cd94c0cbde5ded50f09204d5b)

### Workflow Schritt für Schritt abschließen

Befolgen Sie die Schritte im folgenden Diagramm, damit der Workflow korrekt ausgeführt wird. ![Upscale workflow](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/upscale/upscale_simple_workflow.jpg?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=632d1202982e8e7c59974a4152304967)

  1. Stellen Sie sicher, dass `Load Upscale Model` `4x-ESRGAN.pth` lädt.
  2. Laden Sie das Eingabebild in den Node `Load Image` hoch.
  3. Klicken Sie auf die Schaltfläche `Queue` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren.

Die Kernkomponenten sind die Nodes `Load Upscale Model` und `Upscale Image (Using Model)`. Sie empfangen eine Bildeingabe und skalieren diese mit dem ausgewählten Modell hoch.

## Kombinierter Text-zu-Bild-Workflow

Nachdem Sie das grundlegende Upscaling beherrschen, können Sie es mit dem [Text-zu-Bild](https://docs.comfy.org/de/tutorials/basic/text-to-image)-Workflow kombinieren. Die Grundlagen zu Text zu Bild finden Sie im [Text-zu-Bild-Tutorial](https://docs.comfy.org/de/tutorials/basic/text-to-image). Laden Sie dieses Bild herunter und ziehen Sie es in ComfyUI, um den kombinierten Workflow zu laden: ![Text-zu-Bild-Upscaling-Workflow](https://mintcdn.com/dripart/OltlUSVBSNcJsDMs/images/tutorial/basic/upscale/esrgan_example.png?fit=max&auto=format&n=OltlUSVBSNcJsDMs&q=85&s=98c8d536f0a76025092f8fec157002f8) Dieser Workflow verbindet das Ausgabebild des Text-zu-Bild-Workflows direkt mit den Upscaling-Nodes für die abschließende Verarbeitung.

## Zusätzliche Tipps

Modelleigenschaften:

  * **RealESRGAN** : Allzweck-Upscaling
  * **BSRGAN** : Stark bei Text und scharfen Kanten
  * **SwinIR** : Bewahrt natürliche Texturen, ideal für Landschaften



  1. **Verkettetes Upscaling** : Kombinieren Sie mehrere Upscale-Nodes (z. B. 2x → 4x) für eine besonders hohe Vergrößerung
  2. **Hybrider Workflow** : Verbinden Sie Upscale-Nodes nach der Generierung zu „Generieren + Verbessern“-Pipelines
  3. **Vergleichende Tests** : Unterschiedliche Modelle erzielen bei bestimmten Bildtypen bessere Ergebnisse. Testen Sie mehrere Optionen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/basic/upscale.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/basic/upscale)

[Outpaint](https://docs.comfy.org/de/tutorials/basic/outpaint)[LoRA](https://docs.comfy.org/de/tutorials/basic/lora)
