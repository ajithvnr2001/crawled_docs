---
url: https://docs.comfy.org/de/tutorials/partner-nodes/viggle/viggle-remix/
title: Viggle Video Remix in ComfyUI: Hauptperson eines Clips durch eine Figur ersetzen, bis zu 90 Sekunden - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:44.722044+00:00
---

# Viggle Video Remix in ComfyUI: Hauptperson eines Clips durch eine Figur ersetzen, bis zu 90 Sekunden - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/viggle/viggle-remix/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
  * Video-Remix: Viggle
  * Video Remix: Viggle Transparent
  * Wichtige Hinweise
  * Loslegen
  * Verwandte Seiten



Viggle

# Viggle Video Remix in ComfyUI: Hauptperson eines Clips durch eine Figur ersetzen, bis zu 90 Sekunden

Seite kopierenSeite kopieren

Viggle Video Remix in ComfyUI ersetzt die Hauptperson eines Videos durch eine Figur aus einem Bild: bis 90 Sekunden, V3/V4, transparentes Alpha-WebM.

Seite kopierenSeite kopieren

**Viggle Video Remix** ersetzt die Hauptperson in einem Clip durch eine Figur aus einem einzelnen Bild. Der Clip behält seine Bewegung und sein Timing, sodass die Performance erhalten bleibt und sich die Figur, die sie ausführt, ändert. Nur die Person vor der Kamera wird ausgetauscht: Andere Personen in der Aufnahme bleiben erhalten. Es handelt sich um einen Cloud-API-Node: Er benötigt ein Comfy-Konto mit Credits und lädt keine Modelldateien lokal herunter. Es werden zwei Vorlagen mitgeliefert: eine, die die ursprüngliche Szene beibehält, und eine, die die Figur mit einer Maskierung zurückgibt, sodass Sie ein transparentes Video exportieren können.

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

## Modell-Highlights

  * **Ein Bild der Figur genügt** : kein Rig, keine Multi-View-Referenz und kein Text-Prompt
  * **Die Bewegung stammt aus dem Clip** : Was die darstellende Person tut, bleibt erhalten, einschließlich Gesten und Timing
  * **Zwei Modellversionen** : `V4` behält die eigenen Proportionen und Details der Figur, `V3` verschlankt sie in Richtung menschlicher Proportionen
  * **Clips bis zu 90 Sekunden** : Der Standard-Node verarbeitet bis zu eineinhalb Minuten, die transparente Variante bis zu einer Minute
  * **Originaler oder einfarbiger Hintergrund** : Behalten Sie die Szene, in der der Clip aufgenommen wurde, oder malen Sie eine Volltonfarbe hinter die Figur
  * **Transparente Ausgabe** : Die transparente Variante fügt eine Maskierung hinzu, sodass die Darbietung über beliebige Inhalte komponiert werden kann



## Video-Remix: Viggle

Übertragen Sie einen zeitgenössischen Tanz auf eine Darstellerin oder einen Darsteller in einer silbernen Jacke und behalten Sie dabei die mitternachtsblaue Bühne bei. Die Vorlage verwendet das Modell `V4` mit dem ursprünglichen Hintergrund.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Video Remix: Viggle” suchen

**Eingabematerialien**

## viggle_midnight_stage.mp4

In `LoadVideo` laden. Der Clip, der die Bewegung und das Timing liefert

## viggle_silver_jacket.png

In `LoadImage` laden. Die Figur, die die Person ersetzt

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, werden beide Dateien für Sie geladen. Wenn Sie stattdessen das heruntergeladene JSON importieren, laden Sie die beiden Dateien herunter und wählen Sie sie in `LoadVideo` und `LoadImage` aus. **Version und Hintergrund auswählen** Lassen Sie `model` auf `V4`, um die Proportionen der Figur zu erhalten. Testen Sie `V3`, wenn eine menschlichere Silhouette besser zur Bewegung passt. Setzen Sie `background` auf `original`, um die Szene beizubehalten, in der der Clip aufgenommen wurde, oder auf `solid` und wählen Sie eine Farbe, um die Figur auf einen einfarbigen Hintergrund zu setzen. Die Vorlage speichert eine MP4-Datei. **Für stabilere Bewegung** Verwenden Sie ein klares Ganzkörperbild der Figur und einen Clip mit nur einer Darstellerin oder einem Darsteller. Achten Sie darauf, dass Hände und Füße sichtbar sind, und wählen Sie blickdichte, eng anliegende Kleidung: Durchsichtiger Stoff und sich überlappende Gliedmaßen verursachen Flackern und verzerrte Kanten.

