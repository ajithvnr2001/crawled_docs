---
url: https://docs.comfy.org/de/tutorials/image/ideogram/ideogram-4-6/
title: Ideogram 4.6 mit offenen Gewichten in ComfyUI: Text zu Bild und Bildbearbeitung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:11:58.907947+00:00
---

# Ideogram 4.6 mit offenen Gewichten in ComfyUI: Text zu Bild und Bildbearbeitung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/ideogram/ideogram-4-6/

## Auf dieser Seite

Nach oben

  * Modell-Highlights
  * Ideogram 4.6 Text zu Bild
  * Ideogram 4.6 Bildbearbeitung
  * Ideogram 4.6-Modelle herunterladen
  * Loslegen



Ideogram

# Ideogram 4.6 mit offenen Gewichten in ComfyUI: Text zu Bild und Bildbearbeitung

Seite kopierenSeite kopieren

Ideogram 4.6 mit offenen Gewichten in ComfyUI: Text zu Bild mit Magic-Prompt-Rewriter und korrekter Typografie sowie Bildbearbeitung mit Snapback-Pass.

Seite kopierenSeite kopieren

Ideogram 4.6 ist Ideograms Bildmodell und wird als offene Gewichte veröffentlicht, die Sie auf Ihrer eigenen GPU ausführen können. Es ist für zwei Aufgaben ausgelegt: das Generieren typografielastiger Bilder, bei denen der Text korrekt geschrieben sein muss, und das Bearbeiten einer einzelnen Sache in einem vorhandenen Bild, während alles andere exakt so bleibt, wie es war.

## Modell-Highlights

  * **Typografie, die hält** : Poster, Cover, Verpackungen und layoutgetriebene Grafiken kommen mit korrekt geschriebenem Text zurück, auch bei großen Formaten
  * **Layout-Kontrolle** : Geben Sie an, wo die Wörter sitzen, und verwenden Sie Hex-Codes statt Farbnamen
  * **Edits, die den Rest unangetastet lassen** : Ein Snapback-Durchlauf vergleicht das Ergebnis mit der Quelle und stellt jeden Pixel wieder her, den Sie nicht ändern wollten, sodass Haut, Haare und Hintergrund erhalten bleiben
  * **Prompt-Rewriter** : Ein Qwen3-VL-8B-Modell mit dem Magic-Prompt-Adapter verwandelt ein kurzes Briefing in die Bildbeschreibung, auf die 4.6 trainiert wurde. Schalten Sie ihn aus, wenn Ihr eigener Wortlaut wörtlich gesampelt werden muss
  * **Nützliche Canvas-Größen** : standardmäßig 2 Megapixel, und auch mit 4 Megapixeln bleibt Schrift scharf
  * **Zwei Builds** : Die int8-Gewichte als Single-File-Build passen auf eine 24-GB-Karte, bf16 eignet sich für eine 80-GB-Karte

**Lizenz** : Die Gewichte sind unter der nicht kommerziellen Lizenz von Ideogram 4.6 veröffentlicht. Das Repository ist zugangsbeschränkt, daher müssen Sie die Nutzungsbedingungen auf der Repository-Seite akzeptieren, bevor Sie herunterladen. **Woher die Gewichte kommen** : Die offizielle Veröffentlichung ist [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) im Diffusers-Layout, mit separaten Repositories für fp8, nf4 und den Prompt-Enhancer. ComfyUI lädt die Single-File-Builds von [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy). Ein Rewriter und ein Diffusion-Backbone arbeiten zusammen. Der Rewriter erweitert Ihren Text zu der Bildbeschreibung, die das Modell erwartet, und das Backbone sampelt aus dieser Beschreibung mit dem 4.6-Profil: 12 Schritte, `euler`, mu 1.25, std 2.25, alpha 0.25. Der Rewriter ist auch der Grund, warum derselbe Seed nicht dasselbe Bild reproduziert.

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

## Ideogram 4.6 Text zu Bild

Generieren Sie ein Bild aus einem Prompt. Der Rewriter erweitert Ihren Text, und das Rendering hält Poster, Cover und layoutgetriebene Grafiken lesbar. ![Vorschau des Workflows Ideogram 4.6 Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ideogram_4_6_text_to_image-1.webp) ![Beispielausgabe von Ideogram 4.6 Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_ideogram_4_6_text_to_image.png)

## Workflow herunterladen

Laden Sie die JSON-Datei herunter oder suchen Sie in der Vorlagenbibliothek nach „Ideogram 4.6: Text to Image“

**Canvas** : Ein Node `Resolution Selector` legt das Seitenverhältnis, die Megapixelzahl und die Latent-Größe für den gesamten Graphen fest. Die Vorlage startet mit 2:3 und 2 MP. Vier Megapixel halten Schrift weiterhin scharf, erfordern aber mehr Sampling-Aufwand. **Prompting**

  * Setzen Sie die Wörter, die gedruckt werden sollen, in Anführungszeichen und geben Sie an, wo sie auf dem Canvas sitzen.
  * Verwenden Sie Hex-Codes statt Farbnamen.
  * Zwei bis vier riesige Wörter über einem kurzen Vorspann: Darin ist dieses Modell am stärksten.



