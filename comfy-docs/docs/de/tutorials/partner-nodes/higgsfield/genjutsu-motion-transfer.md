---
url: https://docs.comfy.org/de/tutorials/partner-nodes/higgsfield/genjutsu-motion-transfer/
title: Higgsfield Genjutsu in ComfyUI: Motion Transfer f\u00fcr Videos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:46.891954+00:00
---

# Higgsfield Genjutsu in ComfyUI: Motion Transfer für Videos - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/higgsfield/genjutsu-motion-transfer/

## Auf dieser Seite

Nach oben

  * Higgsfield Genjutsu: Bewegungstransfer
  * Node-Steuerung
  * Prompting-Tipps
  * Loslegen



Higgsfield

# Higgsfield Genjutsu in ComfyUI: Motion Transfer für Videos

Seite kopierenSeite kopieren

Video mit Higgsfield Genjutsu in ComfyUI neu besetzen: 1 bis 8 Referenzbilder, der Quellclip behält Bewegung, Kamera und Audio.

Seite kopierenSeite kopieren

**Higgsfield Genjutsu Motion Transfer** baut ein vorhandenes Video neu auf, statt ein neues zu erzeugen. Der Quellclip behält seine Bewegung, seine Kamerafahrt, sein Timing und sein Audio, während Besetzung, Ort, Garderobe und Stil aus 1 bis 8 Referenzbildern neu aufgebaut werden. Sie beschreiben, was anders sein soll, und der Rest der Aufnahme bleibt wie gefilmt. Higgsfield liefert Genjutsu in zwei Modi: Motion Transfer und Object Swap. ComfyUI stellt Motion Transfer über den `HiggsfieldMotionTransferNode` in der Kategorie `partner/video/Higgsfield` bereit. Er ist ein Cloud-API-Node: Er benötigt ein Comfy-Konto mit Credits, lädt kein Modell herunter und rechnet pro Ausgabesekunde ab, da die Länge des Ergebnisses dem Quellclip folgt. Der Node ist nützlich, wenn die Performance bereits existiert und sich nur das Aussehen ändern muss. Besetzen Sie einen Handyclip mit einer anderen Figur neu, verschieben Sie ein Shooting an einen Ort, der nie verfügbar war, geben Sie Filmmaterial für einen anderen Markt einen neuen Look, oder erzeugen Sie mehrere Varianten einer Einstellung, ohne jede einzeln zu drehen.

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

## Higgsfield Genjutsu: Bewegungstransfer

Besetzen Sie ein Video anhand von Referenzbildern neu, während der Quellclip Bewegung, Kameraführung, Timing und Audio beibehält.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Higgsfield Genjutsu: Motion Transfer“ suchen

**Eingabematerialien** Laden Sie diese Dateien in die passenden Nodes `LoadVideo` und `LoadImage` hoch:

## rooftop_dancer.mp4

`LoadVideo` · Quellclip mit der Bewegung

## snow_queen_ref.png

`LoadImage` · Charakterreferenz · `image_1`

## ice_palace_ref.png

`LoadImage` · Szenenreferenz · `image_2`

## Node-Steuerung

Steuerung| Werte| Wirkung  
---|---|---  
`model`| `genjutsu-v1.0`| Das Genjutsu-Modell. Bei Auswahl werden die untenstehenden Eingänge sichtbar  
`video`| 4 bis 30 Sekunden| Quellclip, dessen Bewegung, Kamerabewegung, Timing und Audio beibehalten werden. Ein kürzerer Clip wird abgelehnt, ein längerer wird auf seine ersten 30 Sekunden gekürzt  
`reference_images`| 1 bis 8 Bilder| Die zu verwendenden Charaktere, Orte oder Stile. Verbinden Sie ein Bild pro Slot (`image_1`, `image_2` usw.); eine Batch-Eingabe zählt einmal pro Bild, und die Gesamtzahl über alle Slots darf 8 nicht überschreiten  
`prompt`| Text, optional| Beschreibt das Ergebnis, zum Beispiel welche Referenz welche Person ersetzt oder eine neue Umgebung  
`resolution`| `480p`, `720p`, `1080p`| Ausgabauflösung, Standard `720p`  
`seed`| Ganzzahl| Steuert nur, ob der Node erneut ausgeführt wird. Die Ergebnisse können bei gleichem Seed von Lauf zu Lauf dennoch variieren  
  
Die Ausgabelänge richtet sich nach dem vorbereiteten Quellclip; ein 12-Sekunden-Clip ergibt daher ein 12-Sekunden-Video.

## Prompting-Tipps

  * **Benennen Sie, was jede Referenz ersetzt.** Der Prompt ist optional, aber er ist die einzige Stelle, an der Sie angeben können, welches Bild zu welcher Person oder welchem Objekt gehört. Formulieren Sie ihn als kurze Anweisung, etwa: Wandeln Sie die Tänzerin in die Figur aus dem ersten Referenzbild um und verwenden Sie das zweite Bild für die neue Umgebung.
  * **Halten Sie das Referenzset klein.** Ein Bild pro Element ist normalerweise ausreichend: eine Figur, ein Schauplatz, ein Kleidungswechsel oder ein Stil. Mehr Bilder geben dem Modell mehr zum Vermischen, wodurch das Ergebnis weniger vorhersehbar wird.
  * **Wählen Sie den gewünschten Bildausschnitt.** Die Ausgabe behält die Bewegung und die Kamera des Quellclips bei. Wählen Sie daher ein Quellvideo, dessen Bildausschnitt bereits zum Ergebnis passt. Eine Darbietung in der Nahaufnahme bleibt eine Nahaufnahme.
  * **Beschreiben Sie die Änderung, nicht die gesamte Szene.** Alles, was im Prompt nicht erwähnt wird, wird aus den Referenzen neu aufgebaut; daher müssen Sie die Bewegung, das Tempo und das Audio nicht erneut beschreiben.
  * **Rechnen Sie mit Variationen zwischen den Durchläufen.** Der Seed legt das Ergebnis nicht fest; dieselben Einstellungen können eine andere Aufnahme erzeugen.



## Loslegen

  1. ComfyUI auf Version 0.40.0 oder später aktualisieren
  2. **Template Library** öffnen und nach `Higgsfield Genjutsu` suchen
  3. Den Quellclip im `LoadVideo`-Node und die Referenzbilder in den `LoadImage`-Nodes laden
  4. Den Prompt schreiben, eine `resolution` auswählen und dann den Workflow ausführen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/higgsfield/genjutsu-motion-transfer.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/higgsfield/genjutsu-motion-transfer)

[HeyGen Video 1.0](https://docs.comfy.org/de/tutorials/partner-nodes/heygen/heygen-video-1)[HitPaw](https://docs.comfy.org/de/tutorials/partner-nodes/hitpaw/overview)
