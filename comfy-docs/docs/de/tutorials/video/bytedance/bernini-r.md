---
url: https://docs.comfy.org/de/tutorials/video/bytedance/bernini-r/
title: Bernini-R in ComfyUI: Bilder und Videos mit Referenz bearbeiten - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:54.866202+00:00
---

# Bernini-R in ComfyUI: Bilder und Videos mit Referenz bearbeiten - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/video/bytedance/bernini-r/

## Auf dieser Seite

Nach oben

  * Einführung in ComfyUI Bernini-R
  * Modelle installieren
  * Beispiel-Workflows
  * 1\. Bildbearbeitung
    * Schritte zum Ausführen
  * 2\. Videobearbeitung
    * Schritte zum Ausführen
  * Community-Ressourcen



ByteDance

# Bernini-R in ComfyUI: Bilder und Videos mit Referenz bearbeiten

Seite kopierenSeite kopieren

Bilder und Videos in ComfyUI mit ByteDance Bernini-R bearbeiten: ein reines Renderer-Modell auf Wan-2.2-Basis, das Referenzen ohne LoRA-Training einbindet.

Seite kopierenSeite kopieren

# Einführung in ComfyUI Bernini-R

[Bernini-R](https://github.com/bytedance/Bernini) ist ByteDances **reines Renderer-Modell** von Wan 2.2 für die In-Context-Konditionierung mit Bildern und Videos. Es verwendet mehrere Konditionierungs-Streams (Quellvideo, Referenzbilder, Referenzvideo), um die Generierung zu steuern. Ein LoRA-Training oder Fine-Tuning ist nicht erforderlich. Wichtigste Funktionen:

  * **Mehrere Aufgabentypen in einem Modell** : Bild- und Videogenerierung, Bearbeitung, Relighting, Restyling, Einfügen von Motiven
  * **In-Context-Konditionierung** : Referenzbilder und -videos wirken als visuelle Prompts und werden als Tokens injiziert
  * **Leichtgewichtig** : reines Renderer-Modell. Kein diffusionsbasiertes Text-zu-Video-Backbone.
  * **Flexible Eingänge** : einzelne oder mehrere Referenzbilder, Video zu Video, referenzgestützte Bearbeitung

Bernini-R unterstützt die folgenden Aufgabentypen:

Aufgabe| Eingänge| Beschreibung  
---|---|---  
**t2v**|  Text-Prompt| Text-zu-Video-Generierung  
**v2v**|  Quellvideo| Video-zu-Video-Restyling  
**rv2v**|  Quellvideo + Referenzbild(er)| Referenzgestützte Videobearbeitung (Relighting, Einfügen von Motiven)  
**r2v**|  Nur Referenzbild(er)| Referenz-zu-Video-Generierung  
**img**|  Quellbild + Text-Prompt| Bildbearbeitung (Relighting, Restyling, Einfügen von Motiven)  
**ads2v**|  Quellvideo + Referenzvideo| Bild- oder Videoinhalt in das Quellvideo einfügen  
  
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

ComfyUI unterstützt Bernini-R-Nodes jetzt nativ. Stellen Sie sicher, dass Sie vor dem Start auf die neueste Version von [ComfyUI](https://github.com/Comfy-Org/ComfyUI) aktualisiert haben.

## Modelle installieren

Laden Sie die erforderlichen Modellgewichte herunter und speichern Sie sie in den entsprechenden ComfyUI-Ordnern: **text_encoders:**

  * [umt5_xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors?download=true)

**vae:**

  * [Wan2_1_VAE_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/Wan2_1_VAE_bf16.safetensors?download=true)

**loras:**

  * [lightx2v_T2V_14B_cfg_step_distill_v2_lora_rank64_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/blob/main/lightx2v_T2V_14B_cfg_step_distill_v2_lora_rank64_bf16.safetensors?download=true)

**diffusion_models:**

  * [wan2.2_bernini_r_fp16.safetensors](https://huggingface.co/Comfy-Org/Bernini-R/blob/main/wan2.2_bernini_r_fp16.safetensors)


    
    
    ComfyUI/
    ├── models/
    │   ├── text_encoders/
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── vae/
    │   │   └── Wan2_1_VAE_bf16.safetensors
    │   ├── loras/
    │   │   └── lightx2v_T2V_14B_cfg_step_distill_v2_lora_rank64_bf16.safetensors
    │   ├── diffusion_models/
    │   │   └── wan2.2_bernini_r_fp16.safetensors
    

## Beispiel-Workflows

* * *

## 1\. Bildbearbeitung

**Was er macht:** Generieren Sie ein bearbeitetes Bild mit passender Beleuchtung und sehen Sie sich einen Vorher-Nachher-Vergleich nebeneinander an. Ideal für die Neuausleuchtung von Porträts und Produkten, konsistente Beleuchtung über Fotoserien hinweg und E-Commerce-Katalogfotografie. ![Vorschau des Bernini-R-Workflows zur Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_bernini_r_image_editing-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Bernini-R“ suchen

**Eingabematerialien**

## Eingabebild

Laden Sie das Standard-Eingabebild herunter oder verwenden Sie Ihr eigenes.

## Referenzbild

Laden Sie das Standard-Referenzbild herunter oder verwenden Sie Ihr eigenes.

### Schritte zum Ausführen

  1. **Aufgabentyp auswählen** : Wählen Sie Ihre Aufgabe (Image Editing, Subject to Image usw.).
  2. **Eingänge verbinden** : Laden Sie das Quellbild und optionale Referenzbilder.
  3. **Prompt schreiben** : Beschreiben Sie die gewünschte Bearbeitung.
  4. **Ausführen** : Klicken Sie auf Queue oder verwenden Sie `Cmd+Enter`.

**Eingabe „Referenzbild“:** Verwenden Sie diese für **Subject to Image** , wenn Sie ein oder mehrere Referenzbilder benötigen (Motiv, Outfit, Szene, Requisiten). Verwenden Sie im Prompt `image0`, `image1`, …, um auf jedes Bild zu verweisen. Für **Image Editing** ist diese Eingabe nicht erforderlich: Diese Aufgabe verwendet stattdessen `source_image`.

## Mehr über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

* * *

## 2\. Videobearbeitung

**Funktion:** Generieren Sie mit Bernini-R ein bearbeitetes Video mit konsistenter Neuausleuchtung. Verbinden Sie ein Quellvideo, optionale Referenzbilder oder ein Referenzvideo, wählen Sie den Aufgabentyp, schreiben Sie einen Prompt und führen Sie den Workflow aus. ![Vorschau des Workflows Bernini-R Video Editing](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_bernini_r_video_editing-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Bernini-R“ suchen

**Eingabematerialien**

## Eingabevideo

Laden Sie das Standard-Eingabevideo herunter oder verwenden Sie Ihr eigenes.

## Referenzbild

Laden Sie das Standard-Referenzbild herunter oder verwenden Sie Ihr eigenes.

### Schritte zum Ausführen

  1. **Quellvideo laden** : Verbinden Sie Ihr Eingabevideo.
  2. **(Optional) Referenzen laden** : Referenzbilder oder Referenzvideo
  3. **Aufgabentyp auswählen** : v2v, rv2v, r2v oder ads2v
  4. **Prompt schreiben** : Beschreiben Sie die gewünschte Bearbeitung.
  5. **Ausführen** : Klicken Sie auf Queue oder verwenden Sie `Cmd+Enter`.

**Eingabe „Referenzbild“:** Verwenden Sie diese, wenn eine Aufgabe ein oder mehrere Referenzbilder benötigt (rv2v, r2v, Outfits aus mehreren Teilen). Jedes gebündelte Bild wird zu einem eigenen In-Context-Token. Nennen Sie `image0`, `image1`, … im Prompt, wenn die Referenzen unterschiedliche Rollen spielen.

## Mehr über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie den Workflow anpassen und erweitern.

* * *

## Community-Ressourcen

  * [Bernini GitHub (bytedance/Bernini)](https://github.com/bytedance/Bernini): Forschungsarbeit und Aufgabendokumentation
  * [Comfy-Org/Bernini-R](https://huggingface.co/Comfy-Org/Bernini-R): Offizielle ComfyUI-Modellgewichte
  * [Bernini: Latent Semantic Planning for Video Diffusion](https://arxiv.org/abs/2605.22344): Forschungsarbeit



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/video/bytedance/bernini-r.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/video/bytedance/bernini-r)

[Wan2.1 FLF2V](https://docs.comfy.org/de/tutorials/video/wan/wan-flf)[Hunyuan Video](https://docs.comfy.org/de/tutorials/video/hunyuan/hunyuan-video)
