---
url: https://docs.comfy.org/de/tutorials/image/ming-image/ming-image-0-1-design/
title: Ming Image 0.2 Design: Text zu Bild und Bildbearbeitung in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:25.291217+00:00
---

# Ming Image 0.2 Design: Text zu Bild und Bildbearbeitung in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/ming-image/ming-image-0-1-design/

## Auf dieser Seite

Nach oben

  * Was Ming Image 0.2 Design gut kann
  * Beispielausgaben
  * Text-zu-Bild-Workflow für Ming Image 0.2 Design
    * Schritte zum Ausführen des Workflows
    * Modelle herunterladen
    * Einstellungen vergleichen
  * Ming Image 0.2 Design: Workflow zur Bildbearbeitung
  * Prompt-Leitfaden
  * Loslegen



Ming Image

# Ming Image 0.2 Design: Text zu Bild und Bildbearbeitung in ComfyUI

Seite kopierenSeite kopieren

Design-Layouts mit lesbarem Text und Transparenz generieren oder ein Foto zu einem Design-Layout umwandeln mit Ming Image 0.2 Design in ComfyUI

Seite kopierenSeite kopieren

**Ming Image 0.2 Design** ist ein Text-zu-Bild- und Bildbearbeitungsmodell mit 6B Parametern und offenen Gewichten von inclusionAI (Ant Group), veröffentlicht unter der MIT-Lizenz. Es zielt auf Designarbeit statt auf fotografischen Realismus: UI-Screens, Infografiken, Poster und andere Layouts, die viel Text tragen. Die Ausgaben sind RGBA mit einem echten Alpha-Kanal, sodass ein transparentes Ergebnis direkt in eine Designdatei übernommen werden kann. Der Workflow setzt eine Stufe zur Prompt-Umschreibung vor den Sampler. Qwen3.8-27B erweitert eine kurze Idee vor dem Sampling zu einer strukturierten Layout-Beschreibung, und der Enhancer lässt sich abschalten, wenn Sie Ihren Text genau wie eingegeben senden möchten. **Weiterführende Links**

  * [inclusionAI/Ming-Image (GitHub)](https://github.com/inclusionAI/Ming-Image)
  * [Comfy-Org/Ming-Image (Hugging Face)](https://huggingface.co/Comfy-Org/Ming-Image)
  * [inclusionAI/Ming-Image-0.2-Design (Hugging Face)](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)



## Was Ming Image 0.2 Design gut kann

  * **Lange, strukturierte Layouts** : Seiten, Poster und Infografiken mit vielen Abschnitten, die Abschnitt für Abschnitt zusammengesetzt werden
  * **Textwiedergabe** : Im Prompt in Anführungszeichen gesetzte Zeichenfolgen werden genau befolgt, sodass Beschriftungen, Preise und Überschriften lesbar bleiben
  * **Transparente Ausgabe** : RGBA-Bilder mit einem echten Alpha-Kanal für das Compositing isolierter Elemente
  * **Bildbearbeitung** : Ein Foto neu inszenieren oder aus Referenzbildern und Begrenzungsrahmen als gestaltete Komposition neu aufbauen
  * **Prompt-Umschreibung** : Ein anweisungsbefolgendes Vision-Sprachmodell erweitert eine kurze Vorgabe zu einer detaillierten Layoutbeschreibung
  * **Offene Gewichte** : MIT-lizenziert, sodass die Checkpoints frei verwendet und feinabgestimmt werden können



## Beispielausgaben

Text-zu-Bild-Generierung eines textlastigen Layouts, gespeichert als eine einzelne PNG-Datei: ![Ming Image 0.2 Design Beispiel für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_ming_image_01_design_t2i.png)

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

## Text-zu-Bild-Workflow für Ming Image 0.2 Design

Generieren Sie eine Design-Komposition aus einem Text-Prompt, wobei das Modell Layout, Typografie und Hintergrundtransparenz übernimmt. ![Vorschau des Text-zu-Bild-Workflows für Ming Image 0.2 Design](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ming_image_01_design_t2i-1.webp)

## Workflow herunterladen

Laden Sie die JSON herunter oder suchen Sie in der Vorlagenbibliothek nach „Ming Image 0.2 Design: Text to Image“

### Schritte zum Ausführen des Workflows

  1. Betreten Sie das Subgraph **Text to Image (Ming Image 0.2 Design)** über die Schaltfläche **Enter subgraph** am unteren Rand dieses Nodes
  2. Schreiben Sie Ihren Prompt in das Feld `prompt`, beschreiben Sie das Layout Abschnitt für Abschnitt und setzen Sie jeden Text, der gerendert werden soll, in Anführungszeichen
  3. Wählen Sie den Canvas mit dem Node `ResolutionSelector`: 2048 x 2048 liefert die beste Qualität, 1024 x 1024 ist schneller
  4. Lassen Sie den Prompt-Enhancer aktiviert, damit Qwen3.8-27B Ihren Prompt erweitert, oder schalten Sie `enable_PE` aus, um Ihren Text genau wie eingegeben zu senden
  5. Stellen Sie den Prompt in die Warteschlange. Das dekodierte Bild erscheint im Node `PreviewImage`
  6. Für einen transparenten Hintergrund stellen Sie Ihrem Prompt eine RGBA-Phrase voran, zum Beispiel `RGBA, 4-channel, transparent background`



### Modelle herunterladen

## ming_image_0.2_design_int8_convrot.safetensors

Diffusionsmodell für Ming Image 0.2 Design (wird von der Vorlage geladen).

## ming_image_0.2_ling_mini_2.0_int8_convrot.safetensors

Text-Encoder für Ming Image 0.2 Design (wird von der Vorlage geladen).

## qwen3.8_27b_w4a8.safetensors

Text-Encoder zum Umschreiben von Prompts, der vom Prompt-Enhancer verwendet wird.

## ming_image_vae_bf16.safetensors

VAE für Ming Image 0.2 Design.

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── ming_image_0.2_design_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   ├── ming_image_0.2_ling_mini_2.0_int8_convrot.safetensors
    │   │   └── qwen3.8_27b_w4a8.safetensors
    │   └── 📂 vae/
    │       └── ming_image_vae_bf16.safetensors
    

Dasselbe Repository veröffentlicht außerdem einen bf16-Build des Diffusionsmodells, [ming_image_0.2_design_bf16.safetensors](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/diffusion_models/ming_image_0.2_design_bf16.safetensors), und einen w4a8-Text-Encoder, [ming_image_0.2_ling_mini_2.0_w4a8.safetensors](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/text_encoders/ming_image_0.2_ling_mini_2.0_w4a8.safetensors).

### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und denselben Seed bei unterschiedlichen CFG-Werten und Schrittanzahlen, wobei Sampler und Scheduler auf euler und simple festgelegt sind. Das umrandete Bild verwendet die Standardeinstellungen der Vorlage. Die Vorlage hat keine CFG-Einstellung, was hier CFG 1 entspricht. Lesen Sie eine Zeile entlang, um zu sehen, was CFG verändert, und eine Spalte hinunter, um zu sehen, was mehr Schritte verändern. ![Ming Image mit CFG 1 bis 10 und vier Schrittanzahlen, mit euler und simple. Die Standardeinstellung der Vorlage ist umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/ming-image.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=34e8aee810056c23bff4fa678765fcd5) Das vollständige Raster auf dem Comfy Hub enthält jede Kombination aus CFG, Schritten, Sampler und Scheduler. Wählen Sie aus, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest, und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um seinen Workflow mit diesen Einstellungen zu laden.

## Das vollständige Raster der Einstellungen öffnen

4.400 Bilder dieses Workflows auf dem Comfy Hub, mit einem Prompt und einem Seed.

## Ming Image 0.2 Design: Workflow zur Bildbearbeitung

Bearbeiten Sie ein vorhandenes Bild oder setzen Sie ein Foto als gestaltetes Layout neu zusammen. Verbinden Sie Referenzbilder, zeichnen Sie Rechtecke darauf, und der mitgelieferte Subgraph wandelt Ihre Rechtecke und Ihr Layout-JSON in die Beschreibung um, die das Modell liest. ![Vorschau des Workflows zur Bildbearbeitung mit Ming Image 0.2 Design](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ming_image_01_design_image_edit-1.webp)

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Ming Image 0.2 Design: Image Edit“ suchen

## yellow_arch_daisy_field.png

Beispielfoto zur Bearbeitung. Ersetzen Sie es durch Ihr eigenes Bild

Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, wird die Datei für Sie geladen. Wenn Sie stattdessen das heruntergeladene JSON importieren, laden Sie `yellow_arch_daisy_field.png` herunter und wählen Sie es im Node **LoadImage** aus.

  * **Referenzbilder** : bis zu acht (`image_1` bis `image_8`); nur `image_1` ist erforderlich
  * **Eingabegröße** : Aktivieren Sie den Node `Resize Image/Mask` (wählen Sie ihn aus und drücken Sie `Ctrl-B`), wenn das Bild größer als 2048 x 2048 ist
  * **Gewichte** : Die Vorlage für die Bildbearbeitung lädt das Diffusionsmodell, den Textencoder und den VAE aus Modell-Downloads. Der Encoder zum Umschreiben des Prompts wird nicht verwendet
  * **Prompt** : Beschreiben Sie die Bearbeitung in einfacher Sprache, oder behalten Sie den Rechteck-Builder und lassen Sie ihn Mings Bildunterschrift im Figma-Stil schreiben



## Prompt-Leitfaden

  * [Prompt-Umschreibung für Text zu Bild](https://github.com/inclusionAI/Ming-Image#text-to-image-prompt-rewriting): die offizielle Prompt-Struktur und der System-Prompt des Rewriters, den der Enhancer dieses Workflows verwendet
  * [Tipp zur Erzeugung transparenter Hintergründe](https://github.com/inclusionAI/Ming-Image#transparent-background-generation-tip): die festen RGBA-Phrasen, die Sie einem Prompt voranstellen



## Loslegen

  1. Aktualisieren Sie ComfyUI auf die neueste Version. Der Support für Ming Image 0.2 ist in den neuesten ComfyUI-Builds enthalten.
  2. Gehen Sie zur Vorlagenbibliothek und suchen Sie nach `Ming Image 0.2 Design`.



Comfy Desktop und Comfy Cloud folgen den stabilen Releases. Ein Modell, das nur in den neuesten ComfyUI-Builds unterstützt wird, ist dort daher möglicherweise noch nicht verfügbar.

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/ming-image/ming-image-0-1-design.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/ming-image/ming-image-0-1-design)

[Mage-Flow](https://docs.comfy.org/de/tutorials/image/mage-flow/mage-flow)[Chroma1](https://docs.comfy.org/de/tutorials/image/chroma/chroma1)