## Video Remix: Viggle Transparent

Übertragen Sie eine Siegerpose auf einen Rennfahrer und exportieren Sie ein WebM mit einem echten Alpha-Kanal. Die transparente Variante gibt die Frames und eine Maskierung zurück, statt ein fertiges Video zu liefern. ![Vorschau des transparenten Viggle Video Remix Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remix_transparent-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Video Remix: Viggle Transparent“ suchen

**Eingabematerialien**

## viggle_victory.mp4

In `LoadVideo` laden. Der Clip, der die Bewegung und das Timing liefert

## viggle_podium_driver.png

In `LoadImage` laden. Die Figur, die die Person ersetzt

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, werden beide Dateien für Sie geladen. Wenn Sie stattdessen die heruntergeladene JSON-Datei importieren, laden Sie die beiden Dateien herunter und wählen Sie sie in `LoadVideo` und `LoadImage` aus. Der Node gibt Farb-Frames mit 25 fps sowie eine Maskierung zurück, in der Weiß den Hintergrund markiert. Beide Ausgänge gehen an **Bild mit Alpha zusammenführen** , das die weißen Bereiche transparent macht, und **WEBM speichern** schreibt die Datei. Behalten Sie `vp9` und 25 fps in **WEBM speichern** bei: Der Clip enthält kein Audio, und ein Player kann hinter der Figur Schwarz anzeigen. Legen Sie das WebM in einem Editor, der Alpha unterstützt, über eine farbige Ebene, um die Kanten zu prüfen.

## Wichtige Hinweise

Grenze| Video Remix| Video Remix Transparent  
---|---|---  
Clip-Länge| 0,5 bis 90 Sekunden| 0,5 bis 60 Sekunden  
Clip-Größe| bis zu 100 MB| bis zu 100 MB  
Charakterbild| genau eines| genau eines  
Ausgabe| ein Video, Originalszene oder Volltonfarbe| Frames mit 25 fps plus eine Maskierung  
Modellversionen| `V4` (Standard) oder `V3`| `V4` (Standard) oder `V3`  
  
  * **Wer ersetzt wird** : die Hauptperson, die vorne und mittig im Bild steht. Andere Personen bleiben in der Szene
  * **Ungerade Größen** : Ein Clip mit ungerader Breite oder Höhe wird vor dem Hochladen um ein Pixel zugeschnitten
  * **Ein Bild pro Durchlauf** : Ein Batch mit Bildern wird abgelehnt, wählen Sie also eines aus
  * **Seed** : entscheidet nur, ob der Node erneut läuft. Die Ergebnisse bleiben nicht deterministisch, daher liefert derselbe Seed eine neue Variante
  * **Credits** : Beide Nodes rechnen nach der Ausgabedauer ab



## Loslegen

  1. Aktualisieren Sie ComfyUI auf 0.48.0 oder höher: Beide Remix-Vorlagen verwenden diese Nodes
  2. Öffnen Sie die Vorlagenbibliothek und suchen Sie nach `Viggle`
  3. Laden Sie einen Clip und ein Charakterbild, wählen Sie die Modellversion und den Hintergrund und klicken Sie dann auf **Queue**



## Verwandte Seiten

  * [Viggle Remake](https://docs.comfy.org/de/tutorials/partner-nodes/viggle/viggle-remake): ersetzt Personen in einem Clip durch bis zu zehn Charaktere, in drei Modi und mit Driving Clips von bis zu 60 Sekunden
  * [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) und [Parallelitätsgrenzen](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits)



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/viggle/viggle-remix.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/viggle/viggle-remix)

[Vidu Q4 Preview](https://docs.comfy.org/de/tutorials/partner-nodes/vidu/vidu-q4-preview)[Viggle Remake](https://docs.comfy.org/de/tutorials/partner-nodes/viggle/viggle-remake)
