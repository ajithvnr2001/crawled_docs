---
url: https://docs.comfy.org/de/tutorials/flux/flux-2-dev/
title: FLUX.2 Dev in ComfyUI: Text zu Bild und Produkt-Mockups - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:40.203142+00:00
---

# FLUX.2 Dev in ComfyUI: Text zu Bild und Produkt-Mockups - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/flux/flux-2-dev/

## Auf dieser Seite

Nach oben

  * Über FLUX.2
  * FLUX.2 Dev
  * FLUX.2 Dev Text zu Bild
    * Einstellungen vergleichen
  * Produkt-Mockup
  * Modell-Links



FLUX

# FLUX.2 Dev in ComfyUI: Text zu Bild und Produkt-Mockups

Seite kopierenSeite kopieren

FLUX.2 Dev in ComfyUI: fotorealistische Bilder bis 4 MP, konsistente Referenzen, lesbarer Text und Produkt-Mockup-Workflows.

Seite kopierenSeite kopieren

## Über FLUX.2

[FLUX.2](https://bfl.ai/blog/flux-2) ist ein Bildmodell der nächsten Generation von [Black Forest Labs](https://blackforestlabs.ai/), das fotorealistische Ergebnisse mit bis zu 4 MP und deutlich besseren Details bei Beleuchtung, Haut, Stoffen und Händen liefert. Es bietet zusätzlich eine zuverlässige Konsistenz über mehrere Referenzen hinweg (bis zu 10 Bilder), eine präzisere Bearbeitung, ein besseres visuelles Verständnis und Textwiedergabe auf professionellem Niveau. **Wichtigste Funktionen:**

  * **Konsistenz über mehrere Referenzen:** Bewahrt Identität, Produktgeometrie, Texturen, Materialien, Garderobe und die beabsichtigte Komposition zuverlässig über mehrere Ausgaben hinweg
  * **Fotorealismus in hoher Auflösung:** Erzeugt Bilder mit bis zu 4 MP inklusive realistischem Lichtverhalten, räumlichem Verständnis und physikalisch stimmigen Details
  * **Kontrolle auf professionellem Niveau:** Exakte Posensteuerung, markengenaue Farben per Hex-Code, jedes Seitenverhältnis und strukturierte Prompts für programmatische Workflows
  * **Nutzbare Textwiedergabe:** Erzeugt sauberen, lesbaren Text in UI-Oberflächen, Infografiken und mehrsprachigen Inhalten

**Verfügbare Modelle:**

  * **FLUX.2 Dev:** Open-Source-Modell (wird in diesem Tutorial verwendet)
  * **FLUX.2 Pro:** API-Version von Black Forest Labs



In diesem Workflow verwenden wir quantisierte Gewichte. Das ursprüngliche FLUX.2-Repository finden Sie [hier](https://huggingface.co/black-forest-labs/FLUX.2-dev/).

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

## FLUX.2 Dev

Generieren Sie fotorealistische Bilder mit Konsistenz über mehrere Referenzen und professioneller Textdarstellung. ![Vorschau des FLUX.2 Dev Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2-1.webp)

## Auf Comfy Cloud ausführen

Öffnen Sie diesen Workflow direkt in Comfy Cloud

## Workflow herunterladen

Laden Sie die JSON-Workflowdatei für die lokale Verwendung herunter

**Eingabematerialien** Laden Sie diese Datei in den `LoadImage`-Node **46** hoch:

## Eingabebild für FLUX.2 Dev

`LoadImage`-Node 46 · `image_flux2_input_image.png`

![Eingabebild für FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_flux2_input_image.png)![Beispielausgabe von FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2.png)

## FLUX.2 Dev Text zu Bild

Text zu Bild mit verbesserter Beleuchtung, Materialien und realistischen Details. Es sind keine Eingabebilder erforderlich. ![Vorschau des FLUX.2 Dev Text-zu-Bild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_text_to_image-1.webp)

## Auf Comfy Cloud ausführen

Öffnen Sie diesen Workflow direkt in Comfy Cloud

## Workflow herunterladen

Laden Sie die JSON-Workflowdatei zur lokalen Verwendung herunter

**Beispielausgabe** ![FLUX.2 Dev Text-zu-Bild-Beispiel](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_text_to_image.png)

### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und Seed mit unterschiedlichen Guidance-Werten und Schrittanzahlen, wobei Sampler und Scheduler auf euler und Flux2Scheduler festgelegt sind. Das umrandete Bild verwendet die Standardeinstellungen der Vorlage. Lesen Sie eine Zeile von links nach rechts, um zu sehen, was sich durch die Guidance ändert, und eine Spalte von oben nach unten, um zu sehen, was mehr Schritte bewirken. ![FLUX.2 Dev mit Guidance 1 bis 10 und vier Schrittanzahlen, mit euler und Flux2Scheduler. Die Standardeinstellung der Vorlage ist umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/flux2-dev.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=db377234fffb882a8681c3ca82be2fac) Das vollständige Raster auf dem Comfy Hub enthält jede Kombination aus Guidance, Schritten, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest, und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um dessen Workflow mit diesen Einstellungen zu laden.

## Vollständiges Einstellungsraster öffnen

4.800 Bilder dieses Workflows auf dem Comfy Hub, ein Prompt und ein Seed.

## Produkt-Mockup

Erstellen Sie Produkt-Mockups, indem Sie Designmuster mit Multi-Referenz-Konsistenz auf Verpackungen, Tassen und andere Produkte anwenden. ![FLUX.2 Dev Produkt-Mockup Workflow-Vorschau](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux2_fp8-1.webp)

## Auf Comfy Cloud ausführen

Öffnen Sie diesen Workflow direkt in Comfy Cloud

## Workflow herunterladen

Laden Sie die JSON-Workflow-Datei für die lokale Nutzung herunter

**Eingabematerialien** Laden Sie diese Dateien in die passenden `LoadImage`-Nodes hoch:

## Input Ref Image für FLUX.2 Dev

`LoadImage`-Node 42 · `image_flux2_input_ref_image.png`

## Input Illustration für FLUX.2 Dev

`LoadImage`-Node 46 · `image_flux2_input_Illustration.png`

![Input Ref Image für FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_flux2_input_ref_image.png)![Input Illustration für FLUX.2 Dev](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/image_flux2_input_Illustration.png)

**Beispielausgabe** ![FLUX.2 Dev Produkt-Mockup Ausgabe](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux2_fp8.png)

## Modell-Links

**text_encoders**

  * [mistral_3_small_flux2_bf16.safetensors](https://huggingface.co/Comfy-Org/flux2-dev/blob/main/split_files/text_encoders/mistral_3_small_flux2_bf16.safetensors)

**diffusion_models**

  * [flux2_dev_fp8mixed.safetensors](https://huggingface.co/Comfy-Org/flux2-dev/blob/main/split_files/diffusion_models/flux2_dev_fp8mixed.safetensors)

**vae**

  * [flux2-vae.safetensors](https://huggingface.co/Comfy-Org/flux2-dev/blob/main/split_files/vae/flux2-vae.safetensors)

**Modellspeicherort**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 text_encoders/
    │   │      └── mistral_3_small_flux2_bf16.safetensors
    │   ├── 📂 diffusion_models/
    │   │      └── flux2_dev_fp8mixed.safetensors
    │   └── 📂 vae/
    │          └── flux2-vae.safetensors
    

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/flux/flux-2-dev.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/flux/flux-2-dev)

[FLUX 3 Klein](https://docs.comfy.org/de/tutorials/flux/flux-3-klein)[FLUX.2 Klein](https://docs.comfy.org/de/tutorials/flux/flux-2-klein)
