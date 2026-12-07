---
url: https://docs.comfy.org/de/built-in-nodes/LoadBackgroundRemovalModel/
title: Hintergrundentfernungsmodell laden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:41.024416+00:00
---

# Hintergrundentfernungsmodell laden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LoadBackgroundRemovalModel/

Loaders

# Hintergrundentfernungsmodell laden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Lädt ein Hintergrundentfernungsmodell aus einer Datei.

Seite kopierenSeite kopieren

Lädt ein Hintergrundentfernungsmodell aus einer Datei. Dieser Node bereitet das Modell so vor, dass es von anderen Nodes verwendet werden kann, um Hintergründe aus Bildern zu entfernen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`bg_removal_name`| Das Modell, das zum Entfernen von Hintergründen aus Bildern verwendet wird. Wählen Sie aus der Liste der verfügbaren Modelldateien zur Hintergrundentfernung aus.| COMBO| Ja| Liste der verfügbaren Modelldateien zur Hintergrundentfernung (alphabetisch sortiert)  
  
Hinweis: Wenn die ausgewählte Datei kein gültiges Hintergrundentfernungsmodell enthält, löst der Node einen RuntimeError aus.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`bg_model`| Das geladene Hintergrundentfernungsmodell, bereit zur Verwendung durch andere Nodes zur Verarbeitung von Bildern.| BACKGROUND_REMOVAL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadBackgroundRemovalModel/de.md)

* * *

**Source fingerprint (SHA-256):** `76f6536eae849a8b63f46f11c6afcf8c89774e4e89a5976e051253acc6108bcc`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LoadBackgroundRemovalModel.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LoadBackgroundRemovalModel)

[Latent-Upscale-Modell laden](https://docs.comfy.org/de/built-in-nodes/LatentUpscaleModelLoader)[Depth Anything 3 laden](https://docs.comfy.org/de/built-in-nodes/LoadDA3Model)
