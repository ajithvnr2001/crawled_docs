---
url: https://docs.comfy.org/de/built-in-nodes/CLIPTextEncodeSDXL/
title: CLIP-Textkodierung (SDXL) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:06.231049+00:00
---

# CLIP-Textkodierung (SDXL) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/CLIPTextEncodeSDXL/

Stable Diffusion

# CLIP-Textkodierung (SDXL) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ist dafür ausgelegt, Texteingaben mithilfe eines CLIP-Modells zu kodieren, das speziell für die SDXL-Architektur angepasst ist.

Seite kopierenSeite kopieren

Dieser Node ist dafür ausgelegt, Texteingaben mithilfe eines CLIP-Modells zu kodieren, das speziell für die SDXL-Architektur angepasst ist. Er verwendet ein duales Encoder-System (CLIP-L und CLIP-G), um Textbeschreibungen zu verarbeiten, was zu einer präziseren Bildgenerierung führt.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`clip`| CLIP-Modellinstanz, die für die Textkodierung verwendet wird.| CLIP  
`width`| Gibt die Bildbreite in Pixeln an, Standardwert 1024.| INT  
`height`| Gibt die Bildhöhe in Pixeln an, Standardwert 1024.| INT  
`crop_w`| Breite des Zuschneidebereichs in Pixeln, Standardwert 0.| INT  
`crop_h`| Höhe des Zuschneidebereichs in Pixeln, Standardwert 0.| INT  
`target_width`| Zielbreite für das Ausgabebild, Standardwert 1024.| INT  
`target_height`| Zielhöhe für das Ausgabebild, Standardwert 1024.| INT  
`text_g`| Globale Textbeschreibung für die Beschreibung der Gesamtszene.| STRING  
`text_l`| Lokale Textbeschreibung für die Beschreibung von Details.| STRING  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`CONDITIONING`| Enthält kodierten Text und konditionale Informationen, die für die Bildgenerierung benötigt werden.| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CLIPTextEncodeSDXL/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/CLIPTextEncodeSDXL.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/CLIPTextEncodeSDXL)

[CLIP-Textkodierung (SD3)](https://docs.comfy.org/de/built-in-nodes/CLIPTextEncodeSD3)[CLIP-Textkodierung (SDXL Refiner)](https://docs.comfy.org/de/built-in-nodes/CLIPTextEncodeSDXLRefiner)
