---
url: https://docs.comfy.org/de/tutorials/partner-nodes/meta/muse-video-2/
title: Muse Video 2.0 in ComfyUI: KI-Videogenerierung mit Audio bis 30 Sekunden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:43.397166+00:00
---

# Muse Video 2.0 in ComfyUI: KI-Videogenerierung mit Audio bis 30 Sekunden - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/meta/muse-video-2/

## Auf dieser Seite

Nach oben

  * Wofür Muse Video 2.0 sich eignet
  * Verwenden
  * Workflows
    * Muse Video 2.0: Text zu Video
    * Muse Video 2.0: Bild zu Video
    * Muse Video 2.0: Video bearbeiten
    * Muse Video 2.0: Video verlängern



Meta

# Muse Video 2.0 in ComfyUI: KI-Videogenerierung mit Audio bis 30 Sekunden

Seite kopierenSeite kopieren

Muse Video 2.0 von Meta in ComfyUI: Text-zu-Video und Bild-zu-Video mit generiertem Audio (4 bis 30 Sekunden) sowie Videobearbeitung und -erweiterung.

Seite kopierenSeite kopieren

Meta Muse Video 2.0 ist Metas Videomodell und in ComfyUI über drei Partner-Nodes verfügbar: `Meta Muse Video` für Text zu Video und Bild zu Video, `Meta Muse Video Edit` zum Bearbeiten oder Neugestalten von vorhandenem Videomaterial sowie `Meta Muse Video Extend` zum Fortsetzen eines Clips. Jeder Node enthält einen `model`-Selector, der auf `muse-video-2.0` gesetzt ist. Das Modell erzeugt Video mit Audio, und der Prompt steuert auch den Ton.

## Wofür Muse Video 2.0 sich eignet

  * **Video mit Ton aus einem einzigen Prompt** : beschreiben Sie Motiv, Bewegung, Kamerawinkel und gewünschtes Audio in einem einzigen Prompt
  * **4 bis 30 Sekunden pro Durchlauf** : `duration` akzeptiert Werte von 4 bis 30 Sekunden, und der Standardwert des Nodes liegt bei 10
  * **Text-zu-Video und Bild-zu-Video im selben Node** : Verbinden Sie ein Referenzbild, und es wird zum Startbild. Ein Bild legt das erste Bild fest, weitere Bilder dienen als Referenzen, insgesamt bis zu 20
  * **Sechs Seitenverhältnisse** : 16:9, 9:16, 4:3, 3:4, 1:1 und 21:9
  * **Bestehendes Filmmaterial bearbeiten** : Benennen Sie einen Clip als `@Video1` und beschreiben Sie die Änderung, und das Modell behält die Bewegung, die Kamerabewegung und das Audio bei, die Sie beibehalten möchten
  * **Referenzaudio** : bis zu 5 Referenzaudioclips in den Nodes zum Generieren und Bearbeiten, die Sie im Prompt als `@Audio1`, `@Audio2` und so weiter ansprechen



## Verwenden

Die Vorlagen sind Cloud-API-Vorlagen: Sie benötigen ein Comfy-Konto mit Credits, laden keine Modelldateien herunter und erfordern ComfyUI 0.49.4 oder neuer. Video wird pro Sekunde generierten Videos abgerechnet, die Nodes zum Bearbeiten und Verlängern werden zusätzlich pro Sekunde Eingabevideo abgerechnet. Die Preise pro Modell finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing), die Anzahl gleichzeitiger Anfragen unter [Parallelitätslimits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits).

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

## Workflows

### Muse Video 2.0: Text zu Video

Generieren Sie eine Aufnahme mit Ton aus einem Prompt. Der Beispiel-Prompt beschreibt eine durchgehende Kamerafahrt eines roten Wasserflugzeugs, das von einem Alpensee abhebt, wobei Motorengeräusch und aufspritzendes Wasser im Prompt beschrieben werden.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „Muse Video 2.0: Text to Video“ suchen

