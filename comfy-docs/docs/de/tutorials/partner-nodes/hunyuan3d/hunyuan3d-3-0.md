---
url: https://docs.comfy.org/de/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0/
title: Hy3D 3.0 in ComfyUI: Text, Bild und Multi-View zu 3D - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:47.239940+00:00
---

# Hy3D 3.0 in ComfyUI: Text, Bild und Multi-View zu 3D - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0/

## Auf dieser Seite

Nach oben

  * Wofür Hy3D 3.0 geeignet ist
  * Erste Schritte
    * 1\. Auf Workflow-Vorlagen zugreifen
    * 2\. Workflow ausführen
    * Hy3D: Text to Model
    * Hy3D: Image to Model
  * Erweiterte Funktionen
    * Hy3D: Zerlegung in 3D-Teile
    * Hy3D: UV-Entfaltung
    * Hy3D: Intelligente Topologie



Hy3D

# Hy3D 3.0 in ComfyUI: Text, Bild und Multi-View zu 3D

Seite kopierenSeite kopieren

3D-Modelle in ComfyUI mit dem Hunyuan 3D 3.0 Partner-Node aus Text, Bildern oder mehreren Ansichten erzeugen, inklusive Teilezerlegung und UV-Unwrapping.

Seite kopierenSeite kopieren

Hy3D 3.0 ist das State-of-the-Art-Modell von Tencent für die 3D-Generierung und ermöglicht die Erstellung von 3D-Inhalten in Minuten. Es generiert produktionsreife 3D-Assets aus Text-Prompts, Bildern oder Skizzen und senkt die Einstiegshürde damit deutlich gegenüber klassischen 3D-Modellierungs-Pipelines. ComfyUI hat die entsprechende Hy3D API inzwischen nativ integriert, sodass Sie die zugehörigen Nodes in ComfyUI bequem für die Modellgenerierung nutzen können. Derzeit unterstützen die Partner-Nodes von ComfyUI die folgenden Möglichkeiten zur Generierung von Hy3D-Modellen:

  * Text-zu-3D-Generierung
  * Bild-zu-3D-Generierung
  * Multi-View-zu-3D-Generierung



## Wofür Hy3D 3.0 geeignet ist

  * **Ideenfindung in der Spieleentwicklung** : Schnelle Generierung von Charakteren, Props und Umgebungen mit optimierter Topologie für Rigging und Echtzeit-Rendering
  * **Produkt & E-Commerce**: Produktfotos in interaktive 3D-Modelle für die Online-Präsentation umwandeln
  * **Industriedesign** : Sketch-to-3D-Prototyping und Zerlegung von Teilen für den 3D-Druck
  * **VFX & Animation**: Hochauflösende Assets mit professionellen UVs und PBR-Materialien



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

## Erste Schritte

### 1\. Auf Workflow-Vorlagen zugreifen

  1. Öffnen Sie die Vorlagenbibliothek in der Seitenleiste
  2. Navigieren Sie zu **3D** → **Hy3D**
  3. Wählen Sie eine Workflow-Vorlage für Hy3D aus



### 2\. Workflow ausführen

  1. Geben Sie je nach Workflow-Typ Ihren Text-Prompt, Bilder oder Skizzen ein
  2. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Modellgenerierung auszuführen
  3. Nach Abschluss des Workflows können Sie Ihr 3D-Modell in der Vorschau ansehen und exportieren



### Hy3D: Text to Model

Geben Sie einen Text-Prompt ein oder laden Sie ein Referenzbild hoch, um ein detailliertes 3D-Modell-Asset zu generieren. **Beispiel-Prompt** : „Mechanischer Delfin mit Zahnrädern, Steampunk“ ![Vorschau des Workflows Hy3D: Text to Model](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hunyuan3d_text_to_model-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Hy3D: Text to Model” suchen

### Hy3D: Image to Model

Laden Sie ein Bild hoch, um ein 3D-Modell mit Geometrie und PBR-Texturen zu generieren. Laden Sie 2–4 Multi-View-Bilder aus verschiedenen Blickwinkeln hoch, um die Geometrie- und Materialtreue zu verbessern. ![Vorschau des Workflows Hy3D: Image to Model](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hunyuan3d_image_to_model-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Hy3D: Image to Model” suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## pink_robot_front.png

`LoadImage`-Node 1 · `pink_robot_front.png`

## pink_robot_back.png

`LoadImage`-Node 10 · `pink_robot_back.png`

![pink_robot_front.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_front.png)![pink_robot_back.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_robot_back.png)

## Erweiterte Funktionen

Nach der [ursprünglichen Integration von Hy3D 3.0](https://blog.comfy.org/p/hunyuan-3d-30-in-comfyui-state-of) sind die erweiterten Verarbeitungsfunktionen von Hy3D jetzt über Partner-Nodes verfügbar. Diese Workflows schließen die Lücke zwischen Generierung und Produktion, indem sie zentrale Nachbearbeitungsschritte in ComfyUI bringen.

### Hy3D: Zerlegung in 3D-Teile

Laden Sie ein 3D-Modell hoch, um es automatisch in seine Bestandteile zu segmentieren und ein vollständig zerlegtes 3D-Asset zur Wiederverwendung und Bearbeitung zu erzeugen. ![Vorschau des Workflows Hy3D: 3D Parts Decomposition](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hunyuan3d_part-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie JSON herunter oder suchen Sie “Hy3D: 3D Parts Decomposition” in der Vorlagenbibliothek

### Hy3D: UV-Entfaltung

Laden Sie ein 3D-Modell hoch, um ein UV-Unwrapping durchzuführen. Erzeugen Sie ein verarbeitetes Modell mit optimiertem UV-Layout für die Texturierung. ![Vorschau des Workflows Hy3D: UV Unwrapping](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hunyuan3d_model2uv-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie JSON herunter oder suchen Sie “Hy3D: UV Unwrapping” in der Vorlagenbibliothek

### Hy3D: Intelligente Topologie

Laden Sie eine 3D-Modell-Datei mit hoher Polygonzahl hoch. Erzeugen Sie ein 3D-Modell mit geringerer Polygonzahl und optimierter Topologie sowie einem festgelegten Reduktionsgrad. ![Vorschau des Workflows Hy3D: Smart Topology](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_hunyuan3d_smart_topology-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie JSON herunter oder suchen Sie “Hy3D: Smart Topology” in der Vorlagenbibliothek

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0)

[Hy3D 3.6](https://docs.comfy.org/de/tutorials/partner-nodes/hy3d/hy3d-3-6)[Image to Relief](https://docs.comfy.org/de/tutorials/partner-nodes/meshy/meshy-image-to-relief)
