---
url: https://docs.comfy.org/de/built-in-nodes/SplitImageWithAlpha/
title: Bild mit Alpha aufteilen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:14.019879+00:00
---

# Bild mit Alpha aufteilen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SplitImageWithAlpha/

Compositing

# Bild mit Alpha aufteilen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der SplitImageWithAlpha-Node dient dazu, die Farb- und Alpha-Komponenten eines Bildes zu trennen.

Seite kopierenSeite kopieren

Der SplitImageWithAlpha-Node dient dazu, die Farb- und Alpha-Komponenten eines Bildes zu trennen. Er verarbeitet einen Eingabebild-Tensor, extrahiert die RGB-Kanäle als Farbkomponente und den Alpha-Kanal als Transparenzkomponente, wodurch Vorgänge erleichtert werden, die die Bearbeitung dieser unterschiedlichen Bildaspekte erfordern.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`image`| Der Parameter `image` repräsentiert den Eingabebild-Tensor, aus dem die RGB- und Alpha-Kanäle getrennt werden sollen. Er ist für den Vorgang entscheidend, da er die Quelldaten für die Aufteilung liefert.| `IMAGE`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`image`| Die Ausgabe `image` repräsentiert die getrennten RGB-Kanäle des Eingabebilds und liefert die Farbkomponente ohne die Transparenzinformationen.| `IMAGE`  
`mask`| Die Ausgabe `mask` repräsentiert den getrennten Alpha-Kanal des Eingabebilds und liefert die Transparenzinformationen.| `MASK`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SplitImageWithAlpha/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SplitImageWithAlpha.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SplitImageWithAlpha)

[Porter-Duff-Bildkomposition](https://docs.comfy.org/de/built-in-nodes/PorterDuffImageComposite)[Bildkanäle aufteilen](https://docs.comfy.org/de/built-in-nodes/SplitImageChannels)
