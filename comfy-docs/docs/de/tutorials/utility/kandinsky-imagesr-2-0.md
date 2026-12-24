---
url: https://docs.comfy.org/de/tutorials/utility/kandinsky-imagesr-2-0/
title: Kandinsky ImageSR 2.0: KI-Bild-Upscaling um bis zu 4x in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:44.055590+00:00
---

# Kandinsky ImageSR 2.0: KI-Bild-Upscaling um bis zu 4x in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/utility/kandinsky-imagesr-2-0/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
  * Bild-Upscale: Kandinsky ImageSR 2.0
    * Einstellungen und Grenzen
    * Modelldownloads
    * Ausführen
  * Verwandte Seiten



Hochskalieren & Wiederherstellen

# Kandinsky ImageSR 2.0: KI-Bild-Upscaling um bis zu 4x in ComfyUI

Seite kopierenSeite kopieren

Mit Kandinsky ImageSR 2.0 Bilder in ComfyUI bis 4x hochskalieren: einstufiger Diffusion-Upscaler, Textur ohne Prompt neu aufgebaut, große Ausgaben gekachelt für den VRAM.

Seite kopierenSeite kopieren

Kandinsky ImageSR 2.0 ist ein Ein-Schritt-Diffusions-Upscaler vom Kandinsky-Team. Er schärft ein Bild ohne Text-Prompt: Das Modell ändert die Größe des Bildes auf den Zielfaktor, sagt feine Textur in einem einzigen Diffusionsschritt voraus und gleicht anschließend die Farben wieder an das Original an. Der Gedanke ist originalgetreue Verbesserung statt Neugenerierung. Die Quelle behält ihre Komposition, daher besteht die Aufgabe darin, die Details wiederherzustellen, die beim Ändern der Größe verloren gehen, oder bei 2x und 4x plausible Haar-, Stoff- und Laubtexturen zu erzeugen.

## Modell-Highlights

  * **Upscale um 1, 2 oder 4** : Faktor 1 verbessert das Bild in Originalgröße, 2 und 4 vergrößern, und ein 4x-Durchlauf liefert sechzehnmal so viele Pixel
  * **Kein Prompt erforderlich** : Das Modell liest das Bild, daher gibt es nichts zu beschreiben und nichts falsch zu machen
  * **Ein Sampling-Schritt** : Ein einzelner Euler-Schritt, wobei die Kreativitätseinstellung festlegt, wie viele neue Details hinzugefügt werden dürfen
  * **Farben bleiben erhalten** : Das Ergebnis wird wieder an die Quelle angeglichen, und die Stärke des Abgleichs ist anpassbar, wenn Sie die eigene Farbe des Modells wünschen
  * **Kachelung für große Ausgaben** : Das Bild wird in überlappende Kacheln zerlegt, sodass ein großes Upscale im verfügbaren VRAM bleibt

**Lizenz** : MIT. **Herkunft der Gewichte** : Das Modell wird von kandinskylab in [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) veröffentlicht, und der INT8-ConvRot-Export, den dieser Workflow lädt, befindet sich in [kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot). Der Workflow läuft mit in ComfyUI integrierten Nodes, ohne Custom-Node-Paket. **Versionsanforderung** : Die Vorlage erfordert ComfyUI 0.50.0 oder neuer.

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

## Bild-Upscale: Kandinsky ImageSR 2.0

Vergrößern Sie ein Foto eines Blau-gelb-Aras und rekonstruieren Sie die Federdetails. Die Vorlage lädt die kleineren INT8-ConvRot-Gewichte, und die beiden Bereiche von **Bilder vergleichen** zeigen die Quelle neben dem Ergebnis. ![Vorschau des Kandinsky ImageSR 2.0 Workflows für Bild-Upscale](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_kandinsky_imagesr_2_0_upscale_image-1.webp)

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Image Upscale: Kandinsky ImageSR 2.0“ suchen

**Eingabematerialien**

## blue_gold_macaw.png

In `LoadImage` laden. Jedes Bild ist als Ausgangspunkt geeignet

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, wird die Datei für Sie geladen. Wenn Sie stattdessen das heruntergeladene JSON importieren, laden Sie `blue_gold_macaw.png` herunter und wählen Sie es in `LoadImage` aus. **Beispielausgabe**

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/blue_gold_macaw.png)![Beispielausgabe für den Upscale mit Kandinsky ImageSR 2.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_kandinsky_imagesr_2_0_upscale_image.png)

### Einstellungen und Grenzen

  * **Upscale-Faktor** : `1`, `2` oder `4`. Faktor 1 behält den Canvas bei und ergänzt nur Details
  * **Creativity** (0 bis 8, Vorlagenwert 4): Höhere Werte erfinden mehr Textur. Senken Sie ihn für Text, Gesichter und Logos und prüfen Sie das Ergebnis in **Bilder vergleichen**
  * **Enable tiling** : in der Vorlage deaktiviert. Es reduziert den Spitzenspeicherbedarf bei großen Ausgaben. Beginnen Sie mit Kacheln von 1.024 px und einer Überlappung von 256 px, also einem Viertel der Kachel, um Nähte abzumildern
  * **Color match strength** : bei `1` entspricht das Ergebnis exakt der Quelle. Senken Sie den Wert, um mehr von der eigenen Farbe des Modells zu behalten



### Modelldownloads

## Diffusionsmodell: Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors

In `ComfyUI/models/diffusion_models/` ablegen. Die INT8-ConvRot-Transformation, die die Vorlage lädt

## VAE: ae.safetensors

In `ComfyUI/models/vae/` ablegen. Der FLUX.1-VAE, mit dem der Upscaler kodiert und dekodiert
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors
    │   └── 📂 vae/
    │       └── ae.safetensors
    

### Ausführen

  1. Aktualisieren Sie ComfyUI auf Version 0.50.0 oder neuer
  2. Öffnen Sie die Vorlage in der Vorlagenbibliothek oder importieren Sie das JSON und wählen Sie die beiden heruntergeladenen Dateien aus
  3. Wählen Sie den Upscale-Faktor und die Creativity und reihen Sie den Workflow dann in die Warteschlange ein

Der Workflow ist ein Subgraph: Mit **Subgraph betreten** gelangen Sie zu den Loadern, dem Scheduler und den Kacheleinstellungen. Die gespeicherte Datei wird in der skalierten Größe geschrieben.

## Verwandte Seiten

  * [Image Upscale](https://docs.comfy.org/de/tutorials/utility/image-upscale): die weiteren Bild-Upscaler in ComfyUI
  * [SeedVR2](https://docs.comfy.org/de/tutorials/utility/seedvr2): ein Einschritt-Diffusions-Upscaler für Bilder und Videos
  * [Kandinsky 5](https://docs.comfy.org/de/tutorials/video/kandinsky/kandinsky-5): das Videomodell desselben Teams



Zuletzt geändert am 24. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/utility/kandinsky-imagesr-2-0.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/utility/kandinsky-imagesr-2-0)

[Bild-Upscaling](https://docs.comfy.org/de/tutorials/utility/image-upscale)[Video-Upscaling](https://docs.comfy.org/de/tutorials/utility/video-upscale)
