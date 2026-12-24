---
url: https://docs.comfy.org/de/tutorials/partner-nodes/creatify/boreal-h3/
title: Creatify Boreal-H3 in ComfyUI: 15-Sekunden-Videoads mit Ton, bis zu 2K - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:42.874538+00:00
---

# Creatify Boreal-H3 in ComfyUI: 15-Sekunden-Videoads mit Ton, bis zu 2K - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/creatify/boreal-h3/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
  * Gemeinsam genutzte Einstellungen aller drei Vorlagen
  * Creatify Boreal-H3: Text zu Video
  * Creatify Boreal-H3: Bild zu Video
  * Creatify Boreal-H3: Referenz auf Video
  * Weitere Creatify-Nodes



Creatify

# Creatify Boreal-H3 in ComfyUI: 15-Sekunden-Videoads mit Ton, bis zu 2K

Seite kopierenSeite kopieren

Videoads mit Creatify Boreal-H3 in ComfyUI: Text zu Video, Bild zu Video mit Start-/Endframe oder Referenz aus bis zu 12 Bildern, Videos und Audioclips.

Seite kopierenSeite kopieren

**Creatify Boreal-H3** ist das post-trainierte H3-Modell von Creatify für Videoanzeigen. Es erzeugt aus einem Prompt einen Clip mit synchronisiertem Ton, optional ausgehend von einem ersten Frame und optional auf einem letzten Frame endend, oder baut die Szene aus Referenzbildern, Referenzvideos und Referenzaudio auf. Das Modell läuft auf den Servern von Creatify über die Comfy API. Nichts wird heruntergeladen und keine lokale GPU wird verwendet; Sie benötigen ein Comfy-Konto mit Credits, und jeder Render wird nach Auflösung und Länge abgerechnet.

Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

