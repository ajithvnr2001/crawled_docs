---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-6/
title: Seedance 2.6 - KI-Videogenerierung mit nativem 4K - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-19T13:00:20.004513+00:00
---

# Seedance 2.6 - KI-Videogenerierung mit nativem 4K - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-6/

## Auf dieser Seite

Nach oben

  * Was Seedance 2.6 gut kann
  * Verfügbare Workflows
    * Text zu Video (T2V)
    * Bild zu Video (I2V)
    * Referenz zu Video (R2V)
    * Video bearbeiten und verlängern
  * Loslegen



ByteDance

# Seedance 2.6 - KI-Videogenerierung mit nativem 4K

Seite kopierenSeite kopieren

Generieren Sie 30-Sekunden-Clips mit synchronem Audio, nativem 4K, multimodalen Referenzen und Videobearbeitung mit Seedance 2.6 in ComfyUI

Seite kopierenSeite kopieren

Seedance 2.6 ist ByteDances Modell zur Videoerstellung, das am 16. Dezember 2026 vorgestellt wurde. Im Vergleich zu Seedance 2.5 stellt es schnelle Action überzeugender dar, liefert eine ausgefeiltere Bildqualität und folgt Prompts präziser. Es erzeugt Clips von bis zu 30 Sekunden in einem einzigen Durchlauf, mit synchronisiertem Audio, in 720p, 1080p oder nativem 4K.

## Was Seedance 2.6 gut kann

  * **Leistung bei schnellen Bewegungen** : Stellt schnelle Actionszenen überzeugender dar als Seedance 2.5
  * **Visuelle Qualität** : Erzeugt ausgefeiltere visuelle Ergebnisse
  * **Prompt-Treue** : Befolgt Prompts präziser, einschließlich Reihenfolge und Zeitpunkt der Aktionen
  * **Natives 4K** : Gibt Video in 720p, 1080p oder nativem 4K mit 24 fps aus
  * **Audio-Video-Synchronisation** : Erzeugt Bild und Ton gemeinsam, Audio ist standardmäßig aktiviert
  * **Multimodale Referenzierung** : Akzeptiert bis zu 30 Referenzbilder, 10 Videoclips und 10 Audioclips in einer Anfrage
  * **Bearbeitung und Erweiterung** : Bearbeitet einen vorhandenen Clip oder erweitert ihn per Prompt vorwärts oder rückwärts
  * **Dauer** : Clips von 4 bis 30 Sekunden in einer einzelnen Generierung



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

## Verfügbare Workflows

### Text zu Video (T2V)

Generieren Sie einen Clip allein aus einem Prompt, in 720p, 1080p oder 4K, mit synchronisiertem Ton und Musik.

## Text zu Video in der Cloud ausführen

Testen Sie den Text-zu-Video-Workflow sofort auf Comfy Cloud.

## Text-zu-Video-Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Template Library nach „Seedance 2.6: Text to Video“.

  1. Schreiben Sie die Einstellung in **prompt**. Gesprochene Zeilen kommen in doppelte Anführungszeichen, um den generierten Dialog zu steuern
  2. Stellen Sie `resolution` auf `720p`, `1080p` oder `4k` ein, wählen Sie dann `ratio` (`16:9` als Standard, `adaptive` verfügbar) und `duration` von 4 bis 30 Sekunden
  3. Behalten Sie `generate_audio` aktiviert, um Ton mit dem Bild zu rendern, und klicken Sie dann auf **Queue**



### Bild zu Video (I2V)

Animieren Sie ein Bild zu einer bewegten Aufnahme. Der Workflow verwendet **ByteDance Seedance 2.6 First-Last-Frame to Video** mit dem Bild als Startframe. Der Node akzeptiert außerdem ein optionales letztes Frame, um beide Enden der Aufnahme festzulegen, und die Ausgabe behält das Seitenverhältnis des ersten Frames bei.

## Bild zu Video in der Cloud ausführen

Testen Sie den Bild-zu-Video-Workflow sofort auf Comfy Cloud.

## Bild-zu-Video-Workflow herunterladen

Laden Sie das JSON herunter oder suchen Sie in der Template Library nach „Seedance 2.6: Image to Video“.

  1. Laden Sie das Bild in `first_frame`. Verbinden Sie ein zweites Bild mit `last_frame`, wenn die Aufnahme auf einem bestimmten Frame enden soll
  2. Beschreiben Sie Bewegung, Kamera und Ton in **prompt**. Der Node hat kein `ratio`-Widget: Er sendet `adaptive`, sodass die Ausgabe dem Seitenverhältnis des ersten Frames folgt
  3. Wählen Sie `resolution` und `duration` aus und klicken Sie dann auf **Queue**



