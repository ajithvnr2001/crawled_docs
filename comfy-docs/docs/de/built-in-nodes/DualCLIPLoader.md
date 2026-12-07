---
url: https://docs.comfy.org/de/built-in-nodes/DualCLIPLoader/
title: CLIP laden (Dual) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:13.700267+00:00
---

# CLIP laden (Dual) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/DualCLIPLoader/

Loaders

# CLIP laden (Dual) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node DualCLIPLoader ist für das gleichzeitige Laden von zwei CLIP-Modellen konzipiert und erleichtert Vorgänge

Seite kopierenSeite kopieren

Der Node DualCLIPLoader ist für das gleichzeitige Laden von zwei CLIP-Modellen konzipiert und erleichtert Vorgänge, die die Integration oder den Vergleich von Merkmalen aus beiden Modellen erfordern. Dieser Node erkennt Modelle, die sich im Ordner `ComfyUI/models/text_encoders` befinden.

## Eingaben

Parameter| Beschreibung| Comfy-Datentyp  
---|---|---  
`clip_name1`| Gibt den Namen des ersten zu ladenden CLIP-Modells an. Dieser Parameter ist entscheidend, um das richtige Modell aus einer vordefinierten Liste verfügbarer CLIP-Modelle zu identifizieren und abzurufen.| COMBO[STRING]  
`clip_name2`| Gibt den Namen des zweiten zu ladenden CLIP-Modells an. Dieser Parameter ermöglicht das Laden eines zweiten eigenständigen CLIP-Modells für vergleichende oder integrative Analysen zusammen mit dem ersten Modell.| COMBO[STRING]  
`Typ`| Wählen Sie aus „sdxl“, „sd3“, „flux“, um sich an verschiedene Modelle anzupassen.| `option`  
  
  * Die Reihenfolge des Ladens hat keinen Einfluss auf das Ausgabeergebnis



## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`clip`| Die Ausgabe ist ein kombiniertes CLIP-Modell, das die Merkmale oder Funktionalitäten der beiden angegebenen CLIP-Modelle integriert.| CLIP  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/DualCLIPLoader/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/DualCLIPLoader.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/DualCLIPLoader)

[Diffusers-Modell laden (VERALTET)](https://docs.comfy.org/de/built-in-nodes/DiffusersLoader)[Frame-Interpolationsmodell laden](https://docs.comfy.org/de/built-in-nodes/FrameInterpolationModelLoader)
