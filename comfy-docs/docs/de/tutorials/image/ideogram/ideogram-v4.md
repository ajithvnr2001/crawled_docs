---
url: https://docs.comfy.org/de/tutorials/image/ideogram/ideogram-v4/
title: Ideogram 4.0 in ComfyUI: Open-Source-Modell f\u00fcr Text zu Bild - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:41.218249+00:00
---

# Ideogram 4.0 in ComfyUI: Open-Source-Modell für Text zu Bild - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/image/ideogram/ideogram-v4/

## Auf dieser Seite

Nach oben

  * Ideogram 4.0 Text zu Bild Workflow
    * Ideogram v4: Text zu Bild
    * Prompt-Format
    * Ideogram 4.0 Modelle herunterladen
    * Workflow-Schritte
    * Hinweis zum Sicherheitsfilter
    * Einstellungen vergleichen
  * Live-Gespräch mit Ideogram & ComfyOrg



Ideogram

# Ideogram 4.0 in ComfyUI: Open-Source-Modell für Text zu Bild

Seite kopierenSeite kopieren

Ideogram 4.0 in ComfyUI: Das Open-Source-Modell für Text zu Bild lokal ausführen, mit präziser Textwiedergabe und Prompts in JSON oder natürlicher Sprache.

Seite kopierenSeite kopieren

Ideogram 4.0 ist das neueste Text-zu-Bild-Modell von Ideogram und wurde als Open-Source-Modell veröffentlicht, das vollständig auf Ihrer eigenen Hardware läuft. Es liefert überragende fotorealistische Qualität, präzise Textwiedergabe und eine exakte Stilsteuerung. Sie können entweder einfache natürliche Sprache oder **strukturierte JSON-Prompts** verwenden, um Layout, Farben und Text im Bild fein abzustimmen.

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

## Ideogram 4.0 Text zu Bild Workflow

### Ideogram v4: Text zu Bild

Geben Sie einen Text-Prompt oder eine strukturierte JSON-Beschreibung ein. Generieren Sie mit Ideogram 4.0 ein Bild mit präziser Kontrolle über Layout, Farbe und Stil. ![Vorschau des Text zu Bild Workflows von Ideogram 4.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ideogram4_t2i-1.webp)

## Auf Comfy Cloud ausführen

In Comfy Cloud öffnen

## Workflow herunterladen

JSON herunterladen oder in der Vorlagenbibliothek nach “Ideogram v4: Text to Image” suchen

**Beispielausgabe** ![Beispielausgabe von Ideogram 4.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_ideogram4_t2i.png)

### Prompt-Format

Der Open-Source-Workflow unterstützt zwei Prompt-Modi:

  1. **Natürliche Sprache** : Schnell und einfach, ideal für einfache Ideen
  2. **Strukturiertes JSON** : Für präzise Kontrolle über Layout, Farben und Stil

Der Workflow enthält eine Vorlage zum Aufbau von Prompts, die Sie mit jedem LLM verwenden können, um passende JSON-Prompts zu generieren. Ein Hinweis im Workflow erläutert:

> Das Modell ist auf strukturierten JSON-Captions trainiert (Szenenzusammenfassung, Stil-Block, Hintergrund und optionale Beschreibungen pro Objekt mit Begrenzungsrahmen und Hex-Farbpaletten). Die offizielle Inferenz validiert Prompts gegen dieses Schema.

### Ideogram 4.0 Modelle herunterladen

