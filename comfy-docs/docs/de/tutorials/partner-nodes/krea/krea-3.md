---
url: https://docs.comfy.org/de/tutorials/partner-nodes/krea/krea-3/
title: Krea 3 in ComfyUI: Text zu Bild und Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:48.064356+00:00
---

# Krea 3 in ComfyUI: Text zu Bild und Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/krea/krea-3/

## Auf dieser Seite

Nach oben

  * Was Krea 3 gut kann
  * Krea 3 Text-zu-Bild-Workflow
  * Krea 3 Workflow zur Bildbearbeitung
  * Krea 3 Node-Parameter
  * Hinweise und Einschränkungen



Krea

# Krea 3 in ComfyUI: Text zu Bild und Bildbearbeitung

Seite kopierenSeite kopieren

Krea 3 in ComfyUI über Partner-Nodes nutzen: Bilder aus Text generieren oder Fotos mit Anweisungen und bis zu 8 Referenzbildern bearbeiten.

Seite kopierenSeite kopieren

Krea 3 ist das gehostete Bildmodell von [Krea](https://www.krea.ai). Es ist für anweisungsgesteuerte Bearbeitung ausgelegt: Sie beschreiben, was sich ändern soll und was gleich bleiben soll, und das Modell liefert das bearbeitete Bild zurück. Wenn Sie kein Bild verbinden, generiert es stattdessen aus Text. Krea 3 läuft in ComfyUI als Partner Node. Es gibt daher keine Gewichte zum Herunterladen, und nichts läuft auf Ihrer eigenen GPU. Der Node sendet Ihren Prompt und Ihre Referenzbilder an die Server von Krea und gibt das fertige Bild an Ihren Workflow zurück.

## Was Krea 3 gut kann

  * **Anweisungsbasierte Bearbeitungen** : Schreiben Sie die Änderung in normaler Sprache („ersetzen Sie das grüne Auto durch ein orangefarbenes“) und Krea 3 gibt das gesamte Bild zurück, wobei alles erhalten bleibt, was Sie nicht ändern wollten
  * **Text zu Bild aus demselben Node** : Lassen Sie die Bildeingänge leer, und der Node generiert allein aus dem Prompt
  * **Bis zu 8 Referenzbilder** : Verbinden Sie sie in der Reihenfolge, in der Sie sie ansprechen möchten, und nennen Sie sie dann im Prompt als `@Image1`, `@Image2` und so weiter
  * **Drei Denkmodi** : `fast` ist die Standardeinstellung und die empfohlene Einstellung, `high` plant komplexe Bearbeitungen detaillierter und dauert länger, und `ultra` generiert mehrere Kandidaten und gibt den besten zurück
  * **Präzise Bearbeitungen** : Aktivieren Sie `precise_edit`, damit alles außerhalb des bearbeiteten Bereichs unverändert bleibt
  * **Auflösungskontrolle** : 1K- oder 2K-Ausgabe, wobei das Seitenverhältnis `auto` dem ersten Referenzbild folgt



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

## Krea 3 Text-zu-Bild-Workflow

Generieren Sie ein Bild allein anhand eines Prompts. Der Node **Krea 3 Image** hat kein verbundenes Bild und verwendet daher den Prompt und die Einstellung für das Seitenverhältnis. ![Krea 3 Text-zu-Bild-Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_krea3_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Krea 3: Text to Image“ suchen

  1. Schreiben Sie Ihren Prompt in den Node **Krea 3 Image**. Das mitgelieferte Beispiel ist ein einzelner detaillierter Satz, der das Motiv, die Beleuchtung und den Bildausschnitt beschreibt
  2. Legen Sie `aspect_ratio` fest. Behalten Sie `auto` bei, um dem Prompt zu folgen, oder wählen Sie eines der zehn unterstützten Seitenverhältnisse
  3. Wählen Sie `resolution`: Die Vorlage wird mit `1K` ausgeliefert, und `2K` liefert eine größere Canvas zu höheren Kosten
  4. Belassen Sie `thinking_mode` auf `fast`, oder wechseln Sie zu `high`, wenn der Prompt eine komplexe Szene beschreibt
  5. Klicken Sie auf **Queue**. Das Bild wird vom Node `SaveImageAdvanced` unter `ComfyUI/output/` gespeichert.



## Krea 3 Workflow zur Bildbearbeitung

Bearbeiten Sie ein vorhandenes Bild anhand eines Instruktions-Prompts. Das Referenzbild wird mit dem Node Krea 3 Image verbunden, und der Prompt beschreibt das gewünschte Ergebnis. ![Krea 3 Workflow zur Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_krea3_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Krea 3: Image Edit“ suchen

**Eingabematerialien** Laden Sie diese Datei in den `LoadImage`-Node hoch oder verwenden Sie Ihr eigenes Bild:

## wide_format_digital_render.png

`LoadImage`-Node · `wide_format_digital_render.png`

![wide_format_digital_render.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/wide_format_digital_render.png)

  1. Laden Sie das Bild, das Sie bearbeiten möchten, im `LoadImage`-Node und verbinden Sie es mit dem Node **Krea 3 Image**
  2. Formulieren Sie die Bearbeitung als Instruktion. Das mitgelieferte Beispiel ersetzt das grüne Auto in der Szene durch ein oranges und listet auf, was unverändert bleiben muss: Komposition, Hintergrund, Gebäude, Staub, Beleuchtung und Perspektive
  3. Aktivieren Sie `precise_edit`, wenn alles außerhalb des bearbeiteten Bereichs erhalten bleiben muss. Es benötigt mindestens ein Referenzbild
  4. Passen Sie `aspect_ratio` und `resolution` für die Ausgabe-Canvas an
  5. Klicken Sie auf **Queue** und vergleichen Sie die Eingabe mit dem Ergebnis

**Weitere Referenzbilder** Der Node akzeptiert bis zu 8 Bilder. Fügen Sie sie in der Reihenfolge hinzu, in der Sie auf sie verweisen möchten, und nennen Sie dann jedes im Prompt als `@Image1`, `@Image2` und so weiter. Für eine tiefgreifende Bearbeitung setzen Sie `thinking_mode` auf `ultra`. Dieser Modus erzeugt mehrere Kandidaten und gibt den besten zurück, liefert immer 2K, benötigt mindestens ein Referenzbild und lässt sich nicht mit `precise_edit` kombinieren.

## Krea 3 Node-Parameter

Der Node **Krea 3 Image** (`Krea3ImageNode`) bietet die folgenden Einstellungen:

  * `image_1` … `image_8`: bis zu 8 Referenzbilder, nummeriert in der Reihenfolge ihrer Verbindung. Lassen Sie sie für Text zu Bild leer
  * `prompt`: die Anweisung oder die Beschreibung der Szene. Verweisen Sie auf Referenzen als `@Image1`, `@Image2` und so weiter
  * `aspect_ratio`: `auto` oder eines von `1:1`, `4:5`, `3:4`, `2:3`, `9:16`, `5:4`, `4:3`, `3:2`, `16:9`, `21:9`. `auto` folgt dem ersten Referenzbild oder, wenn kein Bild verbunden ist, dem Prompt
  * `resolution`: Ausgabe in `1K` oder `2K`
  * `thinking_mode`: `fast` ist empfohlen, `high` plant komplexe Bearbeitungen detaillierter und dauert länger, `ultra` generiert mehrere Kandidaten und gibt den besten zurück. `ultra` benötigt mindestens ein Referenzbild, gibt immer 2K aus und kann nicht mit `precise_edit` kombiniert werden
  * `precise_edit`: lässt alles außerhalb des bearbeiteten Bereichs unverändert. Es benötigt mindestens ein Referenzbild
  * `seed`: Seed für die Anfrage. Krea schreibt den Prompt vor der Generierung neu, daher erzeugt derselbe Seed nicht dasselbe Bild



## Hinweise und Einschränkungen

  * **Prompt-Umschreibung** : Krea schreibt Ihren Prompt vor der Generierung um. Deshalb führt ein wiederholter Seed nicht zu einem wiederholten Bild.
  * **Referenzgröße** : Jede Referenz wird vor dem Upload auf das Pixelbudget der Ausgabe skaliert. Daher behält die 2K-Einstellung mehr Referenzdetail als 1K.
  * **Abrechnung** : Krea 3 ist ein Partner-Node, daher wird jeder Lauf mit Ihrem Comfy-Konto abgerechnet. Die Tarife finden Sie unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) und unter [Concurrency-Limits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig laufen lassen können.
  * **Version** : Der Node **Krea 3 Image** wird mit ComfyUI [PR #17067](https://github.com/comfyanonymous/ComfyUI/pull/17067) ausgeliefert, und die beiden Vorlagen sind ab `workflow_templates` 0.11.84 Teil der Vorlagenbibliothek.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/krea/krea-3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/krea/krea-3)

[Ideogram V4](https://docs.comfy.org/de/tutorials/partner-nodes/ideogram/ideogram-v4)[Krea2 T2I](https://docs.comfy.org/de/tutorials/partner-nodes/krea/krea-2-t2i)