### Referenz zu Video (R2V)

Steuern Sie einen neuen Clip mit Referenzmedien. Bilder liefern Subjekte, Requisiten und Schauplätze, ein Clip liefert seine Bewegung oder Kameraführung, und Audio bestimmt die Stimme oder die Musik. Die Ausgabe enthält synchronisierten Ton und lippensynchronen Dialog.

## Referenz-zu-Video auf Comfy Cloud ausführen

Testen Sie den Referenz-zu-Video-Workflow sofort auf Comfy Cloud.

## Referenz-zu-Video-Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „Seedance 2.6: Reference to Video“.

  1. Verbinden Sie Referenzmedien mit den Gruppen **reference_images** , **reference_videos** und **reference_audios**. Eine Anfrage umfasst bis zu 30 Bilder, 10 Videos und 10 Audioclips. Jedes Referenzvideo ist 2 bis 30 Sekunden lang, und die Gesamtdauer der Referenzvideos liegt, wie die Gesamtdauer des Referenzaudios, bei höchstens 30 Sekunden
  2. Beziehen Sie sich im Prompt namentlich auf jede Referenz: `@image1` ist der erste Bildplatz, `@image2` der zweite, `@video1` der erste Clip und `@audio1` das erste Audio
  3. Behalten Sie `task_type` auf `reference`, um einen neuen Clip zu generieren. Belassen Sie `auto_downscale` aktiviert, damit ein Referenzclip, der das Pixelbudget der ausgewählten Auflösung überschreitet, skaliert wird, statt abgelehnt zu werden
  4. Wählen Sie `resolution`, `ratio` und `duration` aus und klicken Sie dann auf **Queue**



### Video bearbeiten und verlängern

Bearbeiten Sie einen vorhandenen Clip, indem Sie die Änderung in natürlicher Sprache beschreiben. Ersetzen Sie ein Motiv, fügen Sie Objekte hinzu oder entfernen Sie welche, oder ändern Sie einen Teil des Bildbereichs. Sie können einen Clip auch vorwärts oder rückwärts verlängern. Der Workflow verwendet **ByteDance Seedance 2.6 Reference to Video** mit `task_type` auf `edit` gesetzt.

## Video Editing in Comfy Cloud ausführen

Probieren Sie den Video Editing Workflow sofort auf Comfy Cloud aus.

## Video Editing Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Seedance 2.6: Video Editing“.

  1. Verbinden Sie den zu bearbeitenden Clip mit **reference_videos** und alle Bilder, Clips oder Audioinhalte, aus denen er schöpfen soll, mit den Referenzgruppen. Nennen Sie sie im Prompt, zum Beispiel `@video1` für den Quell-Clip und `@image1` für die Ersatzfigur
  2. Behalten Sie `task_type` auf `edit`. Der bearbeitete Clip muss 4 bis 30 Sekunden lang sein, und die Ausgabe behält seine Länge und sein Seitenverhältnis, daher werden `duration` und `ratio` ignoriert
  3. Um einen Clip stattdessen zu verlängern, setzen Sie `task_type` auf `extend` und schreiben Sie „extend forward“, „extend backward“ oder „continue“ in den Prompt. Die Ausgabe enthält nur das neu generierte Segment in der von Ihnen festgelegten Dauer, und ihr Seitenverhältnis folgt dem Quell-Clip
  4. Wählen Sie `resolution` (720p, 1080p oder 4k) und klicken Sie dann auf **Queue**

Jeder `task_type`-Wert außer `auto` wird beim Absenden der Aufgabe validiert, sodass eine unpassende Einstellung fehlschlägt, bevor die Generierung beginnt. Bei `auto` liest das Modell die Aufgabe aus dem Prompt und den Eingaben, und eine Einstellung, die dieser Auslegung widerspricht, schlägt erst nach Beginn der Generierung fehl.

## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren (0.49.3 oder später)
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `Seedance 2.6`



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bytedance/seedance-2-6.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bytedance/seedance-2-6)

[OmniHuman 2.0](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/omnihuman-2-0)[Seedance 2 5](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-5)