## Ideogram 4.6 Bildbearbeitung

Beschreiben Sie die Änderung und behalten Sie den Rest bei. Das Quellbild durchläuft den Graph dreimal: einmal, um es als Referenz-Latent zu kodieren, einmal, damit der Rewriter weiß, was Sie bearbeiten, und einmal durch den Snapback-Pass, der Pixel unterhalb der Änderungsschwelle wiederherstellt. ![Vorschau des Workflows zur Bildbearbeitung mit Ideogram 4.6](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ideogram_4_6_image_edit-1.webp) ![Beispielausgabe der Bildbearbeitung mit Ideogram 4.6](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_ideogram_4_6_image_edit.png)

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach „Ideogram 4.6: Image Edit“ suchen

## Eingabebild: studio_portrait_young.png

Das zu bearbeitende Bild oder Ihr eigenes Bild. Wenn Sie die Vorlage aus der Vorlagenbibliothek öffnen, wird das Bild automatisch geladen; wenn Sie die heruntergeladene JSON-Datei importieren, laden Sie die Bilddatei herunter und wählen Sie sie im Node Load Image aus.

**Snapback** : `change_threshold` 15, `blur` 8, `feather` 60 und Shade Match aktiviert. Jedes Pixel, dessen geblurrter mittlerer RGB-Wert sich um weniger als 15 Stufen ändert, bleibt unverändert, sodass Haut, Haare und der Hintergrund den Pass überstehen. **Mehrere Referenzbilder** : Verbinden Sie jedes Bild in derselben Reihenfolge mit beiden Bildeingängen. Der Magic Prompt liest sie und schreibt eine Bildbeschreibung, die sie bereits berücksichtigt, und das Referenz-Latent ist es, das das Rendering tatsächlich steuert.

Node-Eingabe| Was eingefügt wird  
---|---  
Magic Prompt `images`| Zuerst das bearbeitete Bild, dann die Referenzen  
Set Reference Multi Latent `images`| Dieselbe Liste in derselben Reihenfolge  
Snapback `reference`| Nur das bearbeitete Bild  
  
Das Referenz-Latent benötigt eine verbundene VAE. Ohne sie werden die Referenzen stillschweigend ignoriert, und das Bild wird trotzdem gerendert. Ändern Sie zuerst bei jedem Bild die Größe auf das 32-Pixel-Raster. **Prompts formulieren**

  * Beschreiben Sie die Änderung, nicht das ganze Bild: „ein wollener Mantel in Waldgrün, ein cremefarbener Schal“.
  * Sagen Sie, was sich nicht verändern darf.
  * Eine Änderung pro Durchlauf ist besser als drei.



## Ideogram 4.6-Modelle herunterladen

Alle vier Dateien werden benötigt, und beide Vorlagen laden denselben Satz. Die beiden 4.6-Dateien liegen im zugriffsbeschränkten Repository [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy): Öffnen Sie es einmal, akzeptieren Sie die Nutzungsbedingungen und laden Sie dann aus den unten genannten Ordnern herunter. Der Text encoder und der VAE stammen aus den Comfy-Org-Repositories.

## Diffusion: ideogram_4.6_int8_convrot.safetensors

Int8-Diffusion-Backbone, 8.9 GB, in `diffusion_models/`. Ablegen in `ComfyUI/models/diffusion_models/`

## Text encoder: qwen3vl_8b_int8_convrot.safetensors

Int8 Qwen3-VL-8B, 8.7 GB. Ablegen in `ComfyUI/models/text_encoders/`

## LoRA: qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors

Adapter für den Magic-Prompt-Rewriter, 0.8 GB, in `loras/`. Ablegen in `ComfyUI/models/loras/`

## VAE: flux2-vae.safetensors

0.3 GB. Ablegen in `ComfyUI/models/vae/`

Das oben genannte int8-Paar ist die Standardeinstellung und passt auf eine 24-GB-Karte. Dasselbe Repository enthält außerdem `ideogram_4.6_bf16.safetensors` und `qwen3vl_8b_bf16.safetensors` für eine 80-GB-Karte; tauschen Sie beide gemeinsam aus.

## Loslegen

  1. Aktualisieren Sie ComfyUI auf Version 0.48.0 oder neuer oder verwenden Sie die neueste Version von [Comfy Desktop](https://www.comfy.org/download)
  2. Suchen Sie in der Vorlagenbibliothek nach `Ideogram 4.6`
  3. Laden Sie den Text-zu-Bild- oder den Bildbearbeitungs-Workflow
  4. Laden Sie die vier Modelldateien und das Beispielbild für die Eingabe herunter
  5. Führen Sie den Workflow aus und bearbeiten Sie anschließend den Prompt im mehrzeiligen Text-Node



War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/ideogram/ideogram-4-6.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/ideogram/ideogram-4-6)

[Krea 2](https://docs.comfy.org/de/tutorials/image/krea/krea-2)[Ideogram 4.0](https://docs.comfy.org/de/tutorials/image/ideogram/ideogram-v4)
