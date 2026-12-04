---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/vcube/
title: ByteDance vCube Video verbessern in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:44.722218+00:00
---

# ByteDance vCube Video verbessern in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/vcube/

## Auf dieser Seite

Nach oben

  * Was vCube Video Enhance leistet
  * ByteDance vCube Video verbessern
    * Node-Optionen



ByteDance

# ByteDance vCube Video verbessern in ComfyUI

Seite kopierenSeite kopieren

Video mit ByteDance vCube in ComfyUI hochskalieren und wiederherstellen: Super Resolution bis 8K, Artefaktentfernung, Farboptimierung und Frame-Interpolation.

Seite kopierenSeite kopieren

ByteDance vCube ist die KI-Technologie von ByteDance zur Videoverbesserung. Sie skaliert Videos mit niedriger Auflösung per Super-Resolution auf bis zu 8K hoch, entfernt dabei Kompressionsartefakte und Rauschen, verbessert Farbe und Schärfe und kann optional Frames interpolieren, um eine höhere Bildrate zu erreichen. In ComfyUI nimmt der Node ByteDance vCube Video verbessern ein Video entgegen, skaliert es auf eine Zielauflösungs-Voreinstellung hoch und stellt seine Qualität wieder her. Das Quellvideo darf höchstens 2560x1440 groß sein, und die Ausgabegröße wird über die Eingabe für die Auflösung festgelegt.

## Was vCube Video Enhance leistet

  * **Superauflösung bis 8K** : Skaliert Videos mit niedriger Auflösung auf Ausgabevorgaben von 720P bis 8K oder eine benutzerdefinierte kürzere Seite von 128 bis 4320 Pixeln hoch
  * **Entfernung von Artefakten und Rauschen** : Entfernt Komprimierungsartefakte und Rauschen und stellt die Videoqualität wieder her
  * **Verbesserung von Farbe und Schärfe** : Verbessert Farbe und Schärfe, für einen natürlichen High-Definition-Look oder ein weicheres Ergebnis
  * **KI-Bildinterpolation** : Erhöht die Bildrate gegenüber der Quelle auf bis zu 120 fps
  * **Szenenbewusste Presets** : Abgestimmte Modi für KI-generiertes Filmmaterial, allgemeine Videos, komprimierte Handyclips, Drama-Aufnahmen mit Gesichtern sowie verkratztes oder flackerndes Archivmaterial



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

## ByteDance vCube Video verbessern

Laden Sie ein Video hoch, wählen Sie die Zielauflösung und Bildrate und führen Sie den Workflow aus, um ein hochskaliertes, wiederhergestelltes Video zu erhalten.

## Auf Comfy Cloud ausführen

Führen Sie den Workflow zur Videoverbesserung sofort auf Comfy Cloud aus.

## Workflow herunterladen

Laden Sie die Workflow-JSON-Datei für die lokale Verwendung herunter.

![Vorschau des Workflows ByteDance vCube Video Enhance](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_vcube_video_enhance-1.webp)

## Download Beispiel-Eingabevideo

Holen Sie sich das Beispiel-Eingabevideo für diesen Workflow.

### Node-Optionen

  * **Scene preset** : Auf den Inhalt abgestimmt, mit `aigc` für KI-generiertes Material, `common` für allgemeines Video, `ugc` für komprimierte Handyclips, `short_series` für Dramen mit Gesichtern und `old_film` für zerkratztes oder flackerndes Archivmaterial
  * **Enhancement style** : `hd` für einen natürlichen High-Definition-Look oder `natural` für ein weicheres Ergebnis
  * **Auflösung** : Ausgabevorgaben von 720P bis 8K, `source`, um die Größe der Quelle zu behalten, oder eine benutzerdefinierte kurze Seite von 128 bis 4320 Pixeln
  * **Bildrate** : `source` oder 24, 25, 30, 48, 50, 60 und 120 fps. Raten über der Quelle aktivieren KI-Frame-Interpolation; Raten über 30 fps kosten 2x, über 60 fps 4x
  * **Smoothness** : Bitratenstufe `low`, `medium` oder `high` für die gelieferte Datei



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bytedance/vcube.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bytedance/vcube)

[Seedance 2 0 Real Human](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-0-real-human)[Crystal Video Upscale](https://docs.comfy.org/de/tutorials/partner-nodes/clarityai/crystal-video-upscale)
