---
url: https://docs.comfy.org/de/built-in-nodes/LatentBatch/
title: Latent-Batch (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:38.505801+00:00
---

# Latent-Batch (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LatentBatch/

Batch

# Latent-Batch (VERALTET) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node LatentBatch ist dafür konzipiert, zwei Sätze latenter Samples zu einem einzigen Batch zusammenzuführen

Seite kopierenSeite kopieren

Der Node `LatentBatch` ist dafür konzipiert, zwei Sätze latenter Samples zu einem einzigen Batch zusammenzuführen, wobei ein Satz vor der Verkettung möglicherweise an die Abmessungen des anderen angepasst wird. Diese Operation erleichtert die Kombination unterschiedlicher latenter Repräsentationen für weitere Verarbeitungs- oder Generierungsaufgaben.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`samples1`| Der erste Satz latenter Samples, der zusammengeführt werden soll. Er spielt eine entscheidende Rolle bei der Bestimmung der endgültigen Form des zusammengeführten Batches.| `LATENT`  
`samples2`| Der zweite Satz latenter Samples, der zusammengeführt werden soll. Wenn seine Abmessungen von denen des ersten Satzes abweichen, wird er angepasst, um vor dem Zusammenführen die Kompatibilität sicherzustellen.| `LATENT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`latent`| Der zusammengeführte Satz latenter Samples, der nun für die weitere Verarbeitung zu einem einzigen Batch kombiniert wurde.| `LATENT`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentBatch/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LatentBatch.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LatentBatch)

[Latents bündeln](https://docs.comfy.org/de/built-in-nodes/BatchLatentsNode)[latent aus Batch abrufen](https://docs.comfy.org/de/built-in-nodes/LatentFromBatch)
