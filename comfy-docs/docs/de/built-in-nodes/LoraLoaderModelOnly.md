---
url: https://docs.comfy.org/de/built-in-nodes/LoraLoaderModelOnly/
title: LoRA laden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:43.437829+00:00
---

# LoRA laden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LoraLoaderModelOnly/

Bild

# LoRA laden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node erkennt Modelle im Ordner ComfyUI/models/loras und liest zudem Modelle aus zusätzlichen Pfaden

Seite kopierenSeite kopieren

Dieser Node erkennt Modelle im Ordner `ComfyUI/models/loras` und liest zudem Modelle aus zusätzlichen Pfaden, die in der Datei extra_model_paths.yaml konfiguriert sind. Manchmal müssen Sie möglicherweise **die ComfyUI-Oberfläche aktualisieren** , damit die Modelldateien aus dem entsprechenden Ordner gelesen werden. Dieser Node ist auf das Laden eines LoRA-Modells spezialisiert, ohne dass ein CLIP-Modell erforderlich ist. Er konzentriert sich darauf, ein gegebenes Modell anhand von LoRA-Parametern zu verbessern oder zu verändern. Er ermöglicht die dynamische Anpassung der Stärke des Modells über LoRA-Parameter und erlaubt so eine fein abgestimmte Steuerung des Modellverhaltens.

## Eingaben

Feld| Beschreibung| Comfy dtype  
---|---|---  
`model`| Das Basismodell für Änderungen, auf das LoRA-Anpassungen angewendet werden.| `MODEL`  
`lora_name`| Der Name der zu ladenden LoRA-Datei, der die auf das Modell anzuwendenden Anpassungen angibt.| `COMBO[STRING]`  
`strength_model`| Bestimmt die Intensität der LoRA-Anpassungen, wobei höhere Werte stärkere Änderungen anzeigen.| `FLOAT`  
  
## Ausgaben

Feld| Beschreibung| Datentyp  
---|---|---  
`model`| Das modifizierte Modell mit angewendeten LoRA-Anpassungen, das Änderungen im Modellverhalten oder in den Fähigkeiten widerspiegelt.| `MODEL`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoraLoaderModelOnly/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LoraLoaderModelOnly.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LoraLoaderModelOnly)

[LoRA laden (Modell und CLIP)](https://docs.comfy.org/de/built-in-nodes/LoraLoader)[Maler](https://docs.comfy.org/de/built-in-nodes/Painter)
