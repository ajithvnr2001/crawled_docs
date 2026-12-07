---
url: https://docs.comfy.org/de/built-in-nodes/GLIGENLoader/
title: GLIGEN-Modell laden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:20.766899+00:00
---

# GLIGEN-Modell laden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/GLIGENLoader/

Loaders

# GLIGEN-Modell laden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node erkennt Modelle, die sich im Ordner ComfyUI/models/gligen befinden, und liest außerdem Modelle aus zusätzlichen Pfaden

Seite kopierenSeite kopieren

Dieser Node erkennt Modelle, die sich im Ordner `ComfyUI/models/gligen` befinden, und liest außerdem Modelle aus zusätzlichen Pfaden, die in der Datei extra_model_paths.yaml konfiguriert sind. Manchmal müssen Sie die **ComfyUI-Oberfläche aktualisieren** , damit sie die Modelldateien aus dem entsprechenden Ordner lesen kann. Der Node `GLIGENLoader` ist für das Laden von GLIGEN-Modellen konzipiert, bei denen es sich um spezialisierte generative Modelle handelt. Er erleichtert das Abrufen und Initialisieren dieser Modelle von angegebenen Pfaden und macht sie für weitere generative Aufgaben bereit.

## Eingaben

Feld| Beschreibung| Comfy-Datentyp  
---|---|---  
`gligen_name`| Der Name des zu ladenden GLIGEN-Modells; gibt an, welche Modelldatei abgerufen und geladen werden soll, und ist entscheidend für die Initialisierung des GLIGEN-Modells.| `COMBO[STRING]`  
  
## Ausgaben

Feld| Beschreibung| Datentyp  
---|---|---  
`gligen`| Das geladene GLIGEN-Modell, bereit zur Verwendung in generativen Aufgaben; stellt das vollständig initialisierte Modell dar, das vom angegebenen Pfad geladen wurde.| `GLIGEN`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GLIGENLoader/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/GLIGENLoader.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/GLIGENLoader)

[Frame-Interpolationsmodell laden](https://docs.comfy.org/de/built-in-nodes/FrameInterpolationModelLoader)[Hypernetwork laden](https://docs.comfy.org/de/built-in-nodes/HypernetworkLoader)
