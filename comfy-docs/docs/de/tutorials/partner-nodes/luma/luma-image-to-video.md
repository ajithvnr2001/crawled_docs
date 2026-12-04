---
url: https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-image-to-video/
title: Luma Image to Video in ComfyUI: Der zur\u00fcckgezogene Legacy-Node - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:48.475463+00:00
---

# Luma Image to Video in ComfyUI: Der zurückgezogene Legacy-Node - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-image-to-video/

## Auf dieser Seite

Nach oben

  * Wofür Luma Image to Video sich eignet
  * Bild-zu-Video-Workflow mit Luma Partner-Nodes
    * 1\. Workflow herunterladen
    * 2\. Weitere Hinweise



Luma

# Luma Image to Video in ComfyUI: Der zurückgezogene Legacy-Node

Seite kopierenSeite kopieren

Was der zurückgezogene Luma Image to Video Partner-Node in ComfyUI tat, warum er nicht mehr funktioniert und welcher Node ihn ersetzt.

Seite kopierenSeite kopieren

**Veraltet** : Der alte Node **Luma Image to Video** ist veraltet, und Luma entfernt die von ihm verwendeten Endpunkte am 24. Oktober 2026. Verwenden Sie stattdessen den [**Luma Ray 3.2 Image to Video** Node](https://docs.comfy.org/built-in-nodes/LumaRay32ImageToVideoNode).

Der Node Luma Image to Video ermöglicht es Ihnen, statische Bilder mit der fortschrittlichen Technologie von Luma AI in glatte, dynamische Videos umzuwandeln und Ihren Bildern so Leben und Bewegung zu verleihen.

## Wofür Luma Image to Video sich eignet

  * **Bildanimation** : Wandelt statische Bilder in glatte, dynamische Videos um und verleiht Ihren Bildern Leben und Bewegung
  * **Prompt-gesteuerte Bewegung** : Text-Prompts bestimmen die Bewegungseffekte des Videos
  * **Kamerasteuerung** : Die Funktion Luma Concepts steuert die Kamerabewegung für professionelle Kinematografie
  * **Flexible Bildeingänge** : Funktioniert mit einem `first_image`, einem `last_image` oder beiden
  * **Anpassbare Ausgabe** : Auflösung und Dauer des Videos sind anpassbar, und über den Modellparameter können verschiedene Videogenerierungsmodelle ausgewählt werden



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

## Bild-zu-Video-Workflow mit Luma Partner-Nodes

Der Node `Luma Image to Video` benötigt mindestens einen Bildeingang (`first_image` oder `last_image`) sowie Text-Prompts, um die Bewegungseffekte des Videos festzulegen. In dieser Anleitung haben wir ein Beispiel mit `first_image` und `luma_concepts` erstellt, das die Videogenerierungsfunktionen von Luma AI zeigt.

### 1\. Workflow herunterladen

Diese Seite dokumentiert den eingestellten Node **Luma Image to Video** und den Beispiel-Workflow, der mit ihm ausgeliefert wurde und `ray-2` ausgewählt hat. Luma stellt dieses Modell am 24. Oktober 2026 ein, daher können weder der Node noch das Beispiel ausgeführt werden. Das Beispiel und die zugehörige Schritt-für-Schritt-Anleitung bleiben als Kommentar im Quelltext dieser Seite erhalten. Der Ersatz ist ein eigener Node. Die zugehörige Anleitung:

## Luma Ray 3.2: Image to Video

Sehen Sie sich den Ersatz-Node und seine Eingänge an.

### 2\. Weitere Hinweise

  * **Anforderungen an die Bildeingabe** : Mindestens eines von `first_image` oder `last_image` ist erforderlich, mit maximal 1 Bild pro Eingang
  * **Luma Concepts** : Steuert die Kamerabewegung für professionelle Videoeffekte
  * **Seed-Parameter** : Bestimmt nur, ob der Node erneut ausgeführt werden soll, und beeinflusst die Generierungsergebnisse nicht
  * **Eingabe-Nodes aktivieren** : Klicken Sie mit der rechten Maustaste auf lila Nodes im Modus „Bypass“ und setzen Sie „mode“ auf „always“, um die Eingänge zu aktivieren
  * **Modellauswahl** : Unterschiedliche Videogenerierungsmodelle haben eigene Eigenschaften, die über den Modellparameter angepasst werden können
  * **Auflösung und Dauer** : Passen Sie Auflösung und Länge des Ausgabevideos über die Parameter für Auflösung und Dauer an



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/luma/luma-image-to-video.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/luma/luma-image-to-video)

[Luma Text to Video](https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-text-to-video)[MiniMax (Hailuo)](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/overview)
