---
url: https://docs.comfy.org/de/built-in-nodes/UpscaleModelLoader/
title: Upscale-Modell laden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:23.741649+00:00
---

# Upscale-Modell laden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/UpscaleModelLoader/

Loaders

# Upscale-Modell laden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node erkennt Modelle, die sich im Ordner ComfyUI/models/upscalemodels befinden, und liest außerdem Modelle aus zusätzlichen Pfaden

Seite kopierenSeite kopieren

Dieser Node erkennt Modelle, die sich im Ordner `ComfyUI/models/upscale_models` befinden, und liest außerdem Modelle aus zusätzlichen Pfaden, die in der Datei extra_model_paths.yaml konfiguriert sind. Manchmal müssen Sie die **ComfyUI-Oberfläche aktualisieren** , damit sie die Modelldateien aus dem entsprechenden Ordner lesen kann. Der UpscaleModelLoader-Node ist für das Laden von Upscale-Modellen aus einem angegebenen Verzeichnis vorgesehen. Er ermöglicht das Abrufen und Vorbereiten von Upscale-Modellen für Bild-Upscaling-Aufgaben und stellt sicher, dass die Modelle korrekt geladen und für die Auswertung konfiguriert werden.

## Eingaben

Feld| Beschreibung| Comfy-Datentyp  
---|---|---  
`model_name`| Gibt den Namen des zu ladenden Upscale-Modells an, identifiziert die richtige Modelldatei im Upscale-Modellverzeichnis und ruft sie ab.| `COMBO[STRING]`  
  
## Ausgaben

Feld| Beschreibung| Comfy-Datentyp  
---|---|---  
`upscale_model`| Gibt das geladene und vorbereitete Upscale-Modell zurück, bereit zur Verwendung für Bild-Upscaling-Aufgaben.| `UPSCALE_MODEL`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/UpscaleModelLoader/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/UpscaleModelLoader.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/UpscaleModelLoader)

[Diffusionsmodell laden](https://docs.comfy.org/de/built-in-nodes/UNETLoader)[VAE laden](https://docs.comfy.org/de/built-in-nodes/VAELoader)
