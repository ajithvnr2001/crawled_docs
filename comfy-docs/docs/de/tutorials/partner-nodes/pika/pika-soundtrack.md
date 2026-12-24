---
url: https://docs.comfy.org/de/tutorials/partner-nodes/pika/pika-soundtrack/
title: Pika Soundtrack in ComfyUI: KI-Soundtracks f\u00fcr ein 10-Minuten-Video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:43.223316+00:00
---

# Pika Soundtrack in ComfyUI: KI-Soundtracks für ein 10-Minuten-Video - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/pika/pika-soundtrack/

## Auf dieser Seite

Nach oben

  * Modellhighlights
  * Pika: Video zu Soundtrack
  * Loslegen
  * Weitere Pika-Audio-Nodes



Pika

# Pika Soundtrack in ComfyUI: KI-Soundtracks für ein 10-Minuten-Video

Seite kopierenSeite kopieren

Ersetzen Sie das Audio eines Videos bis 10 Minuten mit einem Pika Soundtrack: Atmosphäre, Soundeffekte und Musik beschreiben oder Pika das Bild lesen lassen.

Seite kopierenSeite kopieren

**Pika Soundtrack** versieht einen stummen Clip mit einer Tonspur, die auf das Geschehen auf dem Bildschirm abgestimmt ist. Bild und Länge bleiben erhalten, und die gesamte Audiospur wird ersetzt, sodass jeglicher Dialog aus der Quelle entfällt. Es handelt sich um einen Cloud-API-Node: Er benötigt ein Comfy-Konto mit Credits und lädt keine Modelldateien lokal herunter.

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

## Modellhighlights

  * **Ton, der dem Bild folgt** : Das Modell liest die Frames, sodass Schritte auf Stufen und Flügelschläge auf dem Vogel landen
  * **Mehrschichtig in einer Anweisung** : Fordern Sie Atmosphäre, punktuelle Effekte und Musik im selben Prompt an, und sie kommen bereits miteinander gemischt an
  * **Funktioniert ohne Prompt** : Lassen Sie `instruction` leer, und der Node leitet das Audio allein aus dem Bild ab
  * **Clips bis zu 10 Minuten** : Ein Durchlauf deckt eine ganze Szene statt nur ein paar Sekunden ab
  * **Die Dauer bleibt erhalten** : Die Ausgabe ist genau so lang wie der Eingabe-Clip



## Pika: Video zu Soundtrack

Verleihen Sie einer stummen Szene mit einem Papierboot einen Soundtrack aus plätscherndem Wasser, flatternden Flügeln und einem sanften Glockenton. Die Vorlage startet mit einem stummen Clip und ersetzt die Tonspur.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Pika: Video to Soundtrack” suchen

**Eingabematerialien**

## paper_boat_firefly.mp4

In `LoadVideo` laden. Der stumme Clip, auf den der Soundtrack abgestimmt wird

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, wird die Datei für Sie geladen. Wenn Sie stattdessen das heruntergeladene JSON importieren, laden Sie `paper_boat_firefly.mp4` herunter und wählen Sie es in `LoadVideo` aus. **Die Anweisung verfassen** Beschreiben Sie die Geräusche in Ebenen: die Grundkulisse, die durch den Clip läuft, die Ereignisse, die auf etwas im Bild treffen, und die Musik darunter. Zeitangaben funktionieren, daher platziert „ein Glockenton, wenn das Glühwürmchen landet“ den Glockenklang in dem Frame, in dem es landet. Nennen Sie auch, was Sie nicht möchten, zum Beispiel „keine Stimmen oder Donner“, denn der Node ersetzt die gesamte Tonspur, und das Modell füllt jede Lücke, über die es nicht informiert wurde. Für reine Atmosphäre fragen Sie nur nach Regen und Wasser und lassen Sie die Musik weg. Für einen anderen Mix desselben Clips behalten Sie den Seed bei und schreiben Sie eine Ebene der Anweisung neu. **Was Sie wissen sollten**

  * **Gesamte Tonspur ersetzt** : Dialoge, Musik und Raumton aus der Quelle entfallen vollständig
  * **Längenbegrenzung** : Der Clip darf bis zu 10 Minuten lang sein
  * **Länge der Anweisung** : bis zu 10.000 Zeichen
  * **Seed** : Die Vorlage legt ihn auf 42 fest. Ändern Sie ihn, um eine andere Version derselben Anweisung anzuhören
  * **Ausgabe** : Das gespeicherte Video behält das Bild und seine Dauer, wobei das neue Audio eingemuxt wird



## Loslegen

  1. Aktualisieren Sie ComfyUI auf 0.45.0 oder höher; diese Version enthält den Node Pika Soundtrack
  2. Wechseln Sie zur Vorlagenbibliothek und suchen Sie nach `Pika`
  3. Laden Sie Ihren Clip, beschreiben Sie den Ton in Ebenen und klicken Sie dann auf **Queue**



## Weitere Pika-Audio-Nodes

**Pika SFX** erzeugt einen Soundeffekt aus einer Beschreibung mit einer Länge von 1 bis 20 Sekunden, und **Pika Music** schreibt einen Song aus einem Stil-Prompt und optionalem Songtext mit einer Länge von 10 bis 360 Sekunden oder erstellt ein Cover eines Quell-Songs in dessen eigener Länge. Informationen zu diesen beiden finden Sie unter [Pika Music und Pika SFX](https://docs.comfy.org/de/tutorials/partner-nodes/pika/pika-audio). Für Pikas Videomodelle, einschließlich des Flex-Nodes, der Bild und Ton gemeinsam generiert, lesen Sie [Pika H3 Flex](https://docs.comfy.org/de/tutorials/partner-nodes/pika/pika-h3-flex). Alle Pika-Audio-Nodes laufen über dieselbe API und werden nach Sekunden generierten Audios abgerechnet. Den aktuellen Tarif finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing).

Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/pika/pika-soundtrack.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/pika/pika-soundtrack)

[Moonvalley Marey](https://docs.comfy.org/de/tutorials/partner-nodes/moonvalley/moonvalley-video-generation)[Pika H3 Flex](https://docs.comfy.org/de/tutorials/partner-nodes/pika/pika-h3-flex)
