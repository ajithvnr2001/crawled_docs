---
url: https://docs.comfy.org/de/tutorials/partner-nodes/rodin/model-generation/
title: Hyper3D Rodin in ComfyUI: 3D-Generierung aus Einzel- und Mehrfachansichten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:51.286739+00:00
---

# Hyper3D Rodin in ComfyUI: 3D-Generierung aus Einzel- und Mehrfachansichten - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/rodin/model-generation/

## Auf dieser Seite

Nach oben

  * Wofür Rodin Model Generation geeignet ist
  * Workflow zur Modellgenerierung aus einer Einzelansicht
    * 2\. Workflow-Ausführung Schritt für Schritt abschließen
  * Workflow zur Modellgenerierung aus mehreren Ansichten
    * 1\. Workflow-Datei herunterladen
    * 2\. Workflow-Ausführung Schritt für Schritt durchführen
  * Weitere zugehörige Nodes



Rodin

# Hyper3D Rodin in ComfyUI: 3D-Generierung aus Einzel- und Mehrfachansichten

Seite kopierenSeite kopieren

Erzeugen Sie produktionsreife 3D-Modelle in ComfyUI mit dem Hyper3D Rodin Partner-Node aus einem Bild oder bis zu fünf Ansichten.

Seite kopierenSeite kopieren

Hyper3D Rodin (hyper3d.ai) ist eine Plattform, die sich auf die schnelle Erzeugung hochwertiger, produktionsreifer 3D-Modelle und Materialien mit künstlicher Intelligenz spezialisiert hat. ComfyUI hat die entsprechende Rodin-API zur Modellgenerierung nun nativ integriert, sodass Sie die zugehörigen Nodes in ComfyUI bequem für die Modellgenerierung nutzen können.

## Wofür Rodin Model Generation geeignet ist

  * **Einzelansicht-Modellgenerierung** : Erzeugt ein 3D-Modell aus einer einzelnen Bildeingabe
  * **Mehransicht-Modellgenerierung** : Erzeugt ein 3D-Modell aus bis zu 5 Bildeingaben, etwa Vorderansicht, Rückansicht und linke Ansicht
  * **Verschiedene Detailstufen** : Unterstützt die Modellgenerierung mit anpassbarem Detailgrad, einschließlich unterschiedlicher Polygonanzahlen für glattere, detailliertere Modelle
  * **Direkter Export** : Generierte Modelle werden im Verzeichnis `ComfyUI/output/Rodin` gespeichert und können aus dem `Preview 3D` Node exportiert werden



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

## Workflow zur Modellgenerierung aus einer Einzelansicht

Generieren Sie mit Rodin ein 3D-Modell aus einem einzelnen Eingabebild. ![Vorschau des Rodin-Workflows zur Modellgenerierung aus einer Einzelansicht](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_rodin_image_to_model-1.webp)

## Workflow-Datei herunterladen

Modellgenerierung aus einer Einzelansicht (Json Format)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/rodin/doll.jpg)

### 2\. Workflow-Ausführung Schritt für Schritt abschließen

![ComfyUI Rodin Bild-zu-Modell Schritt-für-Schritt-Anleitung](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/rodin/rodin_image_to_model_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=ed79f1fb8546ed41a3d157cece818ee9) Anhand der Zahlen im Bild können Sie die grundlegende Ausführung des Text-zu-Bild-Workflows abschließen:

  1. Laden Sie im Node `Load Image` das bereitgestellte Eingabebild.
  2. (Optional) Passen Sie im Node `Rodin 3D Generate - Regular Generate` die entsprechenden Parameter an 
     * polygon_count: Sie können verschiedene Polygonanzahlen festlegen; je höher der Wert, desto glatter und detaillierter wird das Modell
  3. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Modellgenerierung auszuführen. Nach Abschluss des Workflows wird das entsprechende Modell automatisch im Verzeichnis `ComfyUI/output/Rodin` gespeichert.
  4. Klicken Sie im Node `Preview 3D`, um das Menü zu erweitern.
  5. Wählen Sie `Export`, um das entsprechende Modell direkt zu exportieren.



## Workflow zur Modellgenerierung aus mehreren Ansichten

Der entsprechende `Rodin 3D Generate - Regular Generate` erlaubt bis zu 5 Bildeingaben

### 1\. Workflow-Datei herunterladen

Sie können den Single-View-Workflow zu einem Multi-View-Workflow umbauen oder die Workflow-Datei direkt unten herunterladen ![Vorschau des Rodin-Workflows zur Modellgenerierung aus mehreren Ansichten](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_rodin_multiview_to_model-1.webp)

## Workflow-Datei herunterladen

Modellgenerierung aus mehreren Ansichten (JSON-Format)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/rodin/multiview_to_model/front.jpg) ![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/rodin/multiview_to_model/back.jpg) ![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/example_workflows/refs/heads/main/api_nodes/rodin/multiview_to_model/left.jpg)

### 2\. Workflow-Ausführung Schritt für Schritt durchführen

![ComfyUI Rodin Anleitung Schritt für Schritt von Bild zu Modell](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/rodin/rodin_multiview_to_model_step_guide.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=6241527775e83bd480811631ef4d88ed) Anhand der Zahlen im Bild können Sie die grundlegende Ausführung des Text-zu-Bild-Workflows abschließen:

  1. Laden Sie im Node `Load Image` die bereitgestellten Eingabebilder
  2. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um die Modellgenerierung auszuführen. Nach Abschluss des Workflows wird das entsprechende Modell automatisch im Verzeichnis `ComfyUI/output/Rodin` gespeichert
  3. Klicken Sie im Node `Preview 3D`, um das Menü zu erweitern
  4. Wählen Sie `Export`, um das entsprechende Modell direkt zu exportieren



## Weitere zugehörige Nodes

Derzeit stellt Rodin in ComfyUI verschiedene Arten von Nodes zur Modellgenerierung bereit. Da die entsprechenden Eingabebedingungen mit dem in diesem Artikel vorgestellten Workflow übereinstimmen, können Sie sie nach Bedarf aktivieren. Darüber hinaus haben wir entsprechende Nodes in den entsprechenden Vorlagen bereitgestellt. Sie können auch den entsprechenden Node-Modus nach Bedarf ändern, um sie zu aktivieren. ![Weitere zugehörige Nodes von Rodin](https://mintcdn.com/dripart/OVkvfOwYrH10fL3Y/images/tutorial/api_nodes/rodin/other_nodes.jpg?fit=max&auto=format&n=OVkvfOwYrH10fL3Y&q=85&s=7caf60a6b994156e71476564c856fc15)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/rodin/model-generation.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/rodin/model-generation)

[Texture-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/patina/material-generation)[Tripo H3.5](https://docs.comfy.org/de/tutorials/partner-nodes/tripo/tripo-3-5)
