---
url: https://docs.comfy.org/de/tutorials/partner-nodes/sandbase/magi-2/
title: MAGI-2 in ComfyUI: Text, Bild und Referenz zu Video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:51.858306+00:00
---

# MAGI-2 in ComfyUI: Text, Bild und Referenz zu Video - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/sandbase/magi-2/

## Auf dieser Seite

Nach oben

  * Was MAGI-2 gut kann
  * Text zu Video
  * Bild zu Video
  * Referenz zu Video



Sandbase

# MAGI-2 in ComfyUI: Text, Bild und Referenz zu Video

Seite kopierenSeite kopieren

MAGI-2 Partner-Nodes in ComfyUI für 1080p-Video bis 30 Sekunden mit nativem Audio, aus Text, Frames oder bis zu 20 gemischten Referenzen.

Seite kopierenSeite kopieren

MAGI-2 ist das Videomodell von Sand.ai und in ComfyUI als drei Partner-Nodes verfügbar. Jeder Durchlauf liefert einen 1080p-Clip mit 4 bis 30 Sekunden Länge und nativem Audio, sodass Dialoge, Foley-Geräusche und Filmmusik gemeinsam mit dem Bild ankommen.

## Was MAGI-2 gut kann

  * **Instruktionsbefolgung** : Szenen mit vielen Personen, mehrere Motive und Totale behalten die von Ihnen beschriebene Anordnung bei
  * **Natives Audio** : Der Ton wird im selben Durchlauf wie das Video generiert, kein separater Audio-Schritt nötig
  * **Start- und End-Frame** : Animieren Sie auf ein gewähltes End-Frame hin, nicht nur von einem Start-Frame weg
  * **Referenzkonsistenz** : Eine Figur, einen Ort, eine Kamerabewegung oder eine Stimme über mehrere Shots hinweg beibehalten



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

## Text zu Video

Erzeugen Sie einen Clip allein aus einem Prompt. ![MAGI-2 Text-zu-Video-Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_magi2_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MAGI-2: Text to Video“ suchen

  1. Schreiben Sie den Prompt. Beschreiben Sie die Szene, die Aktion und den Ton, den Sie wünschen
  2. Legen Sie `duration` (4 bis 30 Sekunden) und `aspect_ratio` (16:9, 9:16, 1:1, 4:3, 3:4 oder 21:9) fest
  3. Lassen Sie `generate_audio` eingeschaltet, um Ton zusammen mit dem Video zu erhalten
  4. Klicken Sie auf **Run**

Die Ausgabeauflösung beträgt 1080p. Eine Änderung des Seeds führt den Node erneut aus, jedoch variieren die Ergebnisse selbst bei gleichem Seed.

## Bild zu Video

Animieren Sie ein erstes Frame, optional mit einem End-Frame als Ziel. ![MAGI-2 Workflow für Bild zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_magi2_i2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MAGI-2: Image to Video“ suchen

## Beispiel-Eingabebild herunterladen

Holen Sie sich das erste Frame als Beispiel für diesen Workflow.

  1. Laden Sie das erste Frame in die Eingabe `first_frame`. Verbinden Sie `last_frame` nur, wenn Sie ein festes End-Frame möchten
  2. Beschreiben Sie die Bewegung im Prompt
  3. Behalten Sie `aspect_ratio` auf `auto`, um das erste Frame zu übernehmen, oder wählen Sie ein Seitenverhältnis. MAGI-2 dehnt Frames auf das von Ihnen gewählte Seitenverhältnis
  4. Klicken Sie auf **Run**



## Referenz zu Video

Steuern Sie den Clip mit Referenzmaterial, damit Charaktere, Schauplätze, Kamerabewegungen und Stimmen konsistent bleiben. ![MAGI-2 Workflow für Referenz zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_magi2_r2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „MAGI-2: Reference to Video“ suchen

## Beispiel-Charakterbogen herunterladen

Charakter-Referenz, die im Beispiel-Prompt verwendet wird.

## Beispiel-Location-Plate herunterladen

Location-Referenz, die im Beispiel-Prompt verwendet wird.

  1. Verbinden Sie Referenzbilder, -videos oder -audioclips. Der Node akzeptiert 10 Bilder, 5 Videos und 5 Audioclips
  2. Verweisen Sie im Prompt mit `@Image1`, `@Video1` und `@Audio1` darauf. Die Nummerierung beginnt pro Typ neu und folgt der Reihenfolge der Eingaben
  3. Legen Sie `duration` und `aspect_ratio` fest und klicken Sie dann auf **Run**

Für Referenzen gelten Grenzen: Videos müssen mindestens 2 Sekunden lang sein, jeder Typ wird auf insgesamt 30 Sekunden gekürzt, und Audio, das kürzer als 2 Sekunden ist, wird mit Stille aufgefüllt.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/sandbase/magi-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/sandbase/magi-2)

[Videogenerierung](https://docs.comfy.org/de/tutorials/partner-nodes/runway/video-generation)[Topaz Labs](https://docs.comfy.org/de/tutorials/partner-nodes/topaz/overview)
