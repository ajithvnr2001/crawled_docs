---
url: https://docs.comfy.org/de/tutorials/partner-nodes/pixverse/pixverse-v7/
title: PixVerse V7 in ComfyUI: Text, Bild und Referenz zu Video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:53.249634+00:00
---

# PixVerse V7 in ComfyUI: Text, Bild und Referenz zu Video - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/pixverse/pixverse-v7/

## Auf dieser Seite

Nach oben

  * Was PixVerse V7 gut kann
  * Verwenden
  * Text zu Video
  * Bild zu Video
  * Referenz zu Video
  * Einstellungen
  * Hinweise zum Prompt
  * Loslegen



PixVerse

# PixVerse V7 in ComfyUI: Text, Bild und Referenz zu Video

Seite kopierenSeite kopieren

Generieren Sie mit PixVerse V7 in ComfyUI Videos bis zu 60 Sekunden und bis 2K: Text zu Video, Bild zu Video und Referenz zu Video mit nativem Audio.

Seite kopierenSeite kopieren

**PixVerse V7** ist das multimodale Videomodell von PixVerse. Es basiert auf PixVerse-Omni, der einheitlichen Architektur von PixVerse für die Audio- und Videogenerierung. Es kombiniert Text-, Bild-, Video- und Audio-Eingänge, um in einem einzigen Durchgang eine durchgehende Aufnahme von bis zu 60 Sekunden mit bis zu 2K und nativem Audio zu generieren (Beta), und folgt Prompts mit einer Zeitsteuerung von 100 ms. ComfyUI setzt es mithilfe von drei Partner-Nodes um: **PixVerse V7 Text to Video** , **PixVerse V7 Image to Video** und **PixVerse V7 Reference to Video**. Jeder davon wird mit einer fertigen Vorlage geliefert.

## Was PixVerse V7 gut kann

  * **Bis zu 60 Sekunden in einem Durchgang (Beta)** : Ein Prompt steuert Performance, Aktionen und Kamerabewegung während einer durchgehenden Aufnahme. 30-Sekunden-Clips sind das übliche Ziel; bis zu 60 Sekunden sind in der Beta verfügbar
  * **Zeitsteuerung im 100-ms-Raster** : Zeitstempel oder Zeitbereiche im Prompt takten Aktionen, Schnitte, Dialog und Effekte auf einer Timeline, und Audio und Bild folgen derselben Timeline
  * **2K mit nativem Audio** : Ausgabe in `480p`, `720p`, `1080p` und `2k`, acht Seitenverhältnisse und Dauern von 3 bis 60 Sekunden
  * **Komplexe Prompt-Treue** : folgt der gesamten Struktur eines Prompts, nicht nur seinen Schlüsselwörtern: Choreografie der Kamera, Bewegung der Charaktere, visueller Stil, Beleuchtung, Erscheinungsbild der Materialien, Text im Bild und Timing-Hinweise, über eine große Bandbreite an Sprachen hinweg
  * **Produkttreue Details** : Markennamen, Produktnamen, Modellnummern und Beschriftungstext bleiben lesbar, und Farben, Materialien und Produktform bleiben von der Nahaufnahme bis zu Aufnahmen mit Händen erhalten
  * **Multimodale Referenzsteuerung** : kombiniert Bild-, Video- und Audioreferenzen und lässt Sie festlegen, was sich ändert und was gleich bleibt
  * **Stilkonsistenz über Shots hinweg** : Charakterdesigns, Farben und Materialien bleiben über Shots hinweg konsistent, von Anime und Ton-Stopptrick bis hin zu Papierschnitt und 3D-CG



## Verwenden

