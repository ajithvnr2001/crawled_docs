---
url: https://docs.comfy.org/de/tutorials/flux/flux-1-uso/
title: ByteDance USO in ComfyUI: Workflows f\u00fcr Stil- und Subjektreferenzen - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:39.984782+00:00
---

# ByteDance USO in ComfyUI: Workflows für Stil- und Subjektreferenzen - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/flux/flux-1-uso/

## Auf dieser Seite

Nach oben

  * Nativer ByteDance USO Workflow in ComfyUI
    * Referenzbild-Generierung mit FLUX.1 Dev USO
    * 1\. Workflow und Eingaben
    * 2\. Links zu den Modellen
    * 3\. Anweisungen für den Workflow
    * 4\. Zusätzliche Hinweise



FLUX

# ByteDance USO in ComfyUI: Workflows für Stil- und Subjektreferenzen

Seite kopierenSeite kopieren

ByteDance USO in ComfyUI auf FLUX.1-dev nutzen: Identität eines Subjekts bewahren, Stil aus Referenzbildern übertragen oder beides kombinieren.

Seite kopierenSeite kopieren

**USO (Unified Style-Subject Optimized)** ist ein Modell, das vom UXO-Team bei ByteDance entwickelt wurde und stilgesteuerte sowie subjektgesteuerte Generierungsaufgaben vereint. Aufgebaut auf der FLUX.1-dev-Architektur erreicht das Modell sowohl Stilähnlichkeit als auch Subjektkonsistenz durch disentangled Learning und Style Reward Learning (SRL). USO unterstützt drei Hauptansätze:

  * **Subjektgesteuert** : Subjekte in neue Szenen einfügen und dabei die Identität konsistent halten
  * **Stilgesteuert** : Künstlerische Stile anhand von Referenzbildern auf neue Inhalte anwenden
  * **Kombiniert** : Subjekt- und Stilreferenz gleichzeitig verwenden

