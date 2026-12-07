---
url: https://docs.comfy.org/de/built-in-nodes/ConditioningCombine/
title: Konditionierung (Kombinieren) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:09.726265+00:00
---

# Konditionierung (Kombinieren) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ConditioningCombine/

Bild

# Konditionierung (Kombinieren) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node kombiniert zwei Conditioning-Eingaben zu einer einzigen Ausgabe und führt deren Informationen effektiv zusammen.

Seite kopierenSeite kopieren

Dieser Node kombiniert zwei Conditioning-Eingaben zu einer einzigen Ausgabe und führt deren Informationen effektiv zusammen. Die beiden Bedingungen werden mittels Listenverkettung kombiniert.

## Eingaben

Parametername| Beschreibung| Datentyp  
---|---|---  
`conditioning_1`| Die erste zu kombinierende Conditioning-Eingabe. Sie hat im Kombinationsprozess die gleiche Wichtigkeit wie `conditioning_2`.| `CONDITIONING`  
`conditioning_2`| Die zweite zu kombinierende Conditioning-Eingabe. Sie hat im Kombinationsprozess die gleiche Wichtigkeit wie `conditioning_1`.| `CONDITIONING`  
  
## Ausgaben

Parametername| Beschreibung| Datentyp  
---|---|---  
`conditioning`| Das Ergebnis der Kombination von `conditioning_1` und `conditioning_2`, das die zusammengeführten Informationen kapselt.| `CONDITIONING`  
  
## Verwendungsszenarien

Vergleichen Sie die beiden untenstehenden Gruppen: Die linke Seite verwendet den Node ConditioningCombine, während die rechte Seite die normale Ausgabe zeigt. ![Vergleich](https://mintcdn.com/dripart/r1WgNOrRhVXUBgky/images/built-in-nodes/ConditioningCombine/compare.jpg?fit=max&auto=format&n=r1WgNOrRhVXUBgky&q=85&s=b12d255c2a5bc25704099f40aedabf0c) In diesem Beispiel haben die beiden in `Conditioning Combine` verwendeten Bedingungen die gleiche Wichtigkeit. Daher können Sie unterschiedliche Textkodierungen für Bildstil, Motivmerkmale usw. verwenden, wodurch die Prompt-Merkmale vollständiger ausgegeben werden können. Der zweite Prompt verwendet den kombinierten vollständigen Prompt, doch das semantische Verständnis kann völlig andere Bedingungen kodieren. Mit diesem Node können Sie Folgendes erreichen:

  * Grundlegende Textzusammenführung: Verbinden Sie die Ausgaben zweier Nodes vom Typ `CLIP Text Encode` mit den beiden Eingabeports von `Conditioning Combine`
  * Komplexe Prompt-Kombination: Kombinieren Sie positive und negative Prompts, oder kodieren Sie Hauptbeschreibungen und Stilbeschreibungen getrennt und führen Sie sie anschließend zusammen
  * Bedingungsketten-Kombination: Mehrere `Conditioning Combine`-Nodes können in Reihe verwendet werden, um eine schrittweise Kombination mehrerer Bedingungen zu erreichen



> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningCombine/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ConditioningCombine.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ConditioningCombine)

[Bilder bündeln](https://docs.comfy.org/de/built-in-nodes/BatchImagesNode)[Leeres Bild](https://docs.comfy.org/de/built-in-nodes/EmptyImage)