Es werden keine Eingabedateien benötigt. Schreiben Sie den Prompt, legen Sie `duration` und `ratio` fest und führen Sie dann den Workflow aus.

### Muse Video 2.0: Bild zu Video

Animieren Sie ein Standbild. Das erste Bild wird zum Startframe, und der Prompt beschreibt, was sich bewegt, während das Modell die Aufnahme fortsetzt, hier ein Wal, der über die Kamera hinweg durch eine versunkene Stadt zieht. **Eingabematerialien**

## Eingabebild: pelagic_avenue.png

Ein Buckelwal steigt, von unten gesehen, durch eine versunkene Stadtstraße aus leuchtenden Wolkenkratzern auf

Wenn Sie die Vorlage in der Template Library öffnen, wird das Bild für Sie geladen; wenn Sie das heruntergeladene JSON importieren, laden Sie `pelagic_avenue.png` herunter und wählen Sie es im Node `LoadImage` aus.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „Muse Video 2.0: Image to Video“ suchen

Legen Sie `ratio` passend zum Ausgangsbild fest. Zusätzliche Bilder, die am selben Node verbunden sind, dienen als Referenzen, die im Prompt genannt werden, und der Beispiel-Prompt bezeichnet sein Bild als `@Image1`.

### Muse Video 2.0: Video bearbeiten

Bearbeiten Sie vorhandenes Filmmaterial mit einer Anweisung, wobei die Bewegung erhalten bleibt. Im Beispiel wird die orangefarbene Katze durch einen weißen Tiger ersetzt, und es wird verlangt, dass Pfotenstellung, Gehgeschwindigkeit, Bildausschnitt, Kamerabewegung und Audio unverändert bleiben. **Eingabematerialien**

## Eingabevideo: muse_ginger_cat.mp4

Eine orangefarbene Katze, die eine sonnendurchflutete kobaltblaue Gasse entlanggeht

Wenn Sie die Vorlage in der Template Library öffnen, wird der Clip für Sie geladen; wenn Sie das heruntergeladene JSON importieren, laden Sie `muse_ginger_cat.mp4` herunter und wählen Sie ihn im Node `LoadVideo` aus.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „Muse Video 2.0: Video Editing“ suchen

Bis zu 5 Clips können verbunden werden, benannt als `@Video1`, `@Video2` und so weiter. Jeder Eingabeclip muss 24 fps bei 1280x720, 720x1280, 960x720, 720x960, 720x720 oder 1680x720 haben, mindestens 4 Sekunden lang und höchstens 50 MB groß sein, wobei alle Eingaben zusammen innerhalb von 30 Sekunden liegen müssen.

### Muse Video 2.0: Video verlängern

Setzen Sie einen Clip ab seinem letzten Frame fort. Das Beispiel verlängert einen fünfsekündigen Pfingstrosen-Zeitraffer, sodass sich die Blüte vollständig öffnet und eine Honigbiene auf den Staubgefäßen landet. **Eingabematerialien**

## Eingabevideo: muse_peony_bud.mp4

Eine korallenrosa Pfingstrose in Knospe vor einem dunkelgrünen Hintergrund

Wenn Sie die Vorlage in der Template Library öffnen, wird der Clip für Sie geladen; wenn Sie das heruntergeladene JSON importieren, laden Sie `muse_peony_bud.mp4` herunter und wählen Sie ihn im Node `LoadVideo` aus.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „Muse Video 2.0: Video Extend“ suchen

`duration` ist die Länge des hinzugefügten Abschnitts, nicht die Länge des fertigen Clips, und der Node gibt nur die Fortsetzung zurück. Fügen Sie diese mit dem Originalclip zusammen, wenn Sie eine durchgehende Datei wünschen. Der Eingabeclip folgt denselben Grenzwerten von 24 fps, Größe, 4 Sekunden und 50 MB wie der Workflow zum Bearbeiten.

Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/meta/muse-video-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/meta/muse-video-2)

[Luma Image to Video](https://docs.comfy.org/de/tutorials/partner-nodes/luma/luma-image-to-video)[MiniMax (Hailuo)](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/overview)
