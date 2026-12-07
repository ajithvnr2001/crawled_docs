---
url: https://docs.comfy.org/de/built-in-nodes/CLIPVisionLoader/
title: CLIP Vision laden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:07.105625+00:00
---

# CLIP Vision laden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/CLIPVisionLoader/

Loaders

# CLIP Vision laden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node erkennt automatisch Modelle im Ordner ComfyUI/models/clipvision sowie alle zusätzlichen Modellpfade

Seite kopierenSeite kopieren

Dieser Node erkennt automatisch Modelle im Ordner `ComfyUI/models/clip_vision` sowie alle zusätzlichen Modellpfade, die in der Datei `extra_model_paths.yaml` konfiguriert sind. Wenn Sie Modelle hinzufügen, nachdem ComfyUI gestartet wurde, **aktualisieren Sie bitte die ComfyUI-Oberfläche** , damit die neuesten Modelldateien aufgelistet werden.

## Eingaben

Feld| Beschreibung| Datentyp  
---|---|---  
`clip_name`| Listet alle unterstützten Modelldateien im Ordner `ComfyUI/models/clip_vision` auf.| COMBO[STRING]  
  
## Ausgaben

Feld| Beschreibung| Datentyp  
---|---|---  
`clip_vision`| Geladenes CLIP-Vision-Modell, bereit zum Kodieren von Bildern oder für andere Vision-bezogene Aufgaben.| CLIP_VISION  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPVisionLoader/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/CLIPVisionLoader.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/CLIPVisionLoader)

[CLIP laden](https://docs.comfy.org/de/built-in-nodes/CLIPLoader)[Conditioning laden](https://docs.comfy.org/de/built-in-nodes/ConditioningLoader)
