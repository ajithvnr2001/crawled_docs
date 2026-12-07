---
url: https://docs.comfy.org/de/built-in-nodes/TextEncodeHunyuanVideo_ImageToVideo/
title: TextEncodeHunyuanVideo_ImageToVideo - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:17.574718+00:00
---

# TextEncodeHunyuanVideo_ImageToVideo - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/TextEncodeHunyuanVideo_ImageToVideo/

Hunyuan Video

# TextEncodeHunyuanVideo_ImageToVideo - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node TextEncodeHunyuanVideoImageToVideo erzeugt Konditionierungsdaten für die Bild-zu-Video-Generierung

Seite kopierenSeite kopieren

Der Node TextEncodeHunyuanVideo_ImageToVideo erzeugt Konditionierungsdaten für die Bild-zu-Video-Generierung, indem er einen Text-Prompt mit visuellen Informationen aus einem Referenzbild kombiniert. Er verwendet ein CLIP-Modell, um sowohl den Text als auch die Bild-Embeddings aus einer CLIP-Vision-Ausgabe zu verarbeiten, und erzeugt dann Tokens, die diese beiden Quellen gemäß der Einstellung `image_interleave` kombinieren.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`clip`| Das CLIP-Modell, das für Tokenisierung und Kodierung verwendet wird.| CLIP| Ja| -  
`clip_vision_output`| Die visuellen Embeddings aus einem CLIP-Vision-Modell, die Bildkontext für das Referenzbild bereitstellen.| CLIP_VISION_OUTPUT| Ja| -  
`prompt`| Die Textbeschreibung, die die Videogenerierung steuert. Unterstützt mehrzeilige Eingaben und dynamische Prompts. Der Prompt wird mithilfe einer Vorlage formatiert, die das Modell auffordert, das Video basierend auf dem Referenzbild zu beschreiben, und dabei Aspekte wie Hauptinhalt, Objektdetails, Aktionen, Hintergrund und Kamerawinkel abdeckt.| STRING| Ja| -  
`image_interleave`| Wie stark das Bild im Vergleich zum Text-Prompt Einfluss nimmt. Eine höhere Zahl bedeutet mehr Einfluss des Text-Prompts. Dies ist eine erweiterte Einstellung (Standard: 2).| INT| Ja| 1-512  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`CONDITIONING`| Die Konditionierungsdaten, die Text- und Bildinformationen für die Videogenerierung kombinieren.| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TextEncodeHunyuanVideo_ImageToVideo/de.md)

* * *

**Source fingerprint (SHA-256):** `016b87ead6f7a6ca61eff220e57f59252018cc78e80ec8cff5b83223b8f90f73`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/TextEncodeHunyuanVideo_ImageToVideo.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/TextEncodeHunyuanVideo_ImageToVideo)

[Hunyuan Video 1.5 Super Resolution](https://docs.comfy.org/de/built-in-nodes/HunyuanVideo15SuperResolution)[InstructPixToPixConditioning](https://docs.comfy.org/de/built-in-nodes/InstructPixToPixConditioning)