Diese Nodes erfordern eine aktuelle ComfyUI-Version. Wenn sie im Node-Menü fehlen, [aktualisieren Sie ComfyUI](https://docs.comfy.org/de/installation/update_comfyui).

## Modell-Highlights

  * **Werbung standardmäßig** : Das Modell ist auf kommerziellem Filmmaterial nachtrainiert, und die Prompt-Umschreibung `ads` kann gesprochene Zeilen zu einem Skript hinzufügen
  * **Bild und Ton zusammen** : Ein Render liefert das Video mit Dialog, Atmosphäre oder Musik bereits auf der Tonspur
  * **Drei Zugänge** : über einen Prompt, über ein erstes Bild (mit optionalem letzten Bild) oder über Referenzmedien
  * **Bis zu 12 Referenzen** : neun Bilder, drei Videos und drei Audioclips in einem Prompt, jeweils per Name angesprochen
  * **Clips von 1 bis 15 Sekunden** : 1 bis 14 Sekunden bei 2k
  * **Drei Auflösungen** : 768p, 1088p und 2k



## Gemeinsam genutzte Einstellungen aller drei Vorlagen

  * **Auflösung** : `768p` (Standard), `1088p` oder `2k`
  * **Dauer** : 1 bis 15 Sekunden oder bis zu 14 Sekunden bei 2k. Die Vorlagen starten zwischen 5 und 8 Sekunden
  * **Seitenverhältnis** : `auto`, `16:9`, `9:16`, `1:1`, `4:3` oder `3:4`. Ein verbundenes erstes Bild erzwingt `auto`, weil das Video dem eigenen Seitenverhältnis dieses Bildes folgt
  * **Prompt-Verbesserung** : `auto` und `ads` schreiben den Prompt zu einer Videowerbung um und können gesprochene Zeilen hinzufügen, `general` schreibt ihn für jedes andere Video um, und `none` rendert den Prompt wie geschrieben. Alle drei Vorlagen bringen `none` mit
  * **Seed** : Der Node nutzt ihn nur, um zu entscheiden, ob erneut ausgeführt wird. Creatify wählt seine eigene Zufälligkeit, daher kann ein erneuter Lauf mit denselben Eingaben ein anderes Video ergeben



## Creatify Boreal-H3: Text zu Video

Folgen Sie zwei Darstellern von einem stillen Blick hinter die Bühne durch den roten Vorhang bis in ein ausverkauftes Opernhaus. Der Prompt enthält die gesamte Anzeige: Motiv, Handlung, Kamera und alle gesprochenen Dialogzeilen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Creatify Boreal-H3: Text to Video” suchen

Diese Vorlage erwartet keine Eingabedateien. Weisen Sie jeder Einstellung einen Zeitbereich innerhalb der von Ihnen festgelegten Dauer zu, wiederholen Sie die Details zu Garderobe und Set zwischen den Einstellungen und geben Sie an, was bei jedem Schnitt das Bild füllt. Lassen Sie beide Frame-Eingänge leer.

## Creatify Boreal-H3: Bild zu Video

Beginnen Sie mit einem Foto von zwei Freunden in einem Cabrio und schneiden Sie zu einer weitläufigen Ansicht der Riviera. Die Vorlage animiert das Bild und belässt `aspect_ratio` auf `auto`.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Template Library nach „Creatify Boreal-H3: Image to Video“ suchen

**Eingabematerialien**

## boreal_riviera.png

In das Startbild laden. Das erste Frame des Videos

Wenn Sie die Vorlage über die Template Library öffnen, wird die Datei für Sie geladen. Wenn Sie stattdessen die heruntergeladene JSON-Datei importieren, laden Sie `boreal_riviera.png` herunter und wählen Sie sie im Startbild-Node aus. Derselbe Node nimmt auch ein letztes Frame auf: Verbinden Sie beide, und die Bewegung läuft zwischen den beiden festen Bildern. Ein letztes Frame erfordert ein erstes Frame, und ein erstes Frame erfordert `aspect_ratio` auf `auto`. Beschreiben Sie zuerst, was sich bewegt, und dann, wie eine Einstellung zur nächsten übergeht.

## Creatify Boreal-H3: Referenz auf Video

Kombinieren Sie einen Leuchtturmwärter aus Filz und einen Laternenraum aus zwei Bildern in einer Stop-Motion-Szene. Referenzen leiten die Szene, ohne deren erstes oder letztes Frame festzulegen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Creatify Boreal-H3: Reference to Video“

**Eingabematerialien**

## boreal_keeper.png

Der Leuchtturmwärter aus Filz. Wird im Prompt als `@Image1` referenziert

## boreal_lens.png

Der Laternenraum. Wird im Prompt als `@Image2` referenziert

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, werden beide Dateien für Sie geladen. Wenn Sie stattdessen die heruntergeladene JSON importieren, laden Sie die beiden Dateien herunter und wählen Sie sie in den beiden Bild-Nodes aus. **Referenzen im Prompt benennen** Adressieren Sie jede Referenz nach Art und Nummer in der Reihenfolge der Verbindungen: `@Image1` bis `@Image9`, `@Video1` bis `@Video3` und `@Audio1` bis `@Audio3`. Der Node prüft den Prompt gegen das, was verbunden ist, und bricht mit einem Fehler ab, wenn ein Tag eine Eingabe nennt, die nicht vorhanden ist.

  * Mindestens ein Bild oder Video ist erforderlich. Insgesamt werden bis zu 12 Referenzen akzeptiert, davon bis zu 9 Bilder
  * Referenzvideos müssen jeweils mindestens 1 Sekunde lang sein, und insgesamt werden bis zu 15 Sekunden Referenzvideo abgerechnet. Ihr Ton wird übernommen, wenn der Prompt verlangt, ihn fortzuführen, und eine neue Zeile im Prompt ersetzt ihn
  * Referenz-Audio führt die Stimme, statt die Wörter vorzugeben, und Instrumentalmusik kann zum Soundtrack werden
  * `aspect_ratio` auf `auto` folgt dem ersten Referenzbild oder, wenn kein Bild verbunden ist, dem ersten Referenzvideo



## Weitere Creatify-Nodes

**Creatify Aurora 2.0 Avatar** verwandelt ein Foto zusammen mit einem Sprach- oder Gesangsclip in ein sprechendes oder singendes Video. Sowohl dieser Node als auch die Boreal-H3-Nodes werden auf der [Creatify-Übersichtsseite](https://docs.comfy.org/de/tutorials/partner-nodes/creatify/creatify-video) behandelt. Boreal-H3 rechnet nach Auflösung und Dauer ab, und verbundene Referenzen erhöhen die Kosten. Die aktuellen Credits finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/creatify/boreal-h3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/creatify/boreal-h3)

[Crystal Video Upscale](https://docs.comfy.org/de/tutorials/partner-nodes/clarityai/crystal-video-upscale)[Creatify](https://docs.comfy.org/de/tutorials/partner-nodes/creatify/creatify-video)
