---
url: https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2/
title: OpenAI GPT-Image-2 in ComfyUI: Reasoning-Bildgenerierung - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:45:49.948126+00:00
---

# OpenAI GPT-Image-2 in ComfyUI: Reasoning-Bildgenerierung - ComfyUI

> Source: https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2/

## Auf dieser Seite

Nach oben

  * Was GPT-Image-2 gut kann
    * Reasoning-gesteuerte Generierung
    * Bildbearbeitung, die das Wesentliche erhält
    * Bis zu acht konsistente Bilder pro Prompt
  * Hybride Pipelines
  * Beispielausgaben
  * Erste Schritte
  * Verfügbare Workflows
    * Text zu Bild (T2I)
    * Bildbearbeitung



OpenAI

# OpenAI GPT-Image-2 in ComfyUI: Reasoning-Bildgenerierung

Seite kopierenSeite kopieren

Nutzen Sie OpenAI GPT-Image-2 in ComfyUI für Reasoning-Bildgenerierung: dichte Text- und UI-Darstellung, 2K-Bildbearbeitung und bis zu acht konsistente Bilder.

Seite kopierenSeite kopieren

OpenAI GPT-Image-2 (`gpt-image-2`) ist ein Bildmodell von OpenAI, das in ComfyUI über Partner-Nodes verfügbar ist. Es ist das erste OpenAI-Bildmodell, das _nachdenkt_ , bevor es generiert: Statt Sampling in einem einzigen Durchgang plant das Modell die Komposition, prüft seine Arbeit und iteriert. Dieser Node unterstützt:

  * Text-zu-Bild-Generierung mit starker Verarbeitung von dichtem Text, UI-Elementen, Ikonografie, Infografiken, Karten, Folien und Manga-Panels
  * Bildbearbeitung mit hoher struktureller Treue bei bis zu 2K-Auflösung
  * Bis zu 8 konsistente Bilder aus einem einzigen Prompt, wobei die Kontinuität von Figuren und Objekten erhalten bleibt

GPT-Image-2 wird in der Node-Bibliothek als `model`-Option im Node **OpenAI GPT Image** ausgewählt. Der Node ruft die Bildgenerierungs-API von OpenAI synchron auf und gibt Bilder zurück, die der Beschreibung entsprechen.

## Was GPT-Image-2 gut kann

### Reasoning-gesteuerte Generierung

GPT-Image-2 plant die Komposition vor dem Rendern. Dadurch eignet es sich gut für Prompts, an denen Bildmodelle bisher gescheitert sind: etwa ein Poster mit einer Aufzählung aus sieben Punkten in 11pt Helvetica, zentriert. Es erzeugt saubere Ergebnisse für dichten Text, kleine UI-Elemente, Ikonografie, Infografiken, Karten und Slides.

### Bildbearbeitung, die das Wesentliche erhält

GPT-Image-2 führt gezielte Bearbeitungen mit struktureller Treue aus: Alles außerhalb der Bearbeitungszone bleibt pixelstabil, während die gewünschte Änderung sauber in bis zu 2K Auflösung angewendet wird. Verwenden Sie es für Aufgaben wie das Kolorieren von Schwarzweißfotos oder das Ändern einer Szene von Mittag zu Dämmerung, ohne Gesichter, Geometrie oder feine Details zu verzerren.

### Bis zu acht konsistente Bilder pro Prompt

Das Modell kann bis zu **acht verschiedene Bilder aus einem einzigen Prompt** zurückgeben und dabei die Kontinuität von Charakteren und Objekten über die Serie hinweg wahren. Das ist nützlich für Storyboarding, Referenzbögen, Charakter-Turnarounds und Produktvarianten, ohne Seed-Locking oder Prompt-Akrobatik. Geben Sie den Batch direkt in einen `Save Image`-Node ein oder binden Sie ihn nachgelagert in einen Video-Workflow ein. ![Beispiel für konsistente Bilder mit GPT-Image-2](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/consistent_example.jpg)

