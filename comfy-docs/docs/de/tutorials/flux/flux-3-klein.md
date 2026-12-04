---
url: https://docs.comfy.org/de/tutorials/flux/flux-3-klein/
title: FLUX 3 Image Klein in ComfyUI: Text zu Bild und Bearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:40.603768+00:00
---

# FLUX 3 Image Klein in ComfyUI: Text zu Bild und Bearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/flux/flux-3-klein/

## Auf dieser Seite

Nach oben

  * Über FLUX.3 [klein]
  * FLUX 3 Image Klein Workflows
    * FLUX 3 Image Klein: Text zu Bild
    * Einstellungen vergleichen
    * FLUX 3 Image Klein Distilled: Text zu Bild
    * Einstellungen vergleichen
    * FLUX 3 Image Klein: Bildbearbeitung
    * FLUX 3 Image Klein Distilled: Bildbearbeitung
  * FLUX 3 Image Klein: Modelldownload
  * Prompting und Referenz-Tipps



FLUX

# FLUX 3 Image Klein in ComfyUI: Text zu Bild und Bearbeitung

Seite kopierenSeite kopieren

FLUX.3 [klein] lokal in ComfyUI: Open-Weights-Text-zu-Bild und Bildbearbeitung per Anweisung mit destilliertem Checkpoint für schnelle 4–16-Schritt-Läufe.

Seite kopierenSeite kopieren

## Über FLUX.3 [klein]

