---
url: https://docs.comfy.org/de/tutorials/flux/flux-2-klein/
title: FLUX.2 Klein in ComfyUI: Schnelles Text zu Bild und Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:40.456556+00:00
---

# FLUX.2 Klein in ComfyUI: Schnelles Text zu Bild und Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/flux/flux-2-klein/

## Auf dieser Seite

Nach oben

  * Über FLUX.2 [klein]
  * FLUX.2 Klein 4B Workflows
    * FLUX.2 [Klein] 4B: Text zu Bild
    * Einstellungen vergleichen
    * FLUX.2 [Klein] 4B: Bildbearbeitung
    * FLUX.2 [Klein] 4B Distilled: Bildbearbeitung
  * FLUX.2 Klein 4B: Modelldownload
  * FLUX.2 Klein 9B Workflows
    * FLUX.2 [Klein] 9B: Text zu Bild
    * Einstellungen vergleichen
    * FLUX.2 [Klein] 9B: Bildbearbeitung
    * FLUX.2 [Klein] 9B Distilled: Bildbearbeitung
  * FLUX.2 Klein 9B: Modelldownload



FLUX

# FLUX.2 Klein in ComfyUI: Schnelles Text zu Bild und Bildbearbeitung

Seite kopierenSeite kopieren

FLUX.2 Klein 4B in ComfyUI für Text zu Bild und Bearbeitung mit mehreren Referenzen, mit einer distillierten Variante in rund einer Sekunde.

Seite kopierenSeite kopieren

## Über FLUX.2 [klein]

FLUX.2 [Klein] ist das schnellste Modell der FLUX-Familie und vereint Text zu Bild und Bildbearbeitung in einer kompakten Architektur. Es ist für interaktive Workflows, sofortige Vorschauen und latenzkritische Anwendungen konzipiert. Destillierte Varianten liefern eine End-to-End-Inferenz von etwa einer Sekunde und behalten dabei eine hohe Qualität für Bearbeitungen mit einer oder mehreren Referenzen. **Modell-Highlights:**

  * Zwei 4B-Typen: Base (nicht destilliert) für maximale Flexibilität und Fine-Tuning; Distilled (4 Schritte) für geschwindigkeitsorientierte Deployments
  * Leistung: destilliert ~1,2s (5090) · 8,4GB VRAM; Base ~17s (5090) · 9,2GB VRAM
  * Bearbeitungsfunktionen: Stiltransformationen, semantische Bearbeitungen, Ersetzen/Entfernen von Objekten, Komposition mit mehreren Referenzen, iterative Bearbeitungen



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

## FLUX.2 Klein 4B Workflows

### FLUX.2 [Klein] 4B: Text zu Bild

