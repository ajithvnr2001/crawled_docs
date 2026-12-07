---
url: https://docs.comfy.org/de/built-in-nodes/CheckpointLoaderSimple/
title: Checkpoint laden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:06.976319+00:00
---

# Checkpoint laden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/CheckpointLoaderSimple/

Loaders

# Checkpoint laden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Lädt eine Diffusion-Modell-Checkpoint-Datei und teilt sie in drei Kernkomponenten auf: das Hauptmodell, das zum Denoising von Latents verwendet wird

Seite kopierenSeite kopieren

Lädt eine Diffusion-Modell-Checkpoint-Datei und teilt sie in drei Kernkomponenten auf: das Hauptmodell, das zum Denoising von Latents verwendet wird, den CLIP-Textencoder und den VAE-Bildencoder/-decoder. Der Node erkennt automatisch alle Modelldateien im Ordner `ComfyUI/models/checkpoints` sowie alle zusätzlichen Pfade, die in Ihrer `extra_model_paths.yaml`-Datei konfiguriert sind.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`ckpt_name`| Der Name des zu ladenden Checkpoints (Modells). Wählen Sie den Dateinamen des Checkpoint-Modells aus, der das KI-Modell bestimmt, das für die nachfolgende Bildgenerierung verwendet wird.| COMBO| Ja| Alle Modelldateien, die im Checkpoints-Ordner gefunden werden  
  
**Hinweis:** Wenn neue Modelldateien hinzugefügt werden, während ComfyUI läuft, müssen Sie den Browser aktualisieren (Ctrl+R), um die neuen Dateien in der Dropdown-Liste zu sehen.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`MODEL`| Das Modell, das zum Denoising von Latents verwendet wird. Dies ist das zentrale Diffusionsmodell, das für die Bildgenerierung verwendet wird.| MODEL  
`CLIP`| Das CLIP-Modell, das zum Kodieren von Text-Prompts verwendet wird und Textbeschreibungen in Informationen umwandelt, die die KI verstehen kann.| CLIP  
`VAE`| Das VAE-Modell, das zum Kodieren und Dekodieren von Bildern in den und aus dem Latentraum verwendet wird.| VAE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CheckpointLoaderSimple/de.md)

* * *

**Source fingerprint (SHA-256):** `db99a8ba83a586491463df0d4e99ba5f77d4511c6d8337a721d76edd3450f310`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/CheckpointLoaderSimple.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/CheckpointLoaderSimple)

[Checkpoint mit Konfiguration laden (VERALTET)](https://docs.comfy.org/de/built-in-nodes/CheckpointLoader)[CLIP laden](https://docs.comfy.org/de/built-in-nodes/CLIPLoader)
