---
url: https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3-max-editing/
title: MiniMax H3 Max Editing in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:24.615507+00:00
---

# MiniMax H3 Max Editing in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3-max-editing/

## Auf dieser Seite

Nach oben

  * MiniMax H3 Max: Cast Swap
  * MiniMax H3 Max: Seitenverhältnis neu einrahmen
  * MiniMax H3 Max: Lip Sync
  * MiniMax H3 Max Nodes zum Bearbeiten



MiniMax

# MiniMax H3 Max Editing in ComfyUI

Seite kopierenSeite kopieren

Darsteller tauschen, Bildausschnitt ändern, Szenen verlängern oder einfügen, Lip-Sync und Kamera-Orbit in bestehenden Clips mit den H3 Max Editing API-Nodes.

Seite kopierenSeite kopieren

Sechs MiniMax H3 Max Editing-Nodes nehmen ein Video oder ein Standbild als Ausgangspunkt und bearbeiten dieses Material. Sie laufen wie die anderen H3 API-Nodes über Ihr Comfy API-Konto und wurden in ComfyUI 0.44.0 hinzugefügt. Vier davon werden mit Workflow-Vorlagen ausgeliefert: **Cast Swap** (`api_minimax_h3_max_recast`), **Aspect Ratio Reframe** (`api_minimax_h3_max_reframe`), **Lip Sync** (`api_minimax_h3_max_lipsync`) und **Camera Control** (`api_minimax_h3_max_camera_control`). Die anderen beiden finden Sie in der Node-Bibliothek unter **Partner Nodes > video > MiniMax** und können direkt in Ihren eigenen Workflow eingesetzt werden. Die ersten drei werden unten beschrieben; die [Camera Control-Vorlage](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_minimax_h3_max_camera_control.json) lässt ein Standbild umkreisen und legt eine Musikspur unter den Clip. Zur Generierung mit MiniMax H3, H3 Max und H3 Max Turbo lesen Sie [MiniMax H3 API-Videogenerierung](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3).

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

## MiniMax H3 Max: Cast Swap

Ersetzen Sie die Personen in einem fertigen Clip ohne Neuaufnahme: Der Node behält Bewegung, Bildausschnitt, Schnitte und das Original-Audio bei und erzeugt die neuen Personen aus Ihren Referenzfotos.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Cast Swap: MiniMax H3 Max“ suchen

## Quellclip: ad_video_demo.mp4

Quellclip für den Workflow, oder verwenden Sie Ihren eigenen.

## Ersatzperson: woman_in_red.png

Referenzfoto der neuen Person, oder verwenden Sie Ihr eigenes.

Laden Sie Ihren eigenen Clip und verbinden Sie ein bis vier Fotos, eines pro neuer Person. Standardmäßig ersetzen die Fotos die Hauptpersonen im Clip von links nach rechts, verbinden Sie sie also in der Reihenfolge, die Sie möchten. Der Prompt ist optional: Benennen Sie die Fotos als `@Image1` bis `@Image4` und geben Sie an, wer zu wem wird, sowie alles, was gleich bleiben muss.

  * **Quellclip** : 5 bis 30 Sekunden, wobei keine einzelne Einstellung länger als 15 Sekunden sein darf, und ein Seitenverhältnis zwischen 0.4 und 2.5
  * **Referenzfotos** : mindestens 256 x 256 Pixel, bis zu vier
  * **Auflösung** : 768P oder 1080P
  * **Enhance realism** : standardmäßig aus. Aktivieren Sie es für eine natürlichere Hauttextur und eine bessere Einbindung in die Szene



## MiniMax H3 Max: Seitenverhältnis neu einrahmen

Passen Sie einen Clip in ein anderes Seitenverhältnis ein, ohne das Motiv zu beschneiden. Die Quelle behält ihre Position, ihr Timing und ihr Audio auf dem neuen Canvas, und das Modell generiert das umgebende Bild.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Aspect Ratio Reframe: MiniMax H3 Max“ suchen

## Quellclip: futurist_pilot.mp4

Quellclip für den Workflow, oder verwenden Sie Ihren eigenen.

