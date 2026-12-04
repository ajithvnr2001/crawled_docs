---
url: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-6/
title: Meshy 6 in ComfyUI: Text, Bild und Multi-View zu 3D - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:48.962997+00:00
---

# Meshy 6 in ComfyUI: Text, Bild und Multi-View zu 3D - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-6/

## Auf dieser Seite

Nach oben

  * Über Meshy 6
  * Was Meshy 6 besonders gut kann
  * Text-to-Model-Workflow
  * Bild-zu-Modell-Workflow
  * Multi-View-zu-Modell-Workflow



Meshy

# Meshy 6 in ComfyUI: Text, Bild und Multi-View zu 3D

Seite kopierenSeite kopieren

3D-Modelle in ComfyUI mit dem Meshy 6 Partner-Node erzeugen: Text-to-3D, Image-to-3D und Multi-View-Workflows mit PBR-Texturen.

Seite kopierenSeite kopieren

Meshy ist eine führende KI-gestützte Plattform für die 3D-Generierung, mit der Sie hochwertige 3D-Modelle aus Text-Prompts, Bildern oder Multi-View-Eingaben erstellen können. ComfyUI hat die Meshy-API nun nativ integriert, sodass Sie die zugehörigen Nodes bequem für die 3D-Modellgenerierung nutzen können.

## Über Meshy 6

Meshy 6 ist eine Generation von Meshys Technologie zur Generierung von 3D-Modellen und bringt deutliche Verbesserungen bei der Geometriequalität, der Texturtreue und der Effizienz des Workflows.

## Was Meshy 6 besonders gut kann

  * **Intelligentere Geometrie** : Verbesserte Mesh-Topologie mit saubereren Kanten und kohärenteren Strukturen
  * **Höhere Texturtreue** : Verbesserte Texturgenerierung mit besserer Detailerhaltung und Farbgenauigkeit
  * **Schnellere Workflows** : Optimierte Generierungspipeline für kürzere Durchlaufzeiten
  * **Mehrere Eingabemodi** : Unterstützt Text-to-3D, Image-to-3D und Multi-View-to-3D-Generierung
  * **PBR-Unterstützung** : Generieren Sie physikalisch basierte Rendering-Maps einschließlich Metallic-, Roughness- und Normal-Maps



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

## Text-to-Model-Workflow

Generieren Sie 3D-Modelle direkt aus Textbeschreibungen mit Meshy 6.

## Auf Comfy Cloud ausführen

Führen Sie den Text-to-Model-Workflow sofort auf Comfy Cloud aus.

## Workflow herunterladen

Laden Sie die JSON-Datei des Workflows für die lokale Nutzung herunter.

![Vorschau des Meshy 6 Text-to-Model-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_text_to_model-1.webp)

## Bild-zu-Modell-Workflow

Wandeln Sie 2D-Bilder mit den Image-to-3D-Funktionen von Meshy 6 in detaillierte 3D-Modelle um.

## Auf Comfy Cloud ausführen

Führen Sie den Bild-zu-Modell-Workflow direkt auf Comfy Cloud aus.

## Workflow herunterladen

Laden Sie die JSON-Datei des Workflows für die lokale Verwendung herunter.

![Vorschau des Meshy 6 Bild-zu-Modell-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_image_to_model-1.webp)

## Beispiel-Eingabebild herunterladen

Holen Sie sich das Beispiel-Eingabebild für diesen Workflow.

## Multi-View-zu-Modell-Workflow

Generieren Sie 3D-Modelle aus mehreren Ansichtsbildern für eine genauere Rekonstruktion von Geometrie und Textur.

## Auf Comfy Cloud ausführen

Führen Sie den Multi-View-Workflow sofort auf Comfy Cloud aus.

## Workflow herunterladen

Laden Sie die Workflow-JSON-Datei für die lokale Verwendung herunter.

![Vorschau des Meshy 6 Multi-View-zu-Modell-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_multi_image_to_model-1.webp)

## Vorderansicht herunterladen

Laden Sie das Beispielbild der Vorderansicht herunter.

## Rückansicht herunterladen

Laden Sie das Beispielbild der Rückansicht herunter.

## Seitenansicht herunterladen

Laden Sie das Beispielbild der Seitenansicht herunter.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/meshy/meshy-6.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/meshy/meshy-6)

[Meshy 7](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-7)[Texture-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/patina/material-generation)
