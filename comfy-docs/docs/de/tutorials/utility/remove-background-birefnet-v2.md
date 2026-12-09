---
url: https://docs.comfy.org/de/tutorials/utility/remove-background-birefnet-v2/
title: BiRefNet v2 in ComfyUI: Hintergrundentfernung, die Haare, Dr\u00e4hte und d\u00fcnne Kanten erh\u00e4lt - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:11:58.806553+00:00
---

# BiRefNet v2 in ComfyUI: Hintergrundentfernung, die Haare, Drähte und dünne Kanten erhält - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/utility/remove-background-birefnet-v2/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
  * Mit BiRefNet v2 den Hintergrund entfernen
  * BiRefNet v2 Modelle herunterladen
  * Loslegen



Segmentierung & Hintergrund

# BiRefNet v2 in ComfyUI: Hintergrundentfernung, die Haare, Drähte und dünne Kanten erhält

Seite kopierenSeite kopieren

Entfernen Sie Hintergründe in ComfyUI mit BiRefNet v2. Vier Checkpoints, ein RGBA-Ausschnitt plus rohe Maske und ein Erweitern-Regler für Maskenkanten.

Seite kopierenSeite kopieren

BiRefNet v2 ist die zweite Generation von BiRefNet, einem Modell zur Hintergrundentfernung, das dünne Strukturen bewahrt: einzelne Haarsträhnen, Drähte, Mesh, die feinen Kanten, die sonst verschwinden. Laden Sie ein Foto, und Sie erhalten den Freisteller mit transparentem Hintergrund plus die Matte, sodass Sie prüfen können, was erhalten geblieben ist.

## Modell-Highlights

  * **Feinere Kanten** : Haare, Fell, Drähte und Mesh bleiben beim Freistellen erhalten
  * **Ein klares Motiv** : Am besten funktioniert es bei einem Bild mit einem Motiv, auf das Sie zeigen können
  * **Vier Checkpoints** : allgemeine Freistellungen, eine schnelle Lite-Variante, große Fotos und Motive, die mit dem Hintergrund verschmelzen
  * **Kantenkontrolle** : `expand` vergrößert oder verkleinert die Maske, und `0` behält sie genau so bei, wie das Modell sie erzeugt hat
  * **Läuft lokal** : nativ in ComfyUI unterstützt, keine zusätzlichen Nodes zu installieren

**Lizenz** : Der Modellcode steht unter MIT. Die Checkpoints sind aus den Gewichten von [BiRefNet-V2](https://huggingface.co/ZhengPeng7/BiRefNet-V2-DIS5K) des Autors neu gepackt, die auf einem DINOv3-Backbone aufbauen, das eine eigene Lizenz mitbringt. **Was veröffentlicht ist** : Diese vier sind die Gewichte der Benchmarks aus dem Paper (DIS5K, hochauflösende saliente Objekte, getarnte Objekte). Gewichte für den allgemeinen Einsatz zur alltäglichen Hintergrundentfernung und zum Matting sind noch nicht veröffentlicht, und der Autor verweist dafür weiterhin auf BiRefNet v1, das [eine eigene Seite](https://docs.comfy.org/de/tutorials/utility/remove-background-birefnet) hat. Paper und Code: [arXiv 2611.11272](https://arxiv.org/abs/2611.11272) und [ZhengPeng7/BiRefNet-V2](https://github.com/ZhengPeng7/BiRefNet-V2). Vier Checkpoints decken unterschiedliche Aufträge ab. Die Vorlage lädt den allgemeinen; tauschen Sie den Wert im Model Loader aus, um zu wechseln.

Checkpoint| Größe| Verwenden für  
---|---|---  
`birefnet_v2_dis5k_bf16`| 596 MB| Allgemeine Freistellungen mit feinen Details. Der Standard  
`birefnet_v2_lite_dis5k_bf16`| 68 MB| Gleiche Aufgabe, etwa doppelt so schnell, etwas weniger präzise  
`birefnet_v2_hrsod_bf16`| 596 MB| Das Hauptmotiv eines großen Fotos  
`birefnet_v2_cod_bf16`| 596 MB| Motive, die mit ihrer Umgebung verschmelzen  
  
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

## Mit BiRefNet v2 den Hintergrund entfernen

Laden Sie ein Foto, und der Workflow liefert die Freistellung mit transparentem Hintergrund sowie die Matte, sodass Sie prüfen können, was beibehalten wurde. ![Vorschau des Workflows zum Entfernen des Hintergrunds mit BiRefNet v2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_birefnet_v2_remove_background-1.webp) ![Beispielausgabe von BiRefNet v2 zum Entfernen des Hintergrunds](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_birefnet_v2_remove_background.png)

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „Remove Background: BiRefNet v2“.

## Eingabebild: snowboarder_airborne.png

Das Foto zum Freistellen, oder verwenden Sie Ihr eigenes. Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, wird es für Sie geladen. Wenn Sie die heruntergeladene JSON-Datei importieren, laden Sie die Datei herunter und wählen Sie sie im Node Load Image aus.

**Kantensteuerung** : Ein positiver Wert für `expand` vergrößert die Matte, ein negativer verkleinert sie. `0` behält die Maskierung genau so bei, wie das Modell sie erzeugt hat. **Große Fotos** : Die Freistellung wird standardmäßig mit 1024 Pixeln berechnet. Für den Checkpoint HRSOD bei einem Foto mit hoher Auflösung erhöhen Sie `resolution` innerhalb des Subgraph auf 2048 oder mehr, da die Maskierung sonst in der kleineren Größe berechnet und anschließend hochskaliert wird. **Matting** : Für weiches Haar-Matting statt einer harten Freistellung verwenden Sie stattdessen BiRefNet v1.

## BiRefNet v2 Modelle herunterladen

Sie benötigen nur den Checkpoint, den Sie verwenden möchten. Alle vier liegen im selben Ordner.

## Modell: birefnet_v2_dis5k_bf16.safetensors

Allgemeine Freisteller, 596 MB. Ablegen in `ComfyUI/models/background_removal/`

## Modell: birefnet_v2_lite_dis5k_bf16.safetensors

Schnelle Variante, 68 MB. Ablegen in `ComfyUI/models/background_removal/`

## Modell: birefnet_v2_hrsod_bf16.safetensors

Hochauflösende Fotos, 596 MB. Ablegen in `ComfyUI/models/background_removal/`

## Modell: birefnet_v2_cod_bf16.safetensors

Getarnte Motive, 596 MB. Ablegen in `ComfyUI/models/background_removal/`

## Loslegen

  1. Aktualisieren Sie ComfyUI auf Version 0.48.0 oder neuer, oder verwenden Sie das neueste [Comfy Desktop](https://www.comfy.org/download)
  2. Suchen Sie in der Vorlagenbibliothek nach `BiRefNet v2`
  3. Laden Sie den `dis5k` Checkpoint und das Beispielfoto herunter
  4. Laden Sie Ihr eigenes Bild im Node Load Image und führen Sie den Workflow aus



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/utility/remove-background-birefnet-v2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/utility/remove-background-birefnet-v2)

[WeVisOne-VL](https://docs.comfy.org/de/tutorials/utility/wevisone-vl)[BiRefNet](https://docs.comfy.org/de/tutorials/utility/remove-background-birefnet)
