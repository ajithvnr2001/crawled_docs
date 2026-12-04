---
url: https://docs.comfy.org/de/tutorials/partner-nodes/sonilo/video-to-music/
title: Sonilo in ComfyUI: Video zu Musik und Text zu Audio generieren - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:51.807022+00:00
---

# Sonilo in ComfyUI: Video zu Musik und Text zu Audio generieren - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/sonilo/video-to-music/

## Auf dieser Seite

Nach oben

  * Was Sonilo Video zu Musik besonders gut kann
  * Anwendungsfälle
  * Loslegen
    * Sonilo: Video-Soundtrack-Generierung
    * Sonilo: Musikgenerierung aus Text



Sonilo

# Sonilo in ComfyUI: Video zu Musik und Text zu Audio generieren

Seite kopierenSeite kopieren

Erzeugen Sie mit Sonilo Partner-Nodes in ComfyUI passende Soundtracks zu Ihrem Video, mit Video-zu-Musik- und Text-zu-Audio-Workflows.

Seite kopierenSeite kopieren

Sonilo ist ein KI-gestützter Video-zu-Musik-Dienst, der zu Ihrem Filmmaterial passende Soundtracks erzeugt. Er analysiert Bildinhalte, Tempo und emotionale Signale und erzeugt daraus Musik, die Frame für Frame an Ihre Timeline gekoppelt ist. Sie können die Musikgenerierung direkt aus Ihren ComfyUI-Node-Graphen heraus steuern, parallel zu Ihren bestehenden Workflows. Informationen zur Songgenerierung aus Songtexten finden Sie unter [Sonilo Music 1.5](https://docs.comfy.org/de/tutorials/partner-nodes/sonilo/music-1-5).

## Was Sonilo Video zu Musik besonders gut kann

  * **Ausrichtung von Länge, Tempo und Emotion** : Die Musik wird passend zur exakten Dauer, zum Tempo und zum emotionalen Verlauf Ihres Videos generiert, sodass die Soundtracks wirken, als wären sie eigens für den Inhalt komponiert.
  * **Sofortige Generierung** : Generieren Sie hochwertige Musik in voller Länge in Sekundenschnelle, was schnellere Iterationen und einen nahtlosen kreativen Workflow ermöglicht.
  * **Bereit für die kommerzielle Nutzung** : Alle generierten Musikstücke enthalten die Rechte zur kommerziellen Nutzung und sind damit ohne zusätzlichen Lizenzaufwand für professionelle Umgebungen, Marken- und Produktionsumgebungen bereit.



## Anwendungsfälle

  * **Werbe- und Kreativstudios** – Musik generieren, die zum Tempo von Produktvideos, Markenspots und Social Ads passt.
  * **Videoproduktionen und Postproduktionsstudios** – Die Soundtrack-Generierung für große Mengen an Filmmaterial automatisieren.
  * **VFX- und Motion-Graphics-Künstler** – Musik generieren, die sich Bild für Bild mit Ihren Visuals weiterentwickelt.
  * **Inhaltsersteller und Agenturen** – Plattformfertige Videos mit synchronisierter Musik in mehreren Formaten erstellen.
  * **Entwickler und Pipeline-Engineers** – Musikgenerierung direkt über ComfyUI in automatisierte Workflows integrieren.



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

## Loslegen

1

ComfyUI aktualisieren

Aktualisieren Sie ComfyUI auf die neueste Version oder verwenden Sie [Comfy Cloud](https://www.comfy.org/cloud).

2

Sonilo-Workflow finden

Öffnen Sie die **Workflow Library** , durchsuchen Sie die **Vorlagen** und suchen Sie nach „Sonilo“, um einen sofort einsatzbereiten Workflow zu finden.

3

Workflow ausführen

Verbinden Sie Ihre Videoquelle, aktualisieren Sie den Prompt und klicken Sie auf die Schaltfläche **Run** oder verwenden Sie `Ctrl(Cmd) + Enter`, um die Generierung zu starten.

### Sonilo: Video-Soundtrack-Generierung

Erzeugen Sie synchronisierte Soundtracks aus Videomaterial. Geben Sie ein Video ein, um Musik zu erzeugen, die zu dessen Tempo und emotionaler Stimmung passt. ![Vorschau des Workflows Sonilo: Video-Soundtrack-Generierung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_sonilo_v2m-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Sonilo: Video Soundtrack Generation” suchen

**Eingabematerialien** Laden Sie diese Datei in den zugehörigen `LoadVideo`-Node hoch:

## leopard_rider.mp4

`LoadVideo`-Node 705 · `leopard_rider.mp4`

  1. Laden Sie Ihr Video in den Eingabe-Node.
  2. (Optional) Fügen Sie einen Text-Prompt hinzu, um Stil oder Stimmung der generierten Musik zu steuern.
  3. Klicken Sie auf die Schaltfläche **Run** oder verwenden Sie die Tastenkombination `Ctrl(Cmd) + Enter`, um die Musikgenerierung zu starten.
  4. Das generierte Audio wird im Verzeichnis `ComfyUI/output/audio` gespeichert.



### Sonilo: Musikgenerierung aus Text

Erzeugen Sie hochwertige, produktionsreife Musik aus Text-Prompts. ![Vorschau des Workflows Sonilo: Musikgenerierung aus Text](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_sonilo_t2m-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Sonilo: Text to Music Generation” suchen

**Beispiel-Prompts:**

  * `Dreamy ambient electronic music, gentle rhythm, suitable for short videos`
  * `Futuristic electronic instrumental, sci-fi sense, ethereal and deep`
  * `Lazy jazz instrumental, saxophone, relaxing cafe atmosphere`


  1. Geben Sie Ihren Text-Prompt ein, der die Musik beschreibt, die Sie generieren möchten.
  2. Klicken Sie auf die Schaltfläche **Run** oder verwenden Sie die Tastenkombination `Ctrl(Cmd) + Enter`, um die Audiogenerierung zu starten.
  3. Das generierte Audio wird im Verzeichnis `ComfyUI/output/audio` gespeichert.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/sonilo/video-to-music.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/sonilo/video-to-music)

[Seed Audio 1 0](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seed-audio-1-0)[Music 1.5](https://docs.comfy.org/de/tutorials/partner-nodes/sonilo/music-1-5)
