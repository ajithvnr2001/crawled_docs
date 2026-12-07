---
url: https://docs.comfy.org/de/built-in-nodes/FeatherMask/
title: Maske weichzeichnen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:17.466787+00:00
---

# Maske weichzeichnen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/FeatherMask/

Mask

# Maske weichzeichnen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node FeatherMask wendet einen Feathering-Effekt auf die Ränder einer gegebenen Maske an und sorgt für einen weichen Übergang der Maskenränder

Seite kopierenSeite kopieren

Der Node `FeatherMask` wendet einen Feathering-Effekt auf die Ränder einer gegebenen Maske an und sorgt für einen weichen Übergang der Maskenränder, indem deren Deckkraft basierend auf angegebenen Abständen zu jedem Rand angepasst wird. Dadurch entsteht ein weicherer, stärker vermischter Randeffekt.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Maske`| Die Maske, auf die der Feathering-Effekt angewendet wird. Sie bestimmt den Bereich des Bildes, der vom Feathering-Effekt beeinflusst wird.| MASK  
`Links`| Gibt den Abstand vom linken Rand an, innerhalb dessen der Feathering-Effekt angewendet wird.| INT  
`top`| Gibt den Abstand vom oberen Rand an, innerhalb dessen der Feathering-Effekt angewendet wird.| INT  
`right`| Gibt den Abstand vom rechten Rand an, innerhalb dessen der Feathering-Effekt angewendet wird.| INT  
`bottom`| Gibt den Abstand vom unteren Rand an, innerhalb dessen der Feathering-Effekt angewendet wird.| INT  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`mask`| Die Ausgabe ist eine modifizierte Version der Eingabemaske, bei der ein Feathering-Effekt auf ihre Ränder angewendet wurde.| MASK  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FeatherMask/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/FeatherMask.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/FeatherMask)

[Maske zuschneiden](https://docs.comfy.org/de/built-in-nodes/CropMask)[Maske erweitern](https://docs.comfy.org/de/built-in-nodes/GrowMask)