![Vorschau des FLUX.2 Klein 4B Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_klein_text_to_image-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow auf Comfy Cloud ausführen

## 4B Text-zu-Bild-Workflow

Laden Sie den Text-zu-Bild-Workflow für FLUX.2 Klein 4B herunter.

**Beispielausgabe** ![FLUX.2 Klein 4B Text-zu-Bild-Beispiel](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_klein_text_to_image.png)

#### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und Seed mit unterschiedlichen CFG-Werten und Schrittanzahlen, wobei Sampler und Scheduler auf euler und Flux2Scheduler festgelegt sind. Das umrandete Bild verwendet die Standardeinstellungen der Vorlage. Lesen Sie eine Zeile von links nach rechts, um zu sehen, was sich durch den CFG-Wert ändert, und eine Spalte von oben nach unten, um zu sehen, was mehr Schritte bewirken. ![FLUX.2 Klein 4B mit CFG 1 bis 10 und vier Schrittanzahlen, mit euler und Flux2Scheduler. Die Standardeinstellung der Vorlage ist umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/flux2-klein-4b.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=82716954b50ca1bc0e94c8f99aecc4ed) Das vollständige Raster im Comfy Hub enthält jede Kombination aus CFG, Schritten, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um dessen Workflow mit diesen Einstellungen zu laden.

## Das vollständige Einstellungsraster öffnen

4.800 Bilder dieses Workflows im Comfy Hub, ein Prompt und ein Seed.

### FLUX.2 [Klein] 4B: Bildbearbeitung

![Vorschau des Basis-Workflows für die Bildbearbeitung mit FLUX.2 Klein 4B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_klein_image_edit_4b_base-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow auf Comfy Cloud ausführen

## 4B-Basis für Bildbearbeitung

Laden Sie den Workflow zur Bildbearbeitung mit dem 4B-Basismodell herunter.

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## robed_women.png

`LoadImage`-Node 76 · `robed_women.png`

## pink_tone_chair.png

`LoadImage`-Node 81 · `pink_tone_chair.png`

![robed_women.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/robed_women.png)![pink_tone_chair.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pink_tone_chair.png)

**Beispielausgabe** ![FLUX.2 Klein 4B: Beispiel für die Bildbearbeitung \(Basis\)](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/image_flux2_klein_image_edit_4b_base.png)

### FLUX.2 [Klein] 4B Distilled: Bildbearbeitung

![Vorschau des Workflows zur Bildbearbeitung mit FLUX.2 Klein 4B distilled](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_klein_image_edit_4b_distilled-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow auf Comfy Cloud ausführen

## 4B Bildbearbeitung Distilled

Laden Sie den schnellen, destillierten 4B-Workflow zur Bildbearbeitung herunter.

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## handbag_white.png

`LoadImage`-Node 76 · `handbag_white.png`

## comfy_logo_blue.png

`LoadImage`-Node 81 · `comfy_logo_blue.png`

![handbag_white.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/handbag_white.png)![comfy_logo_blue.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/comfy_logo_blue.png)

**Beispielausgabe** ![Beispielausgabe der Bildbearbeitung mit FLUX.2 Klein 4B distilled](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_klein_image_edit_4b_distilled.png)

## FLUX.2 Klein 4B: Modelldownload

## qwen_3_4b.safetensors

Text-Encoder für 4B-Modelle.

## flux-2-klein-base-4b-fp8.safetensors

Diffusionsmodell (4B Basis).

## flux-2-klein-4b-fp8.safetensors

Diffusionsmodell (4B destilliert).

## flux2-vae.safetensors

VAE für 4B-Modelle.

**Speicherort der 4B-Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── qwen_3_4b.safetensors
    │   ├── 📂 diffusion_models/
    │   │      ├── flux-2-klein-base-4b-fp8.safetensors
    │   │      └── flux-2-klein-4b-fp8.safetensors
    │   └── 📂 vae/
    │          └── flux2-vae.safetensors
    

## FLUX.2 Klein 9B Workflows

### FLUX.2 [Klein] 9B: Text zu Bild

![Vorschau des Text-zu-Bild-Workflows für FLUX.2 Klein 9B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_text_to_image_9b-1.webp)

## Auf Comfy Cloud ausführen

Führen Sie diesen Workflow auf Comfy Cloud aus

## 9B Workflow für Text zu Bild

Laden Sie den Text-zu-Bild-Workflow für FLUX.2 Klein 9B herunter.

**Beispielausgabe** ![Beispiel für Text zu Bild mit FLUX.2 Klein 9B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_text_to_image_9b.png)

#### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und denselben Seed mit unterschiedlichen CFG-Werten und Schrittanzahlen, während Sampler und Scheduler auf euler und Flux2Scheduler festgelegt sind. Das umrandete Bild verwendet die Standardeinstellungen der Vorlage. Lesen Sie eine Zeile entlang, um zu sehen, was sich durch CFG ändert, und eine Spalte hinunter, um zu sehen, was weitere Schritte bewirken. ![FLUX.2 Klein 9B mit CFG 1 bis 10 und vier Schrittanzahlen, mit euler und Flux2Scheduler. Die Standardeinstellung der Vorlage ist umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/flux2-klein-9b.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=cfc4c05bc9c53f93ceb2811fa3fcfe46) Das vollständige Raster auf dem Comfy Hub enthält jede Kombination aus CFG, Schritten, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die beiden anderen fest und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um dessen Workflow mit diesen Einstellungen zu laden.

## Das vollständige Einstellungsraster öffnen

4.800 Bilder dieses Workflows auf dem Comfy Hub, ein Prompt und ein Seed.

### FLUX.2 [Klein] 9B: Bildbearbeitung

![Vorschau des Basis-Workflows für die Bildbearbeitung mit FLUX.2 Klein 9B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_klein_image_edit_9b_base-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow auf Comfy Cloud ausführen

## 9B Image Edit Base

Laden Sie den Workflow zur Bildbearbeitung mit dem 9B-Basismodell herunter.

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## car_interior_white.jpeg

`LoadImage`-Node 76 · `car_interior_white.jpeg`

## comfy_logo_blue.png

`LoadImage`-Node 81 · `comfy_logo_blue.png`

![car_interior_white.jpeg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/car_interior_white.jpeg)![comfy_logo_blue.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/comfy_logo_blue.png)

**Beispielausgabe** ![Beispielausgabe des Basis-Workflows für die Bildbearbeitung mit FLUX.2 Klein 9B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/image_flux2_klein_image_edit_9b_base.png)

### FLUX.2 [Klein] 9B Distilled: Bildbearbeitung

![Vorschau des destillierten Bildbearbeitungs-Workflows mit FLUX.2 Klein 9B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_klein_image_edit_9b_distilled-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow auf Comfy Cloud ausführen

## 9B-Bildbearbeitung, destilliert

Laden Sie den schnellen, destillierten 9B-Workflow zur Bildbearbeitung herunter.

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage` Nodes hoch:

## bold_outfit_woman.jpeg

`LoadImage` Node 76 · `bold_outfit_woman.jpeg`

## handbag_white.png

`LoadImage` Node 121 · `handbag_white.png`

![bold_outfit_woman.jpeg](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/bold_outfit_woman.jpeg)![handbag_white.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/handbag_white.png)

**Beispielausgabe** ![Beispiel für die destillierte Bildbearbeitung mit FLUX.2 Klein 9B](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_klein_image_edit_9b_distilled.png)

## FLUX.2 Klein 9B: Modelldownload

Für die Diffusionsmodelle besuchen Sie das Repository von BFL, akzeptieren die Vereinbarung und laden die Modelle anschließend herunter.

## flux-2-klein-base-9b-fp8.safetensors

Diffusionsmodell (9B Basis).

## flux-2-klein-9b-fp8.safetensors

Diffusionsmodell (9B destilliert).

## qwen_3_8b_fp8mixed.safetensors

Text-Encoder für 9B-Modelle.

## flux2-vae.safetensors

VAE für 9B-Modelle.

**Speicherort der 9B-Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │      ├── flux-2-klein-9b-fp8.safetensors
    │   │      └── flux-2-klein-base-9b-fp8.safetensors
    │   ├── 📂 text_encoders/
    │   │      └── qwen_3_8b_fp8mixed.safetensors
    │   └── 📂 vae/
    │          └── flux2-vae.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/flux/flux-2-klein.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/flux/flux-2-klein)

[FLUX.2 Dev](https://docs.comfy.org/de/tutorials/flux/flux-2-dev)[FLUX.1 Krea Dev](https://docs.comfy.org/de/tutorials/flux/flux1-krea-dev)
