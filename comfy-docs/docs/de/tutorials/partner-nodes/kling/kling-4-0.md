---
url: https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-4-0/
title: Kling 4.0 in ComfyUI: Text-, Bild-, Referenz- und Bearbeitungsworkflows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:47.779439+00:00
---

# Kling 4.0 in ComfyUI: Text-, Bild-, Referenz- und Bearbeitungsworkflows - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-4-0/

## Auf dieser Seite

Nach oben

  * Kling 4.0: Text zu Video
  * Kling 4.0: Bild zu Video
  * Kling 4.0: Referenz zu Video
  * Kling 4.0: Video bearbeiten
  * Eingabegrenzen



Kling

# Kling 4.0 in ComfyUI: Text-, Bild-, Referenz- und Bearbeitungsworkflows

Seite kopierenSeite kopieren

Video mit Kling 4.0 in ComfyUI erzeugen und bearbeiten: Text zu Video, Zehn-Keyframe-Animation, Referenzaufnahmen und Prompt-Edits, jeweils mit Stereo-Audio.

Seite kopierenSeite kopieren

Kling 4.0 ist das Videogenerierungsmodell von Kling AI und in ComfyUI als Partner-Nodes verfügbar. Eine Generierung läuft bis zu 30 Sekunden bei 720p, 1080p oder 4K und erzeugt neben dem Bild auch Stereo-Audio. Eine HDR-Ausgabe ist bei 1080p und 4K verfügbar. Vier Vorlagen decken die folgenden Workflows ab. Jeder Node bietet außerdem eine schnellere Modelloption `kling-4.0-flash`, die auf 720p und 20 Sekunden begrenzt ist.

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

## Kling 4.0: Text zu Video

Erzeugt einen Clip allein aus einem Prompt. Beschreiben Sie die Einstellungen und ihre Kamerabewegungen in der richtigen Reihenfolge, denn ein Lauf kann mehrere Schnitte enthalten.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Kling 4.0: Text to Video” suchen

## Kling 4.0: Bild zu Video

Animiert ein Standbild oder eine Abfolge von Keyframes: ein optionales erstes Bild, bis zu acht mittlere Bilder und ein optionales letztes Bild, insgesamt zehn Bilder. Der Clip übernimmt das Seitenverhältnis des ersten Keyframes. `kling-4.0-flash` animiert ein einzelnes erstes Bild.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Kling 4.0: Image to Video” suchen

**Eingabematerial**

## kling4_editorial_portrait.png

In `first_frame` laden

## Kling 4.0: Referenz zu Video

Erzeugt einen neuen Clip aus Referenzen statt aus einem einzelnen Startframe: bis zu zehn Referenzbilder (die optionalen Frames zählen zu diesem Limit) und fünf Referenzclips, mit einem optionalen letzten Frame bei `kling-4.0`. Verweisen Sie im Prompt in der Reihenfolge der Verbindungen als `@Image1` und `@Video1` darauf.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Kling 4.0: Reference to Video“ suchen

**Eingabematerialien**

## kling4_r2v_woman_copper_bob.png

Charakterreferenz, in `reference_images` laden

## kling4_r2v_brutalist_hall.png

Ortsreferenz, in `reference_images` laden

## Kling 4.0: Video bearbeiten

Schreibt einen Clip neu, den Sie bereits haben. Das Ergebnis behält die Länge von `video_1` bei, und wenn `audio` auf `original` gesetzt ist, bleibt das Quell-Audio erhalten, statt neuen Ton zu erzeugen.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Kling 4.0: Video Edit“ suchen

**Eingabematerial**

## kling4_gown_input.mp4

In `video_1` laden

## Eingabegrenzen

  * Bilder: mindestens 300 x 300 px, Seitenverhältnis zwischen 2:5 und 5:2, bis zu zehn pro Ausführung, Keyframes eingeschlossen.
  * Videos: jeweils 3 bis 30 Sekunden (3 bis 20 mit `kling-4.0-flash`), alle verbundenen Clips insgesamt 30 Sekunden, mindestens 24 fps, 700 bis 4553 px pro Seite, höchstens 8,294,400 px insgesamt, Seitenverhältnis zwischen 2:5 und 5:2. Eingabeclips müssen SDR sein: Ein HDR-Clip lässt die Ausführung fehlschlagen.
  * In den Bild-, Referenz- und Bearbeitungs-Nodes schlägt die Ausführung fehl, wenn ein Prompt `@ImageN` oder `@VideoN` über die Anzahl der verbundenen Eingänge hinaus nennt.

Alle Parameter sind auf den Referenzseiten der Nodes aufgeführt: [Text to Video](https://docs.comfy.org/built-in-nodes/Kling4TextToVideoNode), [Image to Video](https://docs.comfy.org/built-in-nodes/Kling4ImageToVideoNode), [Reference to Video](https://docs.comfy.org/built-in-nodes/Kling4ReferenceToVideoNode), [Edit Video](https://docs.comfy.org/built-in-nodes/Kling4EditVideoNode).

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/kling/kling-4-0.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/kling/kling-4-0)

[Kling Image 4.0](https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-image-4-0)[Kling 3.0](https://docs.comfy.org/de/tutorials/partner-nodes/kling/kling-3-0)