Die mitgelieferte Demo verwandelt einen vertikalen Hochformat-Clip in einen 16:9-Rahmen. Laden Sie Ihren eigenen Clip, wählen Sie das Ziel-Seitenverhältnis und die Auflösung und beschreiben Sie mit dem Prompt, was den neuen Bereich füllt, zum Beispiel indem der Hintergrund fortgesetzt wird, der bereits beidseitig hinter dem Motiv liegt.

  * **Quellclip** : 0.5 bis 300 Sekunden
  * **Seitenverhältnis** : 16:9, 9:16, 1:1, 4:3, 3:4, 21:9 oder 9:21
  * **Auflösung** : 480P, 768P oder 1080P



## MiniMax H3 Max: Lip Sync

Lassen Sie ein Standbild sprechen. Verbinden Sie ein Bild und eine Audiospur, und der Node animiert den Mund passend zum Audio, während der Rest des Bildes unverändert bleibt. Der Clip ist genau so lang wie das Audio.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder nach „Lip Sync: MiniMax H3 Max“ in der Vorlagenbibliothek suchen

## Porträt: api_minimax_h3_max_lipsync_input.png

Porträt zum Animieren oder verwenden Sie Ihr eigenes.

## Audiospur: api_minimax_h3_max_lipsync_audio.mp3

Audio, dem der Mund folgt, oder verwenden Sie Ihr eigenes.

Die Vorlage aktiviert `transcription`, daher wird das Audio zuerst transkribiert und die Mundformen folgen den Wörtern. Laden Sie Ihr eigenes Porträt und Ihren eigenen Audioclip, um das mitgelieferte Paar zu ersetzen.

  * **Porträt** : mindestens 256 x 256 Pixel, Seitenverhältnis zwischen 0,4 und 2,5
  * **Audio** : 5 bis 899 Sekunden. Ein kürzerer Clip wird vor der Generierung abgelehnt
  * **Auflösung** : 480P, 768P (Standard), 1080P oder 2K. Die Ausgabe behält das unterstützte Seitenverhältnis bei, das dem Bild am nächsten liegt



## MiniMax H3 Max Nodes zum Bearbeiten

Node| Funktion| Ausgangsmedien  
---|---|---  
**MiniMax H3 Max Recast**|  Ersetzt die Personen in einem Video durch Personen aus Referenzfotos und behält Bewegung, Kamera, Schnitte und Ton der Quelle bei| Video mit 5-30 Sekunden, 1-4 Fotos  
**MiniMax H3 Max Extend Video**|  Setzt ein Video mit neuem, im Prompt beschriebenem Material fort| Video mit 1.625-60 Sekunden, auf H3 Max oder H3 Max Turbo  
**MiniMax H3 Max Reframe Video**|  Passt ein Video in ein neues Seitenverhältnis ein und generiert die Fläche darum herum, wobei Timing und Ton erhalten bleiben| Video mit 0.5-300 Sekunden  
**MiniMax H3 Max Insert Video**|  Ersetzt den Abschnitt zwischen zwei Zeitstempeln durch eine neu generierte Szene| Video bis 60 Sekunden, plus Start- und Fortsetzungszeit  
**MiniMax H3 Max Lip Sync**|  Animiert ein Standbild, sodass der Mund einer Audiospur folgt| Ein Bild, 5-899 Sekunden Audio  
**MiniMax H3 Max Camera Control**|  Lässt die Kamera im Kreis um das Motiv in einem Standbild kreisen| Ein Bild, plus Endwinkel und Abstand  
  
In den Prompts für Recast, Extend Video und Insert Video verweisen Sie auf verbundene Referenzen als `@Image1`, `@Video1` oder `@Audio1`, nummeriert in Verbindungsreihenfolge. Recast prüft `@Image`-Tags, Extend Video `@Audio`-Tags und Insert Video `@Image`\- und `@Video`-Tags; ein Tag einer geprüften Art, das über die verbundenen Referenzen dieser Art hinauszeigt, stoppt den Lauf mit einem Fehler, andere Arten werden unverändert durchgereicht. Der Generierungs-Node [Reference to Video](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3#minimax-h3-referenz-zu-video) löst alle drei auf. Preise pro Node und Auflösung finden Sie in der [Minimax-Preistabelle](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/minimax/minimax-h3-max-editing.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/minimax/minimax-h3-max-editing)

[Minimax H3](https://docs.comfy.org/de/tutorials/partner-nodes/minimax/minimax-h3)[Moonvalley Marey](https://docs.comfy.org/de/tutorials/partner-nodes/moonvalley/moonvalley-video-generation)
