---
url: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-5/
title: Seedance 2.5 - KI-Videogenerierung mit Audio - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:44.362967+00:00
---

# Seedance 2.5 - KI-Videogenerierung mit Audio - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-5/

## Auf dieser Seite

Nach oben

  * Was Seedance 2.5 besonders gut kann
  * Beispielausgaben
  * Verfügbare Workflows
    * Text zu Video (T2V)
    * Bild zu Video (I2V)
    * Erstes und letztes Frame zu Video (FLF2V)
    * Referenz zu Video (R2V)
    * Blockout zu Video
    * Videobearbeitung
    * Flash: schneller in 480p und 720p
    * Draft-Modus (480p-Vorschau, dann 1080p oder 4K als finales Ergebnis)
  * Loslegen



ByteDance

# Seedance 2.5 - KI-Videogenerierung mit Audio

Seite kopierenSeite kopieren

Erstellen Sie 30-Sekunden-Videos mit synchronem Audio, multimodaler Referenzsteuerung und präziser Bearbeitung mit Seedance 2.5 in ComfyUI

Seite kopierenSeite kopieren

Seedance 2.5 ist ByteDances Video-Kreationsmodell der neuen Generation und wurde am 31. Juli 2026 veröffentlicht. Aufbauend auf der einheitlichen multimodalen Architektur zur gemeinsamen Audio-Video-Generierung von Seedance 2.0 verlagert es den Schwerpunkt von der Erzeugung eines einzelnen Clips auf die Fertigstellung eines vollständigen kreativen Werks, mit großen Fortschritten bei langformatigem Storytelling, multimodaler Referenz und Bearbeitung. Das Modell erzeugt in einem einzigen Durchlauf bis zu 30 Sekunden hochwertiges Audio-Video, mit verbesserten Einstellungs- und Szenenwechseln für eine stärkere Kontinuität in längeren Videos. Es unterstützt mehrere Runden der Erweiterung, sodass Sie mehrminütige Inhalte mit einer konsistenten audiovisuellen Sprache aufbauen und eine vollständige Geschichte in einem Durchgang zum Leben erwecken können. Bild-, Audio- und Bewegungsqualität sind gegenüber der vorherigen Generation verbessert, was zu natürlicheren und ausgefeilteren Visuals führt.

## Was Seedance 2.5 besonders gut kann

  * **30-Sekunden-Generierung** : Erzeugt hochwertige 30-Sekunden-Audio-Video-Clips in einem einzigen Durchlauf mit mehrstufiger Erweiterung
  * **Audio-Video-Synchronisation** : Erzeugt Video und Audio gemeinsam, einschließlich Dialogen und lippensynchroner Sprache
  * **Vollständig überarbeitete multimodale Referenzierung** : Akzeptiert bis zu 30 Referenzbilder, 10 Videoclips und 10 Audioclips für Figurenkonsistenz, visuellen Stil und Steuerung des Bewegungsrhythmus
  * **3D-Blockout-Steuerung** : Ein Greybox-3D-Previz legt Kamerafahrt, Staging und Szenenfolge fest, während Referenzbilder Besetzung und Drehort bestimmen
  * **Präzises Bearbeiten** : Bietet Zeitstempel-genaue Steuerung für gezielte Änderungen an Video und Audio sowie Green-Screen- und referenzbasierte Bearbeitung
  * **Mehrstufige Erweiterung** : Verlängert Clips zu Inhalten von mehreren Minuten Länge mit konsistenter audiovisueller Sprache
  * **Flash-Tarif** : Eine schnellere und günstigere Seedance 2.5 Option, die 480p- und 720p-Clips mit bis zu 30 Sekunden rendert
  * **Vielseitige Einsatzzwecke** : Geeignet für Markenfilme, episodische Serien, E-Commerce-Inhalte, Produktpräsentationen und figurenzentrierte Kurzserien



## Beispielausgaben

Text zu Video: erzeugt einen 30-sekündigen filmischen Clip mit synchronem Ton und Musik: Bild zu Video: animiert ein einzelnes Bild zu einem 1080p-Clip mit Ton, Musik und Dialog:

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

