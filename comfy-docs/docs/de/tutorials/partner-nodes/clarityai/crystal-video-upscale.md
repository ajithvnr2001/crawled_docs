---
url: https://docs.comfy.org/de/tutorials/partner-nodes/clarityai/crystal-video-upscale/
title: Clarity AI Crystal Video Upscaler in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:44.869847+00:00
---

# Clarity AI Crystal Video Upscaler in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/clarityai/crystal-video-upscale/

## Auf dieser Seite

Nach oben

  * Was Crystal Video Upscaler gut kann
  * Beispielausgabe
  * Verwendung
  * Workflow Crystal Video Upscaler
    * Schritte zum Ausführen
  * Node-Steuerelemente
  * Grenzen
  * Loslegen



Clarity AI

# Clarity AI Crystal Video Upscaler in ComfyUI

Seite kopierenSeite kopieren

Mit dem Clarity AI Crystal Video Upscaler Partner-Node in ComfyUI Videos hochskalieren, Bildrate und Audio bleiben erhalten.

Seite kopierenSeite kopieren

**Clarity AI Crystal Video Upscaler** erhöht die Auflösung eines vorhandenen Clips, anstatt eine neue Szene zu generieren. Er rendert jedes Einzelbild in größerer Auflösung neu und bleibt dabei nah an der Quelle, sodass Gesichter, Kanten und feine Texturen schärfer zurückkommen, statt durch erfundene Details ersetzt zu werden. Er ist gedacht für die Wiederherstellung von komprimiertem oder weichem KI-Video, für das Upscaling generierter Clips für große Bildschirme und um geschnittenem Videomaterial ein saubereres Finish zu geben. In ComfyUI läuft das Modell über den Partner-Node **Clarity AI Crystal Video Upscale**. Es ist ein Cloud-API-Node: Er benötigt ein Comfy-Konto mit Credits und lädt kein lokales Modell herunter. Sie verbinden ein Video und erhalten ein hochskaliertes Video als Ausgabe, wobei Bildrate und Audiospur der Quelle übernommen werden. Die Preise pro Sekunde finden Sie unter [Partner Node pricing](https://docs.comfy.org/de/tutorials/partner-nodes/pricing). Der Node hat einen einzigen Regler, `scale_factor`, der Breite und Höhe jedes Einzelbildes multipliziert. Die Ausgabe ist auf 9 Megapixel pro Einzelbild und 360 Megapixel-Sekunden pro Clip begrenzt. Ein langer Clip oder ein bereits großes Einzelbild wird daher mit einem geringeren Faktor als dem angeforderten hochskaliert, statt fehlzuschlagen.

## Was Crystal Video Upscaler gut kann

  * **Originalgetreue Details** : rendert Frames in größerer Auflösung neu und bleibt dabei nah an der Quelle, statt neuen Inhalt zu erzeugen
  * **Clip bleibt intakt** : Die Bildrate und die Audiospur der Quelle werden übernommen
  * **Eine Einstellung** : `scale_factor` bestimmt, um welchen Faktor die Ausgabe vergrößert wird
  * **Schonende Begrenzung** : Übermäßig große oder lange Clips werden mit einem kleineren Faktor hochskaliert statt abgelehnt



## Beispielausgabe

Beim Upscaling eines Straßenclips auf 2x bleiben Bildrate und Audiospur erhalten: ![Vorschau des Clarity AI Crystal Video Upscaler Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_clarity_ai_crystal_video_upscale-1.webp)

## Verwendung

Dies läuft auf demselben Comfy-Konto und wird mit denselben Credits abgerechnet wie die Ausführung in ComfyUI unten. Unter [Preise für Partner-Nodes](https://docs.comfy.org/de/tutorials/partner-nodes/pricing) finden Sie die Preise pro Modell, und unter [Parallelitätsgrenzen](https://docs.comfy.org/de/tutorials/partner-nodes/concurrency-limits) erfahren Sie, wie viele Anfragen Sie gleichzeitig ausführen können.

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

## Workflow Crystal Video Upscaler

Laden Sie einen Clip, legen Sie den Skalierungsfaktor fest und starten Sie den Workflow. Der Workflow sendet das Video an den Node Clarity AI Crystal Video Upscale und speichert das Ergebnis des Upscale-Vorgangs.

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Clarity AI: Crystal Video Upscaler“ suchen

**Eingabematerial**

## desert_highway_encounter.mp4

In den Node `LoadVideo` laden, der den Node Clarity AI Crystal Video Upscale versorgt

### Schritte zum Ausführen

  1. **Video laden** : Laden Sie Ihren Quellclip im Node **Load Video** hoch oder wählen Sie ihn dort aus
  2. **Skalierungsfaktor festlegen** : Geben Sie einen Wert im Node **Clarity AI Crystal Video Upscale** ein. `2.0` verdoppelt Breite und Höhe
  3. **Auf Warteschlange klicken** oder `Ctrl+Enter` drücken, um zu generieren



## Node-Steuerelemente

Steuerelement| Werte| Auswirkung  
---|---|---  
`video`| ein Video| Quellclip. Die Ausgabe behält ihre Bildrate und Audiospur bei  
`model`| `crystal-video-upscaler`| Das Modell, das der Node aufruft  
`scale_factor`| 1.0 bis 200.0, Standard 2.0| Multipliziert Breite und Höhe der Quelle. Wird automatisch verringert, wenn das Ergebnis das Frame- oder Clip-Limit überschreiten würde  
  
## Grenzen

  * Die Ausgabe ist auf **9 Megapixel pro Frame** und **360 Megapixel-Sekunden pro Clip** begrenzt. Lange Clips und bereits große Frames werden mit einem geringeren Faktor als angefordert skaliert.
  * Jede Seite des Quellvideos ist auf 5120 Pixel begrenzt, und der Skalierungsfaktor wird verringert, um dieses Limit einzuhalten.
  * Clips über 30 fps kosten 2x, über 60 fps 3x und so weiter.



## Loslegen

  1. ComfyUI auf die neueste Version aktualisieren
  2. Zur Vorlagenbibliothek wechseln und nach `Clarity AI: Crystal Video Upscaler` suchen



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/clarityai/crystal-video-upscale.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/clarityai/crystal-video-upscale)

[Vcube](https://docs.comfy.org/de/tutorials/partner-nodes/bytedance/vcube)[Creatify](https://docs.comfy.org/de/tutorials/partner-nodes/creatify/creatify-video)
