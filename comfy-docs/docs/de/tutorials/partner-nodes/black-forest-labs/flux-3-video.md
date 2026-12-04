---
url: https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-3-video/
title: FLUX 3 Video - KI-Videogenerierung mit nativem Audio - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:43.513349+00:00
---

# FLUX 3 Video - KI-Videogenerierung mit nativem Audio - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-3-video/

## Auf dieser Seite

Nach oben

  * Wofür FLUX 3 Video sich eignet
  * Beispielausgaben
  * Verwendung
  * FLUX 3 Text-zu-Video-Workflow
  * FLUX 3 Bild-zu-Video-Workflow
  * Loslegen



Black Forest Labs

# FLUX 3 Video - KI-Videogenerierung mit nativem Audio

Seite kopierenSeite kopieren

Erzeugen Sie mit FLUX 3 in ComfyUI Videos mit synchronem Audio, aus Text oder Bildern, bis zu 20 Sekunden in einem Durchgang

Seite kopierenSeite kopieren

FLUX 3 ist das multimodale Foundation-Modell von Black Forest Labs, angekündigt am 23. Juli 2026 und derzeit in Early Access. Es lernt gemeinsam aus Bildern, Videos und Audio innerhalb einer einheitlichen Architektur, die auf Self-Flow aufbaut, ihrem Ansatz, multimodale Generierung und Verständnis im selben Modell aufeinander abzustimmen. Statt jede Modalität isoliert zu betrachten, lernt FLUX 3 eine gemeinsame Repräsentation der Welt: wie Objekte zusammenhalten, wie sich Dinge bewegen und wie Ereignisse klingen. Funktionen und Grenzen können sich während der Early-Access-Phase ändern. Für Video erzeugt FLUX 3 in einer einzigen Generierung sehr vielfältige Clips mit nativem Audio von bis zu 20 Sekunden Länge. Alle Ausgänge entstehen mit synchronisierter Audio-Generierung, einschließlich Umgebungsgeräuschen, Sprache und Effekten. Unterstützt werden Text zu Video und Bild zu Video, mit Multi-Shot-Ausgabe, die einzelne Clips zu längeren Sequenzen verkettet, sowie flexiblen Seitenverhältnissen.

## Wofür FLUX 3 Video sich eignet

  * **Integriertes Audio** : Jedes Video verfügt über synchronisiertes Audio, einschließlich Umgebungston, Sprache und Effekten
  * **Bis zu 20 Sekunden** : Erzeugt lange Clips in einem einzigen Durchlauf
  * **Text- und Bildeingabe** : Erzeugt Video aus einem Text-Prompt oder setzt ausgehend von einem Startbild fort
  * **Flexible Formate** : Auflösung von 720p, 1080p, 1440p oder 2160p, 24fps, Seitenverhältnisse von 9:16 bis 21:9
  * **Multi-Shot-Ausgabe** : Verkettet einzelne Clips zu längeren Sequenzen für umfangreiches Storytelling



## Beispielausgaben

Text zu Video aus einem einzelnen Prompt, mit synchronisiertem Audio, Bewegung und Physik: Bild zu Video aus einem Startbild und einem Text-Prompt:

## Verwendung

## Aus Code aufrufen

Rufen Sie es per HTTP über Comfy Router auf, mit Python-, TypeScript-, Swift- und cURL-Snippets zum Kopieren und Einfügen

Dies läuft über dasselbe Comfy-Konto und wird mit denselben Credits abgerechnet wie die Ausführung in ComfyUI weiter unten. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Preise pro Modell, und unter [Parallelitätslimits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig ausführen können.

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

## FLUX 3 Text-zu-Video-Workflow

Generieren Sie ein vollständiges Video aus einem einzigen Text-Prompt. FLUX 3 erweitert natürliche Sprache zu einer kompletten Szene mit synchronisiertem Audio, Bewegung und Physik, ganz ohne Referenzbilder oder komplexe Einstellungen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „FLUX 3 Video: Text to Video“ suchen

## FLUX 3 Bild-zu-Video-Workflow

Generieren Sie ein vollständiges Video aus einem Text-Prompt und einem Startbild. FLUX 3 erweitert Ihre Beschreibung automatisch zu einer zusammenhängenden Szene mit synchronisiertem Audio, Bewegung und Physik.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „FLUX 3 Video: Image to Video“ suchen

![FLUX 3 Bild-zu-Video-Eingabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/space_caravan.png)

## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Zur Vorlagenbibliothek gehen und nach `FLUX 3 Video` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/black-forest-labs/flux-3-video.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/black-forest-labs/flux-3-video)

[Flux 3 Max](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-3-max)[Flux Video Edit](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-video-edit)
