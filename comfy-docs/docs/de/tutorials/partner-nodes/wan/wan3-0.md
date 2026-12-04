---
url: https://docs.comfy.org/de/tutorials/partner-nodes/wan/wan3-0/
title: Wan 3.0 in ComfyUI: Videogenerierung mit synchronisiertem Audio - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:53.725246+00:00
---

# Wan 3.0 in ComfyUI: Videogenerierung mit synchronisiertem Audio - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/wan/wan3-0/

## Auf dieser Seite

Nach oben

  * Was Wan 3.0 besonders gut kann
  * Beispielausgaben
  * Wan 3.0 Text-zu-Video-Workflow
    * Tipps für Prompts
  * Wan 3.0 Workflow für Bild zu Video
    * Tipps zum Prompting
  * Wan 3.0 Referenz-zu-Video-Workflow
    * Tipps zum Prompting
  * Loslegen
  * FAQs



Wan

# Wan 3.0 in ComfyUI: Videogenerierung mit synchronisiertem Audio

Seite kopierenSeite kopieren

Erzeugen Sie bis zu 30 Sekunden Video mit synchronisiertem Audio in ComfyUI mit Wan 3.0 Partner-Nodes, aus Text-Prompts, Startbildern oder Referenzmedien.

Seite kopierenSeite kopieren

Wan 3.0 ist Alibabas neuestes Videogenerierungsmodell und jetzt in ComfyUI über Partner-Nodes verfügbar. Es generiert in einem einzigen Durchlauf bis zu 30 Sekunden Video mit einer synchronisierten Audiospur und kombiniert Text-Prompts mit Referenzbildern, -videos und -audio für konsistente Charaktere und Szenen.

## Was Wan 3.0 besonders gut kann

  * **Bis zu 30 Sekunden** : Generiert lange Clips mit kohärenter Bewegung und Audio in einem einzigen Durchlauf
  * **Natives Audio** : Jede Ausgabe enthält standardmäßig eine synchronisierte Audiospur
  * **Text-, Bild- und Referenzeingabe** : Reine Text-Prompts, Animation anhand des ersten Frames oder bis zu 10 Referenzbilder, 5 Referenzvideos und 5 Referenz-Audioclips
  * **Referenz-Tags** : Verbundene Medien direkt im Prompt als `@Image1`, `@Video1` oder `@Audio1` erwähnen
  * **Flexible Ausgabe** : Auflösung 480p, 720p oder 1080p mit adaptivem Seitenverhältnis sowie 16:9, 9:16, 1:1, 4:3 oder 3:4
  * **Modell WAN3-Prime** : Die Option `model` bietet zusätzlich `wan3.0-video-prime` für eine höhere Detailtreue zu einem höheren Preis pro Sekunde
  * **Zweisprachige Prompts** : Prompt auf Englisch oder Chinesisch



## Beispielausgaben

Text-zu-Video-Generierung allein aus einem Prompt, standardmäßig mit synchronem Audio: ![Wan 3.0 Beispielausgabe für Text zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_wan3_0_t2v-1.webp) Bild-zu-Video-Generierung, die ein einzelnes Bild zu einem vollständigen Clip animiert: ![Wan 3.0 Beispielausgabe für Bild zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_wan3_0_i2v-1.webp) Referenz-zu-Video-Generierung, die ein Produkt und eine Figur anhand von Referenzbildern konsistent hält: ![Wan 3.0 Beispielausgabe für Referenz zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_wan3_0_r2v-1.webp)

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

## Wan 3.0 Text-zu-Video-Workflow

