---
url: https://docs.comfy.org/de/built-in-nodes/ModelMergeSubtract/
title: ModelMergeSubtract - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:53.379581+00:00
---

# ModelMergeSubtract - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ModelMergeSubtract/

Merging

# ModelMergeSubtract - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ist für fortgeschrittene Modell-Merging-Operationen konzipiert

Seite kopierenSeite kopieren

Dieser Node ist für fortgeschrittene Modell-Merging-Operationen konzipiert, insbesondere um die Parameter eines Modells anhand eines angegebenen Multiplikators von einem anderen Modell zu subtrahieren. Er ermöglicht die Anpassung von Modellverhalten, indem der Einfluss der Parameter eines Modells auf ein anderes reguliert wird, und erleichtert die Erstellung neuer, hybrider Modelle.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`model1`| Das Basismodell, von dem die Parameter subtrahiert werden.| `MODEL`  
`model2`| Das Modell, dessen Parameter vom Basismodell subtrahiert werden.| `MODEL`  
`multiplier`| Ein Gleitkommawert, der den Subtraktionseffekt auf die Parameter des Basismodells skaliert.| `FLOAT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`model`| Das resultierende Modell nach dem Subtrahieren der Parameter eines Modells von einem anderen, skaliert durch den Multiplikator.| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelMergeSubtract/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ModelMergeSubtract.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ModelMergeSubtract)

[ModelMergeSimple](https://docs.comfy.org/de/built-in-nodes/ModelMergeSimple)[ModelSave](https://docs.comfy.org/de/built-in-nodes/ModelSave)