Generieren Sie aus einem Text-Prompt ein 30-sekündiges cineastisches Video mit synchronem Ton und Musik. Der Node unterstützt Ausgabeauflösungen von 480p, 720p, 1080p und 4K.

## Text zu Video in der Cloud ausführen

Testen Sie den Text zu Video Workflow direkt auf Comfy Cloud.

## Text zu Video Workflow herunterladen

Laden Sie die Workflow-JSON herunter.

Eine eigene 1080p-Variante dieses Workflows ist ebenfalls verfügbar:

## 1080p Text zu Video in der Cloud ausführen

Testen Sie den 1080p Text zu Video Workflow direkt auf Comfy Cloud.

## 1080p Text zu Video Workflow herunterladen

Laden Sie die Workflow-JSON herunter.

### Bild zu Video (I2V)

Animieren Sie ein einzelnes Bild zu einem 1080p-Videoclip mit synchronisiertem Ton, Musik und Dialogen. Der Workflow unterstützt Clips bis zu 30 Sekunden in jedem Seitenverhältnis und verwendet ein einzelnes Bild als Eingabe.

## Bild zu Video in der Cloud ausführen

Testen Sie den Workflow für Bild zu Video direkt auf Comfy Cloud.

## Workflow für Bild zu Video herunterladen

Laden Sie das Workflow-JSON herunter.

### Erstes und letztes Frame zu Video (FLF2V)

Geben Sie ein Startframe und ein Endframe an, und Seedance 2.5 erzeugt die Bewegung und die Übergänge dazwischen und fixiert dabei beide Endpunkte. ![Vorschau des Seedance 2.5 FLF2V-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_5_flf2v-1.webp)

## FLF2V in Comfy Cloud ausführen

Testen Sie den First-Last-Frame-to-Video-Workflow direkt in Comfy Cloud.

## FLF2V-Workflow herunterladen

Laden Sie das Workflow-JSON herunter.

### Referenz zu Video (R2V)

Verwenden Sie Referenzbilder, Videoclips oder Audio, um die Konsistenz der Figuren, den visuellen Stil und den Bewegungsrhythmus in einer einzigen Ausgabe mit synchronisiertem Ton und lippensynchronisiertem Dialog zu steuern. ![Vorschau des Seedance 2.5 Referenz-zu-Video-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_5_r2v-1.webp)

## Referenz zu Video in der Cloud ausführen

Testen Sie den Referenz-zu-Video-Workflow sofort auf Comfy Cloud.

## Referenz-zu-Video-Workflow herunterladen

Laden Sie das Workflow-JSON herunter.

### Blockout zu Video

Geben Sie dem Modell ein Greybox-3D-Blockout, und es behält diese Kamerafahrt, das Staging und das Timing bei, während Referenzbilder Besetzung und Set bestimmen. Ein Blockout ist eine Low-Poly-Szene, die als schlichter, gleichmäßig beleuchteter Durchgang gerendert wird, meist aus Blender, Cinema 4D, Maya oder Unreal. Es legt fest, was ein Prompt nicht leisten kann: den Kamerapfad und die Objektivhöhe, wie Figuren ins Bild treten und es durchqueren, und wie lange jeder Beat dauert. Seedance 2.5 behandelt es als verbindlich für Kamera, Staging, Szenenfolge und Dauer und rendert dann das fertige Material darum herum. Damit wird die 3D-Szene zum Ort, an dem Sie die Einstellung inszenieren. Verschieben Sie eine Figur oder einen Kamera-Key im Layout, folgt die nächste Generierung, ohne dass Sie die Einstellungsbeschreibung neu schreiben. Ein Blockout kann auch mehrere Einstellungen samt ihren Schnitten enthalten, sodass eine einzige Generierung als geschnittene Sequenz zurückkommt. Der Prompt muss weiterhin zum Layout passen. Wenn eine Änderung einer Zeile im Prompt widerspricht, etwa einer Figur, die nun dorthin geht, wo sie laut Prompt stehen bleibt, ändern Sie diese Zeile mit. Community-Workflows nutzen dieses Setup für:

  * **Previz bis Final** : ein grobes Layout blocken und dann die fertige Einstellung mit echter Besetzung und echtem Set aus Referenzstills generieren
  * **Kamera-Replikation** : eine abgenommene Kamerafahrt einmal aufbauen und neue Figuren und Orte hineinsetzen
  * **Action und Choreografie** : Kampf-Beats, Tanz, Stunts und Massenbewegung in 3D ausarbeiten, wo das Timing exakt ist
  * **Mehreinstellungs-Sequenzen** : zuerst den Schnitt blocken und die Einstellungen dann in einem Durchgang generieren, damit Tempo und Kontinuität erhalten bleiben