Alle neu paketierten Modelldateien finden Sie unter [Comfy-Org/Ideogram-4](https://huggingface.co/Comfy-Org/Ideogram-4) auf Hugging Face.

## ideogram4_fp8_scaled.safetensors

Diffusionsmodell für Ideogram 4.0 (~13.8 GB). In `models/diffusion_models/` ablegen

## ideogram4_unconditional_fp8_scaled.safetensors

Unconditional-Diffusionsmodell für Ideogram 4.0 (~13.8 GB). In `models/diffusion_models/` ablegen

## qwen3vl_8b_fp8_scaled.safetensors

Text-Encoder für Ideogram 4.0 (~8 GB). In `models/text_encoders/` ablegen

## gemma4_e4b_it_fp8_scaled.safetensors

Text-Encoder für Ideogram 4.0 (~2 GB). In `models/text_encoders/` ablegen

## flux2-vae.safetensors

VAE für Ideogram 4.0 (~335 MB). In `models/vae/` ablegen

**Speicherort der Modelle**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   ├── ideogram4_fp8_scaled.safetensors
    │   │   └── ideogram4_unconditional_fp8_scaled.safetensors
    │   ├── 📂 text_encoders/
    │   │   ├── qwen3vl_8b_fp8_scaled.safetensors
    │   │   └── gemma4_e4b_it_fp8_scaled.safetensors
    │   └── 📂 vae/
    │       └── flux2-vae.safetensors
    

## Mehr über Subgraph erfahren

Dieser Workflow verwendet Subgraph-Nodes für die modulare Verarbeitung. In der Subgraph-Dokumentation erfahren Sie, wie Sie ihn anpassen und erweitern können.

### Workflow-Schritte

  1. Laden Sie die Modelle herunter und legen Sie sie in den richtigen Verzeichnissen ab (siehe Tabelle oben)
  2. Laden Sie die Workflow-Datei herunter und ziehen Sie sie in ComfyUI
  3. Geben Sie Ihren Prompt (natürliche Sprache oder strukturiertes JSON) im Subgraph-Node Ideogram4 ein
  4. (Optional) Passen Sie die Auflösung mit dem Node `ResolutionSelector` an
  5. Klicken Sie auf `Run` oder verwenden Sie die Tastenkombination `Ctrl(cmd) + Enter`, um das Bild zu generieren
  6. Sehen Sie sich das Ergebnis im Node `Save Image` an. Die Ausgabedateien werden in `ComfyUI/output/` gespeichert



### Hinweis zum Sicherheitsfilter

Wenn Sie „Image blocked by safety filter“ sehen, handelt es sich um den integrierten Sicherheitsfilter von Ideogram 4.0. Nicht-JSON-Prompts (reiner Text) haben eine höhere Falsch-Positiv-Rate. Mit strukturierten JSON-Prompts verringern Sie die Wahrscheinlichkeit, dass Ihr Prompt blockiert wird. Weitere Details finden Sie im [offiziellen Prompting-Leitfaden von Ideogram 4](https://github.com/ideogram-oss/ideogram4/blob/main/docs/prompting.md#safety-filter).

### Einstellungen vergleichen

Das folgende Raster zeigt denselben Prompt und denselben Seed mit unterschiedlichen CFG-Werten und Schrittanzahlen, wobei Sampler und Scheduler auf euler und Ideogram 4 scheduler festgelegt sind. Das umrandete Bild verwendet die Standardeinstellungen der Vorlage. Lesen Sie eine Zeile entlang, um zu sehen, was sich durch CFG ändert, und eine Spalte hinunter, um zu sehen, was sich durch mehr Schritte ändert. ![Ideogram 4 mit CFG 1 bis 10 und vier Schrittanzahlen, mit euler und Ideogram 4 scheduler. Die Standardeinstellung der Vorlage ist umrandet.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/ideogram-v4.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=2e5968f6215b50401295434ae48816d2) Das vollständige Raster im Comfy Hub enthält jede Kombination aus CFG, Schritten, Sampler und Scheduler. Wählen Sie, welche zwei Einstellungen als Zeilen und Spalten angeordnet werden, legen Sie die anderen beiden fest und klicken Sie dann auf ein Bild, um es größer anzuzeigen oder zwei Bilder nebeneinander zu vergleichen. Ziehen Sie ein beliebiges Bild in ComfyUI, um dessen Workflow mit diesen Einstellungen zu laden.

## Vollständiges Einstellungsraster öffnen

4.800 Bilder dieses Workflows im Comfy Hub, ein Prompt und ein Seed.

## Live-Gespräch mit Ideogram & ComfyOrg

Ein exklusives Live-Gespräch mit Mohammad Norouzi (CEO, Ideogram) und Yoland Yan (CEO, ComfyOrg), moderiert von Purz & Rob.

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/image/ideogram/ideogram-v4.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/image/ideogram/ideogram-v4)

[Krea 2](https://docs.comfy.org/de/tutorials/image/krea/krea-2)[Mage-Flow](https://docs.comfy.org/de/tutorials/image/mage-flow/mage-flow)