Generieren Sie allein aus einem Text-Prompt ein Video, standardmäßig inklusive synchronisiertem Audio. ![Beispielausgabe von Wan 3.0 Text zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_wan3_0_t2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 3.0“ suchen

#### Tipps für Prompts

  1. **Dauer** : Stellen Sie 2 bis 30 Sekunden ein oder `auto`, damit das Modell eine Dauer wählt, die zum Prompt passt
  2. **Auflösung und Seitenverhältnis** : Der Workflow wird mit 720p und dem Seitenverhältnis `adaptive` ausgeliefert; wechseln Sie für bestimmte Formate zu 1080p oder einem festen Seitenverhältnis wie `16:9`
  3. **Audio** : Audio wird standardmäßig generiert. Deaktivieren Sie die Option `audio`, um ein stummes Video zu erhalten
  4. **Prompt erweitern** : Die Prompt-Erweiterung ist standardmäßig aktiviert und schreibt Ihren Prompt für bessere Ergebnisse um. Schalten Sie sie in den erweiterten Einstellungen aus, wenn Sie den exakten Wortlaut benötigen



## Wan 3.0 Workflow für Bild zu Video

Animieren Sie ein einzelnes Bild zu einem Video, mit einem optionalen letzten Frame, zu dem die Ausgabe übergeht. ![Wan 3.0 Beispielausgabe für Bild zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_wan3_0_i2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 3.0“ suchen

#### Tipps zum Prompting

  1. **Erstes Frame** : Die Eingabe `first_frame` ist erforderlich. Die Eingabe `last_frame` ist optional, und das Modell erzeugt die Bewegung zwischen beiden
  2. **Adaptives Seitenverhältnis** : Mit `adaptive` folgen die Ausgabeabmessungen dem Eingabebild
  3. **Prompt** : Beschreiben Sie, was sich wie bewegt, und welches Audio Sie möchten. Behalten Sie Motive und Komposition unverändert, es sei denn, Sie möchten, dass das Modell sie verändert



## Wan 3.0 Referenz-zu-Video-Workflow

Generieren Sie ein Video auf Basis von Referenzbildern, Referenzvideos und Audio, wobei jede Referenz über Tags im Prompt eine Aufgabe erhält. ![Wan 3.0 Beispielausgabe für Referenz zu Video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_wan3_0_r2v-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Wan 3.0“ suchen

#### Tipps zum Prompting

  1. **Referenz per Tag** : Verweisen Sie im Prompt mit `@Image1`, `@Video1` oder `@Audio1` auf jede Eingabe; die Nummerierung erfolgt pro Typ in der Reihenfolge der Eingaben. Der Beispiel-Prompt weist das Schuhdesign `@Image1` und die Figur `@Image2` zu
  2. **Grenzen** : Bis zu 10 Referenzbilder, 5 Referenzvideos und 5 Referenzaudioclips. Jedes Referenzvideo und jeder Audioclip darf höchstens 15 Sekunden lang sein, und die Gesamtdauer aller Referenzvideos muss innerhalb von 15 Sekunden bleiben (dasselbe gilt für Audio). Die Gesamtdauer aus Referenzvideo plus Ausgabe darf 30 Sekunden nicht überschreiten
  3. **Aufgabe zuweisen** : Geben Sie an, was jede Referenz steuert (Produktdesign, Identität der Figur, Stil, Bewegung, Stimme) und was unverändert bleiben muss. Explizite Zuweisungen führen zu konsistenteren Ergebnissen
  4. **Prompt oder Referenz erforderlich** : Geben Sie einen Prompt oder mindestens eine Referenzeingabe an, andernfalls gibt der Node einen Fehler zurück



## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version oder verwenden Sie das neueste [Comfy Desktop](https://www.comfy.org/download).
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `Wan 3.0`.
  3. Laden Sie einen der drei Workflows (Text zu Video, Bild zu Video oder Referenz zu Video).
  4. Melden Sie sich mit Ihrem Comfy-Konto an und stellen Sie sicher, dass Sie über ausreichend [Credits](https://docs.comfy.org/de/interface/credits) verfügen.
  5. Verbinden Sie die Eingabematerialien (erstes Frame oder Referenzbilder) und führen Sie den Workflow aus.



## FAQs

Was ist Wan 3.0?

Wan 3.0 ist das neueste Videogenerierungsmodell von Alibaba und in ComfyUI über Partner-Nodes verfügbar. Es generiert in einem einzigen Durchlauf bis zu 30 Sekunden Video mit synchronisiertem Audio und akzeptiert Text-Prompts, Referenzbilder, Referenzvideos und Referenzaudio.

Wie lang können Videos mit Wan 3.0 sein?

Bis zu 30 Sekunden pro Clip. Die Eingabe für die Dauer akzeptiert 2 bis 30 Sekunden oder `auto`, damit das Modell eine zum Prompt passende Dauer wählt.

Generiert Wan 3.0 Audio?

Ja. Jede Ausgabe enthält standardmäßig eine synchronisierte Audiospur, wobei Dialoge, Toneffekte und Musik zusammen mit dem Video generiert werden. Deaktivieren Sie die Option `audio` für stummes Video.

Kann Wan 3.0 Referenzbilder, -videos oder -audio verwenden?

Ja, im Workflow für Referenz-zu-Video. Verbinden Sie bis zu 10 Referenzbilder, 5 Referenzvideos und 5 Referenzaudioclips und verweisen Sie dann im Prompt mit `@Image1`, `@Video1` oder `@Audio1` darauf.

Worin unterscheidet sich Wan 3.0 von Wan 2.7?

Wan 3.0 ist die neueste Generation von Alibabas Videomodell. Es erweitert die multimodale Pipeline um Referenz-Tags für Bilder, Videos und Audio, natives synchronisiertes Audio standardmäßig und bis zu 30 Sekunden Ausgabe pro Clip. Die [Wan 2.7-Seite](https://docs.comfy.org/de/tutorials/partner-nodes/wan/wan2-7) beschreibt die vorherige Generation.

Unterstützt Wan 3.0 chinesische Prompts?

Ja. Die Prompt-Eingabe unterstützt sowohl Englisch als auch Chinesisch.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/wan/wan3-0.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/wan/wan3-0)

[Vidu Q4 Preview](https://docs.comfy.org/de/tutorials/partner-nodes/vidu/vidu-q4-preview)[Wan2 7](https://docs.comfy.org/de/tutorials/partner-nodes/wan/wan2-7)