FLUX.3 [klein] ist das Open-Weights-Bildmodell FLUX.3 von Black Forest Labs für lokales ComfyUI: Text zu Bild und instruktionsgesteuerte Bildbearbeitung in einer Familie, mit einem vollständigen Checkpoint und einer schrittweise destillierten Variante für schnellere Läufe mit 4–16 Schritten. Die Gewichte sind auf Hugging Face unter der FLUX Kommunity License verfügbar. Einmal herunterladen, auf Ihrer eigenen GPU ausführen: kein API-Schlüssel und keine Credits pro Bild. Sie benötigen stattdessen den gehosteten Weg? FLUX.3 läuft auch als Partner Node über [FLUX 3 Image](https://docs.comfy.org/de/tutorials/partner-nodes/black-forest-labs/flux-3-image) (Abrechnung pro Bild). Verwenden Sie die lokalen klein-Gewichte auf Ihrer GPU; verwenden Sie den Partner Node, wenn Sie das gehostete Modell ohne Download möchten. **Modell-Highlights:**

  * Text zu Bild und Bildbearbeitung mit denselben Gewichten; Bearbeitungen benötigen einen Instruktions-Prompt plus Referenzbilder
  * Zwei Checkpoints: das vollständige FLUX 3 Image Klein und Distilled für Guidance-freies Sampling in 4–16 Schritten
  * Multi-Referenz-Prompting über `<ref_image_0>`, `<ref_image_1>` und so weiter
  * Optionaler Qwen3.5 9B Prompt-Upsampler, der kurze Anfragen vor der Generierung zu vollständigen Bildbeschreibungen erweitert
  * Einzeldatei-Checkpoints in bf16, int8 (convrot) und nvfp4, mit einem Qwen3-VL-4B Text Encoder und dem FLUX.2 VAE

**Lizenz** : [FLUX Kommunity License](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy/blob/main/LICENSE.md) **Versionsanforderung** : FLUX 3 Klein-Vorlagen benötigen ComfyUI 0.41.0 oder neuer (im 0.41.1-Backport enthalten, ComfyUI#17070).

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

## FLUX 3 Image Klein Workflows

### FLUX 3 Image Klein: Text zu Bild

Generieren Sie ein Bild allein aus einem Prompt, ohne Eingabedateien. Der Workflow ist ein Subgraph: Öffnen Sie ihn, um die Loader, den Sampler und die Größe des Canvas zu erreichen. ![Vorschau des Workflows FLUX 3 Image Klein Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux3_klein_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “FLUX 3 Image Klein: Text to Image” suchen

  1. Geben Sie Ihren Prompt in das Widget für den positiven Prompt des Subgraph ein
  2. Legen Sie `width` und `height` fest oder wählen Sie ein Format aus `ResolutionSelector` (standardmäßig 1:1 quadratisch)
  3. Passen Sie `steps` (standardmäßig 50) und `cfg` (standardmäßig 3.5) an
  4. Der Prompt-Upsampler ist standardmäßig aktiv, daher wird ein kurzer Prompt vor dem Sampling vom Qwen3.5 9B Upsampler erweitert. Schalten Sie `enable_prompt_upsampler` aus, um stattdessen aus Ihren eigenen Worten zu generieren
  5. Klicken Sie auf **Queue**. Das Bild wird vom Node `SaveImage` in `ComfyUI/output/` gespeichert



#### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und Seed mit unterschiedlichen CFG-Werten und Schrittanzahlen, wobei Sampler und Scheduler auf euler und simple festgelegt sind. Das umrandete Bild kommt dem Standard der Vorlage, CFG 3.5, am nächsten. Lesen Sie zeilenweise, um zu sehen, was CFG verändert, und spaltenweise, um zu sehen, was mehr Schritte verändern. ![FLUX 3 Image Klein mit CFG 1 bis 10 und vier Schrittanzahlen, mit euler und simple. Das Bild, das dem Standard der Vorlage am nächsten kommt, ist umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/flux3-klein.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=5a3ceedb37793a2f9ea1a109b9e2bc55) Das vollständige Raster auf dem Comfy Hub enthält jede Kombination aus CFG, Schritten, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um dessen Workflow mit diesen Einstellungen zu laden.

## Vollständiges Raster der Einstellungen öffnen

4.380 Bilder dieses Workflows auf dem Comfy Hub, ein Prompt und ein Seed.

### FLUX 3 Image Klein Distilled: Text zu Bild

Generieren Sie mit dem schrittweise destillierten Checkpoint ein Bild aus einem Prompt. Er läuft in 16 Schritten ohne Guidance. Prompt-Upsampling ist standardmäßig aktiviert, sodass ein kurzer Prompt vor dem Sampling zu einer vollständigen Bildbeschreibung erweitert wird. ![Vorschau des Workflows FLUX 3 Image Klein Distilled Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux3_klein_distilled_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “FLUX 3 Image Klein Distilled: Text to Image” suchen

  1. Geben Sie Ihren Prompt ein. Die Vorlage führt zuerst ein Upsampling durch, daher reicht eine kurze Beschreibung aus
  2. Legen Sie `steps` zwischen 4 und 16 fest (standardmäßig 16). Der destillierte Checkpoint läuft mit `cfg` 1, daher bringt es nichts, `cfg` zu erhöhen
  3. Wählen Sie im `ResolutionSelector` einen Frame aus
  4. Klicken Sie auf **Queue** , um das Bild zu generieren

**Beispielausgabe** ![Beispiel für FLUX 3 Image Klein Distilled Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux3_klein_distilled_t2i.png)

#### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und denselben Seed mit unterschiedlichen CFG-Werten und Schrittanzahlen, wobei Sampler und Scheduler auf euler und simple festgelegt sind. Das umrandete Bild verwendet die Standardeinstellungen der Vorlage. Lesen Sie eine Zeile entlang, um zu sehen, was sich durch CFG ändert, und eine Spalte hinunter, um zu sehen, was mehr Schritte ändern. ![FLUX 3 Image Klein Distilled mit CFG 1 bis 10 und vier Schrittanzahlen, mit euler und simple. Die Standardeinstellung der Vorlage ist umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/flux3-klein-distilled.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=57f4cd7f5982675322c9d937d71b67c6) Das vollständige Raster auf dem Comfy Hub enthält jede Kombination aus CFG, Schritten, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um dessen Workflow mit diesen Einstellungen zu laden.

## Das vollständige Einstellungsraster öffnen

4.400 Bilder dieses Workflows auf dem Comfy Hub, ein Prompt und ein Seed.

### FLUX 3 Image Klein: Bildbearbeitung

Bearbeiten Sie ein Foto anhand eines Anweisungs-Prompts, wobei das Originalbild als Referenz verbunden ist. Die Anweisung ersetzt den Inhalt der Referenz: Hier ändert der Prompt die Kleiderfarbe in Rot, während alles andere unverändert bleibt. ![Vorschau des Workflows zur Bildbearbeitung mit FLUX 3 Image Klein](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux3_klein_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “FLUX 3 Image Klein: Image Edit” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## fashion_portrait_blue_silk_gown_vis.png

`LoadImage`-Node 54 · `fashion_portrait_blue_silk_gown_vis.png`

![fashion_portrait_blue_silk_gown_vis.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/fashion_portrait_blue_silk_gown_vis.png)

  1. Laden Sie Ihr Quellbild im `LoadImage`-Node
  2. Verbinden Sie es mit `Set Reference Multi Latent`. Die erste Referenz ist `<ref_image_0>` im Prompt, die nächste ist `<ref_image_1>` und so weiter
  3. Schreiben Sie die Bearbeitung als vollständige Beschreibung des Ergebnisses in den Node `FLUX 3 Image Layout Prompt`. Im mitgelieferten Beispiel lautet der Prompt `In <ref_image_0>, change the dress color <obj_1> to red`
  4. Passen Sie den Canvas mit `Empty Flux 2 Latent` an (1024 x 1024 in der Vorlage), wenn Sie eine andere Ausgabegröße wünschen
  5. Klicken Sie auf **Queue**. `ImageCompare` zeigt die Eingabe und das Ergebnis nebeneinander

**Beispielausgabe**

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/fashion_portrait_blue_silk_gown_vis.png)![Beispielausgabe der Bildbearbeitung mit FLUX 3 Image Klein](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_flux3_klein_image_edit.png)

### FLUX 3 Image Klein Distilled: Bildbearbeitung

Bearbeiten Sie ein Bild mit dem schrittweise destillierten Checkpoint: ein Referenzbild, ein Anweisungs-Prompt, 16 Schritte und keine Guidance. ![Vorschau des Workflows für die Bildbearbeitung mit FLUX 3 Image Klein Distilled](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_flux3_klein_distilled_image_edit-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “FLUX 3 Image Klein Distilled: Image Edit” suchen

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage`-Node hoch:

## woman_gold_earring_teal_top_portrait.png

`LoadImage`-Node 11 · `woman_gold_earring_teal_top_portrait.png`

![woman_gold_earring_teal_top_portrait.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/woman_gold_earring_teal_top_portrait.png)

  1. Laden Sie das Bild, das Sie bearbeiten möchten, und verbinden Sie es mit `Set Reference Multi Latent`
  2. Schreiben Sie den Bearbeitungs-Prompt in den Node `FLUX 3 Image Layout Prompt`. Das mitgelieferte Beispiel ersetzt einen Ohrring und beschreibt den neuen im Detail, inklusive dessen, was nicht erscheinen darf
  3. Halten Sie `steps` im Bereich von 4 bis 16 und lassen Sie `cfg` bei 1
  4. Klicken Sie auf **Queue** und vergleichen Sie die Eingabe mit dem Ergebnis in `ImageCompare`



## FLUX 3 Image Klein: Modelldownload

Die FLUX 3 Klein-Gewichte liegen im zugriffsbeschränkten Repository [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy). Öffnen Sie es, akzeptieren Sie die Lizenzvereinbarung und laden Sie dann die Dateien herunter. Die Vorlagen verwenden die int8-Einzeldatei-Checkpoints (convrot); bf16- und nvfp4-Versionen derselben Checkpoints liegen im selben Repository.Die Vorlagen laden die int8-Builds, um den Speicherbedarf klein zu halten. Mit mehr als 24 GB VRAM können Sie den bf16-Build desselben Checkpoints (`flux3-image-klein-base-bf16.safetensors`, bzw. `flux3-image-klein-bf16.safetensors` für den destillierten Checkpoint) und den bf16-Prompt-Upsampler einsetzen: Beide folgen langen Prompts genauer.

## flux3-image-klein-base-int8-convrot.safetensors

Diffusionsmodell, vollständiger Checkpoint von FLUX 3 Image Klein. Die Vorlagen für Text zu Bild und Bildbearbeitung laden diese Datei.

## flux3-image-klein-int8-convrot.safetensors

Diffusionsmodell, schritt-destillierter Checkpoint für 4 bis 16 Schritte.

## qwen3vl_4b_int8_convrot.safetensors

Text-Encoder für beide Checkpoints. Laden Sie ihn mit `CLIPLoader` und dem Typ `flux3`.

## qwen3.5_9b_flux3_prompt_upsampler_w4a8.safetensors

Prompt-Upsampler für kurze Prompts. Alle vier Vorlagen laden ihn.

## flux2-vae.safetensors

VAE für FLUX 3 Klein. Das VAE von FLUX.2.

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │      ├── flux3-image-klein-base-int8-convrot.safetensors
    │   │      └── flux3-image-klein-int8-convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │      ├── qwen3vl_4b_int8_convrot.safetensors
    │   │      └── qwen3.5_9b_flux3_prompt_upsampler_w4a8.safetensors
    │   └── 📂 vae/
    │          └── flux2-vae.safetensors
    

## Prompting und Referenz-Tipps

  * **Beschreiben Sie das Ergebnis, nicht die Änderung.** Die Bildbearbeitungs-Vorlagen erwarten eine vollständige Bildbeschreibung des fertigen Bildes, in die die Änderung eingebettet ist. Deshalb beschreiben die Beispiele das neue Objekt ausführlich, statt „change this“ zu sagen.
  * **Das Prompt-Feld ist`FLUX 3 Image Layout Prompt`.** In beiden Bildbearbeitungs-Vorlagen kommt der Text von `Positive Prompt` über eine Verbindung an, daher hat dieser Node kein eigenes Feld. Geben Sie den Text im Layout-Prompt-Node ein: Standardmäßig schreibt der Upsampler Ihren Text zuerst in eine Bildbeschreibung um, und wenn Sie den `If/Else Switch` einschalten, wird er unverändert an den Sampler weitergegeben.
  * **Referenzen werden beiden Conditionings hinzugefügt.** Verbinden Sie zusätzliche Bilder der Reihe nach mit `Set Reference Multi Latent`, sprechen Sie sie als `<ref_image_0>`, `<ref_image_1>` und so weiter an, und fügen Sie jedes davon sowohl dem positiven als auch dem negativen Prompt hinzu, so wie es die Referenz-Pipeline tut.
  * **Die Referenzgröße ist ein Kostenfaktor.** Die Vorlagen ändern die Größe jeder Referenz auf etwa 1 Megapixel, und das Ausgabe-Latent übernimmt diese Größe. Wenn Sie Referenzen in ihrer nativen Größe belassen, was die eigene Pipeline von Black Forest Labs bis etwa 16 Megapixel tut, bleibt mehr Detail in der Bearbeitung erhalten, allerdings zu höheren Kosten.
  * **Die Schrittzahl hängt vom Checkpoint ab.** Der vollständige Checkpoint läuft in den Vorlagen mit 50 Schritten, mit Guidance 3.5 bei Text zu Bild und 1 bei der Bildbearbeitung. Der schrittdestillierte Checkpoint läuft mit 16 Schritten und einer festen Guidance von 1; verwenden Sie ihn, wenn Sie einen schnellen Durchlauf möchten.
  * **Die Boxen erreichen das Modell über`Flux3LayoutPrompt`.** `Create Bounding Boxes` gibt die Boxen an seinem `elements`-Ausgang aus, und `Flux3LayoutPrompt` hängt sie als JSON-Layout-Tabelle mit einer `id`, einer `bbox` und einer `desc` pro Box an den Prompt an. Boxen werden in der Reihenfolge, in der Sie sie zeichnen, als `obj_1`, `obj_2` und so weiter nummeriert; zeichnen Sie daher das Hintergrundelement zuerst. Verweisen Sie im Prompt mit `<obj_1>` auf eine Box, um die Wörter an diese Box zu binden. Wenn keine Boxen gezeichnet sind, gibt der Node den Prompt unverändert zurück.
  * **Die Bildbearbeitungs-Vorlagen leiten die Boxen über einen Schalter.** `Flux3LayoutPrompt` speist `ComfySwitchNode`, und der Ausgang des Schalters ist der Text-Prompt am Sampler. Der Schalter liegt standardmäßig auf der Upsampler-Verzweigung, deren System-Prompt schlichte Prosa ohne JSON, Koordinaten oder Tokens in spitzen Klammern verlangt, sodass die Box-Tabelle umgeschrieben wird. Setzen Sie den Schalter auf `true`, um den Layout-Prompt unverändert an das Modell zu senden.
  * **Die Vorlagen für Text zu Bild lassen den Layout-Ausgang unverbunden.** Er führt nur zu `Preview Any`. Geben Sie den Prompt in `Flux3LayoutPrompt` ein und ziehen Sie dann seinen `prompt`-Ausgang auf die Prompt-Eingabe des Subgraphs. Schalten Sie zuerst `enable_prompt_upsampler` aus, sonst schreibt der Qwen3.5-Upsampler diesen Text einschließlich der Layout-Tabelle vor dem Sampling um.
  * **Decken Sie für Text zu Bild den gesamten Canvas mit einer Box ab.** Schreiben Sie die Szene in die Beschreibung dieser Box. Das Modell erhält dann eine Platzierungszeile für den gesamten Frame statt Text ohne Layoutinformationen.
  * **Halten Sie den Box-Canvas im Seitenverhältnis der Ausgabe.** Box-Koordinaten werden als Bruchteile der `width` und `height` von `Create Bounding Boxes` gespeichert, daher muss das Verhältnis übereinstimmen, nicht die Pixelgröße. In den Bildbearbeitungs-Vorlagen folgt die Ausgabe der Referenz: `Set Reference Multi Latent` ändert die Größe der ersten Referenz auf 1 Megapixel und gibt sie als `empty_latent` zurück, und der `Empty Flux 2 Latent`-Node dort ist nicht verbunden. Passen Sie den Box-Canvas an die Referenz an.
  * **Farben stammen aus der Beschreibung der Box.** Die Palette im Box-Editor wird ignoriert, nennen Sie die Farben daher in der Beschreibung.



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/flux/flux-3-klein.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/flux/flux-3-klein)

[MOSS-Image](https://docs.comfy.org/de/tutorials/image/moss-image/moss-image)[FLUX.2 Dev](https://docs.comfy.org/de/tutorials/flux/flux-2-dev)