Diese Nodes laufen über die PixVerse API. Sie benötigen daher ein Comfy-Konto mit Credits und laden keine Modelldateien lokal herunter. Die [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie pro Sekunde, und unter [Parallelitätslimits](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig laufen haben können.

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

Beschreiben Sie die Aufnahme, und das Modell rendert einen Clip. Es sind keine Eingabedateien erforderlich.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „PixVerse V7: Text to Video“ suchen

  1. Beschreiben Sie die Aufnahme in **PixVerse V7 Text to Video** : Motiv, Aktion, Kamerabewegung und wie die Szene klingt. Zeitstempel wie `[0s-3s]` legen Aktionen und Schnitte auf der Zeitachse fest
  2. Wählen Sie `aspect_ratio`, `quality` und `duration_seconds` und lassen Sie `generate_audio` aktiviert, um eine native Audiospur zu erhalten
  3. Klicken Sie auf **Queue**



## Bild zu Video

Verbinden Sie ein Standbild, und das Modell animiert es. Die Ausgabe behält das Seitenverhältnis des Eingabebilds bei, daher gibt es keine Einstellung für das Seitenverhältnis.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „PixVerse V7: Image to Video“ suchen

**Eingabedateien**

## pixverse_v7_i2v_input_image.png

In den Node `LoadImage` laden

  1. Laden Sie das Standbild in den Node `LoadImage`.
  2. Schreiben Sie einen optionalen Prompt, der die Bewegung beschreibt, die dem Bild hinzugefügt werden soll.
  3. Wählen Sie `quality`, `duration_seconds` und ob Audio generiert werden soll, und klicken Sie dann auf **Queue**.



## Referenz zu Video

Erstellen Sie einen Clip aus Referenzen. Bilder liefern Figuren, Produkte, Szenen oder Stil, Videos liefern Bewegung, Kamerabewegung oder zu bearbeitenden Inhalt, und Audio liefert Stimmen, Musik oder Rhythmus.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „PixVerse V7: Reference to Video“ suchen

**Eingabematerialien**

## pixverse_v7_r2v_input_image.png

Als Referenzbild in den Node `LoadImage` laden

  1. Verbinden Sie Referenzen mit den Gruppen **images** , **videos** oder **audios**. Jede Gruppe lässt sich jeweils um eine Eingabe erweitern: bis zu 30 Bilder, 5 Videos und 5 Audioclips
  2. Benennen Sie jede Referenz im Prompt als `@Image1`, `@Video1` oder `@Audio1`, zum Beispiel `@Image1 dances like @Video1 to the beat of @Audio1`
  3. Behalten Sie `aspect_ratio` bei einem der festen Seitenverhältnisse oder verwenden Sie `auto`, um dem Referenzbild oder -video zu folgen
  4. Wählen Sie `quality` und `duration_seconds` aus und klicken Sie dann auf **Queue**

Der Prompt ist nur dann optional, wenn Audio die einzige Referenz ist. Jedes Referenzvideo und jeder Audioclip muss mindestens 3 Sekunden lang sein, und jede Gruppe darf insgesamt höchstens 30 Sekunden umfassen. Die Länge des Referenzvideos wird zusätzlich zur Ausgabe abgerechnet.

## Einstellungen

Einstellung| Funktion  
---|---  
`aspect_ratio`| Bildformat: `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `2:3`, `3:2` oder `21:9`. Der Node Reference to Video bietet außerdem `auto` an, was ein Referenzbild oder -video erfordert. Image to Video folgt stattdessen dem Eingabebild  
`quality`| `480p`, `720p` (Standard), `1080p` oder `2k`. Die genaue Bildgröße hängt vom Seitenverhältnis ab: `480p` ist 854x480 bei 16:9 und 640x640 bei 1:1  
`duration_seconds`| Cliplänge in Sekunden, von 3 bis 60. Standard: 5  
`generate_audio`| Erzeugt zusammen mit dem Video eine native Audiospur. Standardmäßig aktiviert  
`seed`| Steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch  
`images`| Reference to Video: bis zu 30 Bilder, benannt `@Image1` bis `@Image30`  
`videos`| Reference to Video: bis zu 5 Clips, benannt `@Video1` bis `@Video5`. Jeweils mindestens 3 Sekunden, insgesamt höchstens 30 Sekunden und höchstens 50 MB pro Clip  
`audios`| Reference to Video: bis zu 5 Clips, benannt `@Audio1` bis `@Audio5`. Jeweils mindestens 3 Sekunden, insgesamt höchstens 30 Sekunden  
  
## Hinweise zum Prompt

  * **Zeitstempel steuern die Timeline.** Ein Zeitstempel oder ein Zeitbereich im Prompt, wie `[0s-3s]`, platziert eine Aktion, einen Schnitt, eine Dialogzeile oder einen Effekt genau in diesem Moment, mit einer Genauigkeit von 100 ms. Audio und Bild folgen derselben Timeline
  * **Schreiben Sie die vollständige Prompt-Struktur.** V7 folgt der Struktur des vollständigen Prompts ebenso wie einzelnen Keywords: Kamerachoreografie, Abfolgen von Charakteraktionen, visueller Stil, Beleuchtung, Materialien und Text im Bild
  * **Sprechen Sie Referenzen im Prompt an.** Verbinden Sie Referenzen als `@Image1`, `@Video1` und `@Audio1` und nennen Sie sie dann dort, wo sie in der Aktion hingehören
  * **Prompt-Länge** : bis zu 20.000 Zeichen
  * **`seed` entscheidet nur, ob der Node erneut ausgeführt wird.** Die Ergebnisse sind unabhängig vom Wert nicht deterministisch



## Loslegen

  1. Aktualisieren Sie ComfyUI auf 0.49.1 oder neuer: Diese Workflows verwenden die PixVerse V7 Nodes
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `PixVerse V7`, oder doppelklicken Sie auf den Canvas und suchen Sie nach `PixVerse V7`
  3. Ziehen Sie eine Vorlage auf den Canvas, ersetzen Sie die Beispieleingänge, falls vorhanden, und klicken Sie dann auf **Warteschlange**



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/pixverse/pixverse-v7.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/pixverse/pixverse-v7)

[PixVerse AI](https://docs.comfy.org/de/tutorials/partner-nodes/pixverse/overview)[V6 und V6 Max](https://docs.comfy.org/de/tutorials/partner-nodes/pixverse/pixverse-v6)
