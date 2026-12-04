---
url: https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-text-to-video/
title: Luma Text to Video in ComfyUI: eingestellter Legacy-Node - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:48.579575+00:00
---

# Luma Text to Video in ComfyUI: eingestellter Legacy-Node - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-text-to-video/

## Auf dieser Seite

Nach oben

  * Wofür Luma Text to Video geeignet ist
  * Text-to-Video-Workflow mit Luma Partner-Nodes
    * 1\. Workflow herunterladen
    * 2\. Weitere Hinweise



Luma

# Luma Text to Video in ComfyUI: eingestellter Legacy-Node

Seite kopierenSeite kopieren

Wie der eingestellte Luma Text to Video Partner-Node in ComfyUI funktionierte, warum er nicht mehr funktioniert und welcher Node ihn ersetzt.

Seite kopierenSeite kopieren

**Veraltet** : Der Legacy-Node **Luma Text to Video** ist veraltet, und Luma entfernt die von ihm verwendeten Endpunkte am 24. Oktober 2026. Verwenden Sie stattdessen den [**Luma Ray 3.2 Text to Video** Node](https://docs.comfy.org/built-in-nodes/LumaRay32TextToVideoNode).

Der Node Luma Text to Video ermöglicht es Ihnen, mit der innovativen Videogenerierungstechnologie von Luma AI hochwertige, glatte Videos aus Textbeschreibungen zu erstellen.

## Wofür Luma Text to Video geeignet ist

  * **Text-zu-Video-Generierung** : Erzeugt hochwertige, glatte Videos aus Textbeschreibungen von Szenen, Motiven, Aktionen und Stimmung
  * **Kamerasteuerung** : Die Funktion Luma Concepts ergänzt Kamerabewegungen für professionelle Videoaufnahmen und Kinematografie
  * **Modellauswahl** : Über den Modellparameter lassen sich verschiedene Videomodelle mit unterschiedlichen Funktionen auswählen
  * **Anpassbare Ausgabe** : Auflösung und Dauer des Videos sind einstellbar (außer beim Modell Ray 1.6, bei dem diese Parameter nicht gelten)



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

## Text-to-Video-Workflow mit Luma Partner-Nodes

Der Node Luma Text to Video erfordert Text-Prompts, die den Videoinhalt beschreiben. In dieser Anleitung haben wir Beispiele mit `prompt` und `luma_concepts` erstellt, um die hervorragenden Videogenerierungsfunktionen von Luma AI zu zeigen.

### 1\. Workflow herunterladen

Diese Seite dokumentiert den eingestellten Node **Luma Text to Video** und den Beispiel-Workflow, der damit ausgeliefert wurde und `ray-2` ausgewählt hat. Luma stellt dieses Modell ab dem 24. Oktober 2026 nicht mehr bereit, daher können weder der Node noch das Beispiel ausgeführt werden. Das Beispiel und die zugehörige Schritt-für-Schritt-Anleitung bleiben als Kommentar in der Quelle dieser Seite erhalten. Der Ersatz ist ein eigener Node. Die zugehörige Anleitung:

## Luma Ray 3.2: Text to Video

Sehen Sie sich den Ersatz-Node und seine Eingänge an.

### 2\. Weitere Hinweise

  * **Prompts schreiben** : Beschreiben Sie Szenen, Motive, Aktionen und Stimmung ausführlich, um beste Ergebnisse zu erzielen
  * **Luma Concepts** : Wird hauptsächlich zur Kamerasteuerung verwendet, um professionelle Videoaufnahmen zu erstellen
  * **Seed-Parameter** : Bestimmt nur, ob der Node erneut ausgeführt werden soll, und beeinflusst die Generierungsergebnisse nicht
  * **Modellauswahl** : Verschiedene Videomodelle haben unterschiedliche Funktionen, die über den Parameter `model` angepasst werden können
  * **Auflösung und Dauer** : Passen Sie die Auflösung und Länge des Ausgabevideos mit diesen Parametern an
  * **Hinweis zum Modell Ray 1.6** : Die Parameter für Dauer und Auflösung funktionieren beim Modell Ray 1.6 nicht. Luma hat Ray 1.6 im September 2026 eingestellt, daher läuft diese Option nicht mehr.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/luma/luma-text-to-video.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/luma/luma-text-to-video)

[LTX Video VFX](https://docs.comfy.org/de/tutorials/partner-nodes/lightricks/ltx-video-vfx)[Luma Image to Video](https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-image-to-video)