![Vorschau des Seedance 2.5 Blockout-zu-Video-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_5_blockout_to_video-1.webp)

## Blockout-zu-Video-Workflow herunterladen

Laden Sie die Workflow-JSON herunter.

Verbinden Sie das Blockout mit `video_1` und je ein Bild pro Figur, Requisite oder Ort mit `image_1`, `image_2` und so weiter. Benennen Sie die Rolle jeder Referenz in den ersten Zeilen des Prompts und stellen Sie die Dauer dann auf die Länge des Blockouts ein, von 4 bis 30 Sekunden. Lassen Sie `auto_downscale` eingeschaltet, wenn ein Referenzvideo das Pixelbudget der gewählten Auflösung übersteigt. Halten Sie den Durchgang untexturiert und gleichmäßig beleuchtet, damit das Modell ihn als Layout liest und nicht als den Look der Einstellung. Überlassen Sie das Timing dem Blockout: zusätzliche Einstellungsbeschreibungen oder erneut genannte Zeitstempel im Prompt konkurrieren damit.

### Videobearbeitung

Bearbeiten Sie vorhandene Videoclips, indem Sie Änderungen in natürlicher Sprache beschreiben. Ersetzen Sie Objekte, tauschen Sie Hintergründe aus, ändern Sie Szenen oder übertragen Sie Stile, während die ursprüngliche Komposition und Bewegung erhalten bleiben. Sie können einen vorhandenen Clip auch vorwärts oder rückwärts verlängern. Verbinden Sie den Clip als Referenzvideo, setzen Sie die Option **task_type** auf **extend** und beschreiben Sie die Fortsetzung im Prompt, zum Beispiel “extend forward”, “extend backward” oder “continue”. Die Ausgabe enthält nur das neu generierte Segment in der von Ihnen festgelegten Dauer, und ihr Seitenverhältnis folgt dem Quellclip. ![Seedance 2.5 Video Editing Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_5_video_editing-1.webp)

## Video Editing in der Cloud ausführen

Testen Sie den Video Editing-Workflow sofort auf Comfy Cloud.

## Video Editing-Workflow herunterladen

Laden Sie die Workflow-JSON herunter.

### Flash: schneller in 480p und 720p

Seedance 2.5 Flash ist die schnellere und günstigere Variante desselben Modells. Es rendert 480p- und 720p-Clips mit bis zu 30 Sekunden und akzeptiert bis zu 10 Referenzbilder, 5 Referenzvideos und 5 Referenzaudioclips. Setzen Sie **model** in einem beliebigen Seedance 2.5 Node auf `Seedance 2.5 Flash` oder starten Sie mit einer der drei Flash-Vorlagen.

## Text to Video

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Seedance 2.5 Flash: Text to Video“.

## Image to Video

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Seedance 2.5 Flash: Image to Video“.

## Reference to Video

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Seedance 2.5 Flash: Reference to Video“.

### Draft-Modus (480p-Vorschau, dann 1080p oder 4K als finales Ergebnis)

Der Draft-Modus rendert zuerst eine kostengünstige 480p-Vorschau und erzeugt daraus anschließend das finale Ergebnis in 1080p oder 4K. Er gilt für die Workflows Text to Video, First-Last-Frame to Video und Reference to Video. Vorlagen, Beispiel-Eingänge und Tipps zum Workflow finden Sie unter [Seedance 2.5 Draft-Modus](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-5-draft).

## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Zur Vorlagen-Bibliothek wechseln und nach `Seedance 2.5` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/bytedance/seedance-2-5.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/bytedance/seedance-2-5)

[OmniHuman 2.0](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/omnihuman-2-0)[Seedance 2.5 Draft](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/seedance-2-5-draft)
