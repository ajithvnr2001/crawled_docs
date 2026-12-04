---
url: https://docs.comfy.org/de/tutorials/utility/preprocessors/
title: Vorverarbeitung in ComfyUI: Tiefe, Linien, Pose und Normalen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:54.057631+00:00
---

# Vorverarbeitung in ComfyUI: Tiefe, Linien, Pose und Normalen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/utility/preprocessors/

## Auf dieser Seite

Nach oben

  * Was ist Vorverarbeitung?
  * Tiefenschätzung
    * Video zu Tiefenkarte
  * In Linienzeichnung umwandeln
    * Video zu Linienzeichnung / Canny
  * Pose-Erkennung
    * Video zu Pose-Map - OpenPose
  * Normalen extrahieren
    * Video zu Normal Map



Dienstprogramme

# Vorverarbeitung in ComfyUI: Tiefe, Linien, Pose und Normalen

Seite kopierenSeite kopieren

Tiefenschätzung, Linienzeichnung, Posenerkennung und Normalen-Extraktion als Vorverarbeitung in ComfyUI nutzen

Seite kopierenSeite kopieren

## Was ist Vorverarbeitung?

Diese Workflows enthalten Custom Nodes. Sie müssen sie mit dem [ComfyUI Manager](https://docs.comfy.org/de/manager/overview) installieren, bevor Sie die Workflows ausführen.

Vorverarbeitung ist ein grundlegendes Werkzeug, das strukturelle Informationen aus Bildern extrahiert. Es wandelt Bilder in Konditionierungssignale wie Tiefenkarten, Linienzeichnungen, Posenskelette und Oberflächennormalen um. Diese Ausgänge sorgen für bessere Kontrolle und Konsistenz in ControlNet-, Bild-zu-Bild- und Video-Workflows. Die Verwendung der Vorverarbeitung als separate Workflows ermöglicht:

  * Schnellere Iterationen ohne vollständige erneute Ausführung des Node-Graphs
  * Klare Trennung von Vorverarbeitung und Generierung
  * Einfacheres Debugging und Tuning
  * Besser vorhersagbare Ergebnisse bei Bildern und Videos



## Tiefenschätzung

Die Tiefenschätzung wandelt ein flaches Bild in eine Tiefenkarte um, die die relative Entfernung innerhalb einer Szene darstellt. Dieses strukturelle Signal ist die Grundlage für kontrollierte Generierung, räumlich bewusste Bearbeitungen und Relighting-Workflows. Dieser Workflow legt Wert auf:

  * Saubere, stabile Tiefenextraktion
  * Konsistente Normalisierung für die nachgelagerte Verwendung
  * Einfache Integration in ControlNet- und Bildbearbeitungs-Pipelines

Tiefen-Ausgaben lassen sich über mehrere Durchläufe hinweg wiederverwenden, sodass Sie leichter iterieren können, ohne teure vorgelagerte Schritte erneut auszuführen.

### Video zu Tiefenkarte

Wandeln Sie ein Video in eine zeitlich stabile Tiefenkarte um. ![Vorschau des Workflows „Video zu Tiefenkarte“](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility-depthAnything-v2-relative-video-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Video to Depth Map” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `VHS_LoadVideo`-Node hoch:

## roller_coaster.mp4

`VHS_LoadVideo`-Node 6 · `roller_coaster.mp4`

## In Linienzeichnung umwandeln

Preprozessoren für Linienzeichnung reduzieren ein Bild auf seine wesentlichen Kanten und Konturen und entfernen dabei Textur und Farbe, während die Struktur erhalten bleibt. Dieser Workflow ist darauf ausgelegt:

  * saubere, kontrastreiche Linienzeichnungen zu erzeugen
  * unterbrochene oder verrauschte Kanten zu minimieren
  * zuverlässige strukturelle Guidance für Stilisierungs- und Redraw-Workflows zu liefern

Linienzeichnung lässt sich besonders gut mit Tiefe und Pose kombinieren: Sie bietet starke strukturelle Vorgaben, ohne den Stil zu sehr einzuschränken.

### Video zu Linienzeichnung / Canny

Wandeln Sie ein Video in Linienzeichnung oder Canny-Kanten für Control-Prozessoren um. ![Vorschau des Workflows „Video to Lineart“](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility-lineart-video-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video to Lineart / Canny“ suchen

**Eingabematerial** Laden Sie diese Datei in den passenden `VHS_LoadVideo` Node hoch:

## utility-lineart-video-input.mp4

`VHS_LoadVideo` Node 2 · `utility-lineart-video-input.mp4`

## Pose-Erkennung

Die Pose-Erkennung extrahiert Körper-Keypoints und Skelettstrukturen aus Bildern und ermöglicht so eine präzise Steuerung der menschlichen Körperhaltung und Bewegung. Dieser Workflow konzentriert sich auf:

  * Klare, gut lesbare Pose-Ausgaben
  * Stabile Keypoint-Erkennung, die sich über mehrere Frames hinweg wiederverwenden lässt
  * Kompatibilität mit Pose-basierten ControlNet- und Animations-Pipelines

Durch die Auslagerung der Pose-Extraktion in einen eigenen Workflow lassen sich Posen-Daten einfacher prüfen, verfeinern und wiederverwenden.

### Video zu Pose-Map - OpenPose

Konvertieren Sie ein Video in eine zeitlich stabile Pose-Control-Map. ![Video to Pose Map Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility-openpose-video-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Video to Pose Map - OpenPose” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `VHS_LoadVideo`-Node hoch:

## pose_input.mp4

`VHS_LoadVideo`-Node 2 · `pose_input.mp4`

## Normalen extrahieren

Die Normalenschätzung wandelt ein flaches Bild in eine Oberflächen-Normal Map um: ein Richtungsfeld pro Pixel, das beschreibt, wie jeder Teil einer Oberfläche ausgerichtet ist (typischerweise als RGB kodiert). Dieses Signal ist nützlich für Relighting, materialbewusste Stilisierung und stark strukturierte Bearbeitungen. Dieser Workflow legt Wert auf:

  * Saubere, stabile Normalenextraktion mit minimaler Fleckenbildung
  * Konsistente Ausrichtung und Normalisierung für eine zuverlässige Weiterverwendung
  * ControlNet-taugliche Ausgaben für Relighting, Verfeinerung und strukturerhaltende Bearbeitungen
  * Wiederverwendung über mehrere Durchläufe, sodass Sie iterieren können, ohne frühere Schritte erneut auszuführen

Normal-Ausgaben lassen sich nutzen, um:

  * Relight- und Shading-Änderungen bei erhaltener Geometrie umzusetzen
  * Stilisierungs- und Redraw-Pipelines eine stärkere 3D-artige Struktur zu verleihen
  * die Konsistenz über Frames hinweg zu verbessern, wenn sie bei Animationsarbeiten mit Pose/Tiefe kombiniert werden



### Video zu Normal Map

Wandeln Sie ein Video in eine zeitlich stabile Normal Map um. ![Vorschau des Workflows „Video zu Normal Map“](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility-normal_crafter-video-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video to Normal Map“ suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `VHS_LoadVideo` Node hoch:

## normals_input.mp4

`VHS_LoadVideo` Node 3 · `normals_input.mp4`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/utility/preprocessors.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/utility/preprocessors)

[ACE-Step 1.5](https://docs.comfy.org/de/tutorials/audio/ace-step/ace-step-v1-5)[Bild-Upscaling](https://docs.comfy.org/de/tutorials/utility/image-upscale)