## Hybride Pipelines

GPT-Image-2 fügt sich ganz natürlich in hybride Pipelines ein: Nutzen Sie es für das textlastige Hauptbild und übergeben Sie dann an Ihre lokalen Modelle für Upscaling, Stilisierung oder Videogenerierung: das beste Modell für jeden Schritt, in einem einzigen Graph.

## Beispielausgaben

Text-zu-Bild-Generierung mit reasoning-gesteuerter Komposition: ![GPT-Image-2 Text zu Bild Beispiel](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/gpt_image_2_t2i_1.jpg) Bildbearbeitung an einem Eingabebild, wobei die Struktur außerhalb der Bearbeitungszone erhalten bleibt: ![GPT-Image-2 Bild zu Bild Beispiel](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/gpt_image_2_i2i_1.jpg) ![GPT-Image-2 Bildbearbeitung Beispiel 1](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/gpt_image_2_image_edit_1.jpg)

Um die Partner-Nodes zu verwenden, müssen Sie sicherstellen, dass Sie ordnungsgemäß angemeldet sind und sich in einer zulässigen Netzwerkumgebung befinden. Lesen Sie den Abschnitt [Partner Nodes Overview](https://docs.comfy.org/de/tutorials/partner-nodes/overview) der Dokumentation, um die spezifischen Anforderungen für die Verwendung der Partner-Nodes zu verstehen.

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

## Erste Schritte

  1. Aktualisieren Sie ComfyUI auf die neueste Version (v0.21.1 oder später) oder verwenden Sie [Comfy Cloud](https://links.comfy.org/4u4o7Pv).
  2. Suchen Sie in der Node-Bibliothek nach **OpenAI GPT Image 2.5** und fügen Sie den Node hinzu.
  3. Setzen Sie das Feld `model` auf `gpt-image-2`.



## Verfügbare Workflows

### Text zu Bild (T2I)

Generieren Sie ein Bild aus einem Text-Prompt mit der reasoning-gesteuerten Komposition von GPT-Image-2.

## Text zu Bild auf Comfy Cloud ausführen

Testen Sie den Workflow für Text zu Bild sofort auf Comfy Cloud.

## Workflow für Text zu Bild herunterladen

Laden Sie das Workflow-JSON herunter.

![Vorschau des GPT-Image-2-Workflows für Text zu Bild](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_2_t2i-1.webp) ![Beispiel für Text zu Bild mit GPT-Image-2](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/gpt_image_2_t2i_1.jpg)

### Bildbearbeitung

Bearbeiten Sie ein Eingabebild mit hoher struktureller Treue bei bis zu 2K-Auflösung.

## Bildbearbeitung auf Comfy Cloud ausführen

Testen Sie den Workflow für die Bildbearbeitung sofort auf Comfy Cloud.

## Workflow für die Bildbearbeitung herunterladen

Laden Sie das Workflow-JSON herunter.

![Vorschau des GPT-Image-2-Workflows für die Bildbearbeitung](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_2_image_edit-1.webp)

## Beispiel-Eingabebild herunterladen

Holen Sie sich das Beispiel-Eingabebild für diesen Workflow

![Beispiel für Bild zu Bild mit GPT-Image-2](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/gpt_image_2_i2i_1.jpg) ![Beispiel 1 für die Bildbearbeitung mit GPT-Image-2](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/gpt_image_2_image_edit_1.jpg) ![Beispiel 2 für die Bildbearbeitung mit GPT-Image-2](https://raw.githubusercontent.com/Comfy-Org/example_workflows/main/api_nodes/openai/gpt_image_2/gpt_image_2_image_edit_2.jpg)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/tutorials/partner-nodes/openai/gpt-image-2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/tutorials/partner-nodes/openai/gpt-image-2)

[GPT Image 2.5](https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-2-5)[Gpt Image 1](https://docs.comfy.org/de/tutorials/partner-nodes/openai/gpt-image-1)
