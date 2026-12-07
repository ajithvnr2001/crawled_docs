---
url: https://docs.comfy.org/de/built-in-nodes/LatentSubtract/
title: LatentSubtract - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:39.917745+00:00
---

# LatentSubtract - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LatentSubtract/

Advanced

# LatentSubtract - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der LatentSubtract-Node dient dazu, eine latente Repräsentation von einer anderen zu subtrahieren.

Seite kopierenSeite kopieren

Der LatentSubtract-Node dient dazu, eine latente Repräsentation von einer anderen zu subtrahieren. Diese Operation kann verwendet werden, um die Eigenschaften der Ausgaben generativer Modelle zu manipulieren oder zu verändern, indem Merkmale oder Attribute, die in einem latenten Raum repräsentiert sind, effektiv aus einem anderen entfernt werden.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`samples1`| Der erste Satz latenter Samples, von dem subtrahiert wird. Er dient als Basis für die Subtraktionsoperation.| `LATENT`  
`samples2`| Der zweite Satz latenter Samples, der vom ersten Satz subtrahiert wird. Diese Operation kann die Ausgabe des resultierenden generativen Modells verändern, indem Attribute oder Merkmale entfernt werden.| `LATENT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`latent`| Das Ergebnis der Subtraktion des zweiten Satzes latenter Samples vom ersten. Diese modifizierte latente Repräsentation kann für weitere generative Aufgaben verwendet werden.| `LATENT`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentSubtract/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LatentSubtract.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LatentSubtract)

[LatentMultiply](https://docs.comfy.org/de/built-in-nodes/LatentMultiply)[EmptyARVideoLatent](https://docs.comfy.org/de/built-in-nodes/EmptyARVideoLatent)
