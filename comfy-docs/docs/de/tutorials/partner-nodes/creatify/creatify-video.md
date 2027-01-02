---
url: https://docs.comfy.org/de/tutorials/partner-nodes/creatify/creatify-video/
title: Creatify in ComfyUI: Boreal-H3 Videoanzeigen und Aurora 2.0 Avatare - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:24.716698+00:00
---

# Creatify in ComfyUI: Boreal-H3 Videoanzeigen und Aurora 2.0 Avatare - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/creatify/creatify-video/

## Auf dieser Seite

Nach oben

  * Boreal-H3: Text zu Video
  * Boreal-H3: Referenz zu Video
  * Aurora 2.0: Avatar
  * API-Referenz



Creatify

# Creatify in ComfyUI: Boreal-H3 Videoanzeigen und Aurora 2.0 Avatare

Seite kopierenSeite kopieren

Nutzen Sie Creatify in ComfyUI über drei Partner-Nodes: Boreal-H3 Text, Frame und Referenz zu Video bis 2k sowie Aurora 2.0 sprechende und singende Porträts.

Seite kopierenSeite kopieren

Creatify ist eine KI-Plattform für Videowerbung. Drei Partner-Nodes bringen zwei seiner Modelle in ComfyUI: **Boreal-H3** , ein H3-Modell, das für Videowerbung nachtrainiert wurde, und **Aurora 2.0** , das aus einem Foto plus einem Sprach- oder Gesangsclip ein sprechendes oder singendes Video erzeugt. Die drei Workflows von Boreal-H3 haben eine eigene Seite: [Creatify Boreal-H3](https://docs.comfy.org/de/tutorials/partner-nodes/creatify/boreal-h3). Alle drei laufen über die Comfy API auf den Servern von Creatify. Es wird nichts heruntergeladen und keine lokale GPU verwendet; Sie benötigen ein Comfy-Konto mit Credits. Jedes Rendering wird nach Auflösung und Länge abgerechnet.

Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

Diese Nodes benötigen eine aktuelle ComfyUI-Version. Wenn sie im Node-Menü fehlen, [ComfyUI aktualisieren](https://docs.comfy.org/de/installation/update_comfyui).

## Boreal-H3: Text zu Video

Fügen Sie den Node **Creatify Boreal-H3 Video** hinzu und beschreiben Sie im Prompt die Werbeanzeige: Motiv, Aktion, Kamera und alle gesprochenen Zeilen. Die Auflösung beträgt 768p (Standard), 1088p oder 2k, und Clips dauern 1 bis 15 Sekunden bzw. 14 Sekunden bei 2k. `prompt_enhancement` formuliert Ihren Prompt in die Form um, mit der das Modell am besten arbeitet. `auto` und `ads` schreiben ihn als Videowerbung um und können gesprochene Zeilen hinzufügen, `general` schreibt ihn für jedes andere Video um, und `none` gibt ihn wie geschrieben wieder. Verbinden Sie ein erstes Frame, um es zu animieren, oder ein erstes und ein letztes Frame, um auf einem gewählten Bild zu enden. Ein erstes Frame setzt `aspect_ratio` zwingend auf `auto`, weil das Video dem Seitenverhältnis des Bildes selbst folgt.

## Boreal-H3: Referenz zu Video

Fügen Sie den **Creatify Boreal-H3 Reference to Video** Node hinzu, um die Szene anhand von Referenzmedien aufzubauen. Benennen Sie jede Referenz im Prompt als `@Image1` bis `@Image9`, `@Video1` bis `@Video3` oder `@Audio1` bis `@Audio3`, in der Reihenfolge der Verbindungen.

  * Mindestens ein Bild oder Video ist erforderlich. Insgesamt werden bis zu 12 Referenzen akzeptiert.
  * Referenzvideos benötigen jeweils mindestens 1 Sekunde und werden zusammen für bis zu 15 Sekunden abgerechnet. Ihr Ton wird übernommen, wenn der Prompt darum bittet, ihn fortzuführen; eine neue Zeile im Prompt ersetzt ihn.
  * Referenz-Audio lenkt die Stimme, statt die Wörter vorzugeben, und instrumentale Musik kann zum Soundtrack werden.
  * `aspect_ratio` auf `auto` folgt dem ersten Referenzbild oder dem ersten Referenzvideo, wenn kein Bild verbunden ist.



## Aurora 2.0: Avatar

Fügen Sie den Node **Creatify Aurora 2.0 Avatar** hinzu und laden Sie ein Porträt und einen Sprach- oder Gesangsclip. Das Video ist so lang wie das Audio und behält das Audio unverändert bei.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Creatify Aurora 2.0: Talking Avatar“ suchen

**Eingabematerialien**

## glitter_girl_portrait.png

Porträt von vorne. Das Video behält sein Seitenverhältnis bei

## glitter_girl_speech.flac

10 Sekunden langer Sprachclip. Das Video ist genau so lang

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, werden beide Dateien für Sie geladen. Wenn Sie stattdessen das heruntergeladene JSON importieren, laden Sie die beiden Dateien herunter und wählen Sie sie in den Bild- und Audio-Nodes aus.

  * Das Foto benötigt mindestens 256 Pixel an jeder Seite und ein Seitenverhältnis zwischen 1:4 und 4:1. Das Video behält dieses Seitenverhältnis bei.
  * Audio ist bis zu 60 Sekunden lang, bei 2k bis zu 14 Sekunden; verwenden Sie daher 1080p für längere Clips.
  * Die Auflösung ist 480p, 720p (Standard), 1080p oder 2k.
  * `text_prompt` ist optional und kann Szene, Kamera, Beleuchtung, Ausdruck oder Bewegung beschreiben.

Aurora 2.0 rechnet pro Sekunde Audio ab. Die Ausgabe ist nicht reproduzierbar: `seed` entscheidet nur, ob der Node erneut ausgeführt wird.

## API-Referenz

Die Nodes entsprechen den Creatify-API-Endpunkten: [Boreal-H3](https://docs.creatify.ai/api-documentation/boreal/model-boreal-h3) und [Aurora 2.0](https://docs.creatify.ai/api-documentation/aurora/model-aurora-2).

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/creatify/creatify-video.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/creatify/creatify-video)

[Creatify Boreal-H3](https://docs.comfy.org/de/tutorials/partner-nodes/creatify/boreal-h3)[Recast Pro](https://docs.comfy.org/de/tutorials/partner-nodes/fal/recast-pro)