**Weiterführende Links**

  * [Projektseite](https://bytedance.github.io/USO/)
  * [GitHub](https://github.com/bytedance/USO)
  * [Modellgewichte](https://huggingface.co/bytedance-research/USO)



## Nativer ByteDance USO Workflow in ComfyUI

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

### Referenzbild-Generierung mit FLUX.1 Dev USO

Steuern Sie mit Referenzbildern sowohl Stil als auch Subjekt. Behalten Sie das Gesicht Ihrer Figur bei und ändern Sie den künstlerischen Stil, oder wenden Sie künstlerische Stile auf neue Szenen an. ![Vorschau des FLUX.1 Dev USO Referenzbild-Workflows](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/flux1_dev_uso_reference_image_gen-1.webp)

## Auf Comfy Cloud ausführen

Diesen Workflow auf Comfy Cloud ausführen

## Workflow herunterladen

Laden Sie das Workflow-JSON herunter und ziehen Sie es in ComfyUI

**Eingabematerialien** Laden Sie diese Datei in den passenden `LoadImage` Node hoch:

## flux1_dev_uso_reference_image_gen_input_image.png

`LoadImage` Node 47 · `flux1_dev_uso_reference_image_gen_input_image.png`

![flux1_dev_uso_reference_image_gen_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux1_dev_uso_reference_image_gen_input_image.png)

**Beispielausgabe**

![Eingabebild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/flux1_dev_uso_reference_image_gen_input_image.png)![Beispielausgabe von FLUX.1 Dev USO](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/flux1_dev_uso_reference_image_gen.png)

### 1\. Workflow und Eingaben

### 2\. Links zu den Modellen

**Checkpoints**

  * [flux1-dev-fp8.safetensors](https://huggingface.co/Comfy-Org/flux1-dev/blob/main/flux1-dev-fp8.safetensors)

**LoRAs**

  * [uso-flux1-dit-lora-v1.safetensors](https://huggingface.co/Comfy-Org/USO_1.0_Repackaged/blob/main/split_files/loras/uso-flux1-dit-lora-v1.safetensors)

**model_patches**

  * [uso-flux1-projector-v1.safetensors](https://huggingface.co/Comfy-Org/USO_1.0_Repackaged/blob/main/split_files/model_patches/uso-flux1-projector-v1.safetensors)

**clip_visions**

  * [sigclip_vision_patch14_384.safetensors](https://huggingface.co/Comfy-Org/sigclip_vision_384/blob/main/sigclip_vision_patch14_384.safetensors)

Laden Sie alle Modelle herunter und legen Sie sie in den folgenden Verzeichnissen ab:
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── flux1-dev-fp8.safetensors
    │   ├── 📂 loras/
    │   │   └── uso-flux1-dit-lora-v1.safetensors
    │   ├── 📂 model_patches/
    │   │   └── uso-flux1-projector-v1.safetensors
    │   ├── 📂 clip_visions/
    │   │   └── sigclip_vision_patch14_384.safetensors
    

### 3\. Anweisungen für den Workflow

![Anweisungen für den Workflow](https://mintcdn.com/dripart/3zBG7o3F8mQK7Rdk/images/tutorial/flux/flux1_uso_reference_image_gen.jpg?fit=max&auto=format&n=3zBG7o3F8mQK7Rdk&q=85&s=60e1dc7cccd4b732ff2a6e24767d7630)

  1. Modelle laden: 
     * 1.1 Stellen Sie sicher, dass im `Load Checkpoint` Node `flux1-dev-fp8.safetensors` geladen ist
     * 1.2 Stellen Sie sicher, dass im `LoraLoaderModelOnly` Node `dit_lora.safetensors` geladen ist
     * 1.3 Stellen Sie sicher, dass im `ModelPatchLoader` Node `projector.safetensors` geladen ist
     * 1.4 Stellen Sie sicher, dass im `Load CLIP Vision` Node `sigclip_vision_patch14_384.safetensors` geladen ist
  2. Inhaltsreferenz: 
     * 2.1 Klicken Sie auf `Upload`, um das von uns bereitgestellte Eingabebild hochzuladen
     * 2.2 Der `ImageScaleToMaxDimension` Node skaliert Ihr Eingabebild für die Inhaltsreferenz. 512px erhalten mehr Merkmale der Figur, aber wenn Sie nur den Kopf der Figur als Eingabe verwenden, nimmt die Figur im fertigen Ausgabebild oft zu viel Platz ein. Mit 1024px erzielen Sie deutlich bessere Ergebnisse.
  3. Im Beispiel verwenden wir nur die Bildeingabe `content reference`. Wenn Sie die Bildeingabe `style reference` nutzen möchten, können Sie mit `Ctrl-B` die markierte Node-Gruppe umgehen.
  4. Schreiben Sie Ihren Prompt oder behalten Sie den Standardwert bei
  5. Legen Sie bei Bedarf die Bildgröße fest
  6. Der EasyCache Node dient der Beschleunigung der Inferenz, kostet aber auch etwas Qualität und Details. Sie können ihn mit `Ctrl+B` umgehen, wenn Sie ihn nicht benötigen.
  7. Klicken Sie auf die Schaltfläche `Run` oder verwenden Sie die Tastenkombination `Ctrl(Cmd) + Enter`, um den Workflow auszuführen



### 4\. Zusätzliche Hinweise

  1. Nur Stilreferenz:

Derselbe Workflow, den wir bereitstellen, enthält auch eine Variante, die nur die Stilreferenz verwendet. ![Workflow](https://mintcdn.com/dripart/6BfRVG5RoFiMLPEQ/images/tutorial/flux/flux1_uso_reference_image_gen_style_reference_only.jpg?fit=max&auto=format&n=6BfRVG5RoFiMLPEQ&q=85&s=d5f16dbe97ac74b1bf01587aaabe12b8) Der einzige Unterschied ist, dass wir den `content reference` Node ersetzt haben und nur einen `Empty Latent Image` Node verwenden.

  2. Sie können auch die gesamte Gruppe `Style Reference` umgehen und den Workflow als Text-zu-Bild-Workflow verwenden. Das heißt, dieser Workflow bietet 4 Varianten:


  * Nur die Inhalts- (Subjekt-)Referenz verwenden
  * Nur die Stilreferenz verwenden
  * Inhalts- und Stilreferenz gemischt
  * Als Text-zu-Bild-Workflow



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/flux/flux-1-uso.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/flux/flux-1-uso)

[Flux.1 Text-zu-Bild](https://docs.comfy.org/de/tutorials/flux/flux-1-text-to-image)[Flux.1 fill dev](https://docs.comfy.org/de/tutorials/flux/flux-1-fill-dev)
