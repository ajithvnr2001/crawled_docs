---
url: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7/
title: Meshy 7 in ComfyUI: Text-to-3D- und Image-to-3D-Workflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:48.809970+00:00
---

# Meshy 7 in ComfyUI: Text-to-3D- und Image-to-3D-Workflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7/

## Auf dieser Seite

Nach oben

  * Was Meshy 7 besonders gut kann
  * Meshy 7: Text-zu-Modell-Workflow
  * Meshy 7 Bild-zu-Modell-Workflow



Meshy

# Meshy 7 in ComfyUI: Text-to-3D- und Image-to-3D-Workflows

Seite kopierenSeite kopieren

Erstellen Sie produktionsreife 3D-Modelle mit Meshy 7 in ComfyUI: Text-to-3D- und Image-to-3D-Workflows mit Ultra-Modus, PBR-Texturen, Rigging und Animation

Seite kopierenSeite kopieren

Meshy 7 ist das 3D-Generierungs-Grundlagenmodell von Meshy und auf Image-to-3D-Ausrichtung ausgelegt. Es liest Eingabebilder in mehreren Skalen und akzeptiert Eingaben mit höherer Auflösung, sodass feine Forminformationen bis in die Generierung erhalten bleiben und nicht herausgemittelt werden. Das Ergebnis sind 3D-Geometrie, Farbe, Material und Muster, die mit dem Quellbild ausgerichtet bleiben. In ComfyUI ist Meshy 7 über die Meshy Partner-Nodes verfügbar. Sie können aus einem Text-Prompt oder einem einzelnen Bild ein Entwurfsmodell generieren und es anschließend zu einem vollständig texturierten Asset mit PBR-Maps verfeinern, es riggen und animieren, alles innerhalb eines Workflows. Jeder Meshy-Node bietet in seiner Option **model** Meshy 7.1, Meshy 7, Meshy 6 und `latest` an. Die Vorlage für Text-to-Model beginnt mit Meshy 7, die Vorlage für Image-to-Model mit Meshy 7.1.

## Was Meshy 7 besonders gut kann

  * **Text-to-3D und Image-to-3D** : Ein Modell aus einem Text-Prompt oder einem einzelnen Eingabebild generieren
  * **Ultra Mode** : Ein zusätzlicher Verfeinerungsdurchlauf für höhere Geometrietreue mit feineren Oberflächendetails, verfügbar für Meshy 7.1, Meshy 7 und `latest`-Modelle. Text to Model und Image to Model legen außerdem die Auflösung des Durchlaufs über `ultra_resolution` fest: standardmäßig `2k` (2048³) oder `4k` (4096³) bei Meshy 7.1 und `latest`
  * **PBR-Texturierung** : Metall-, Rauheits- und Normal-Maps mit Basisfarbtexturen von 2K bis 8K generieren
  * **Vollständige Asset-Pipeline** : Das generierte Modell im selben Workflow verfeinern, riggen und animieren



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

## Meshy 7: Text-zu-Modell-Workflow

Generieren Sie direkt aus einer Textbeschreibung ein 3D-Modell. Der Workflow erstellt das Draft-Mesh mit dem Node Meshy 7 Text to Model und fügt anschließend automatisch Texturen hinzu, versieht es mit einem Rig und animiert es.

## Auf Comfy Cloud ausführen

Führen Sie den Text-zu-Modell-Workflow direkt auf Comfy Cloud aus.

## Workflow herunterladen

Laden Sie die JSON-Datei des Workflows für die lokale Nutzung herunter.

![Vorschau des Meshy 7 Text-zu-Modell-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_text_to_model-1.webp)

## Meshy 7 Bild-zu-Modell-Workflow

Verwandeln Sie ein einzelnes 2D-Bild in ein detailliertes 3D-Modell. Der mehrskalige Bild-Encoder von Meshy 7 bewahrt feine Forminformationen aus dem Quellbild, und der Workflow texturiert, riggt und animiert das Ergebnis in einem Durchgang.

## Auf Comfy Cloud ausführen

Führen Sie den Bild-zu-Modell-Workflow sofort auf Comfy Cloud aus.

## Workflow herunterladen

Laden Sie die Workflow-JSON-Datei für die lokale Verwendung herunter.

![Vorschau des Meshy 7 Bild-zu-Modell-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_image_to_model-1.webp)

## Beispiel-Eingabebild herunterladen

Holen Sie sich das Beispiel-Eingabebild für diesen Workflow.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/meshy/meshy-7.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/meshy/meshy-7)

[T2.5: Smarte Topologie](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-t2-5)[Meshy 6](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-6)
