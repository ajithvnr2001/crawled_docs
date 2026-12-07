---
url: https://docs.comfy.org/de/built-in-nodes/ConditioningConcat/
title: Konditionierung (Verketten) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:09.296679+00:00
---

# Konditionierung (Verketten) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ConditioningConcat/

Transform

# Konditionierung (Verketten) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ConditioningConcat ist dafür ausgelegt, Conditioning-Vektoren zu verketten

Seite kopierenSeite kopieren

Der Node ConditioningConcat ist dafür ausgelegt, Conditioning-Vektoren zu verketten, insbesondere den Vektor ‘conditioning_from’ in den Vektor ‘conditioning_to’ einzufügen. Diese Operation ist grundlegend in Szenarien, in denen die Conditioning-Informationen aus zwei Quellen zu einer einzigen, vereinheitlichten Repräsentation kombiniert werden müssen.

## Eingaben

Parameter| Beschreibung| Comfy-Datentyp  
---|---|---  
`conditioning_to`| Stellt den primären Satz von Conditioning-Vektoren dar, an die die Vektoren aus `conditioning_from` angehängt werden. Er dient als Basis für den Verkettungsprozess.| `CONDITIONING`  
`conditioning_from`| Besteht aus Conditioning-Vektoren, die an die Vektoren aus `conditioning_to` angehängt werden sollen. Dieser Parameter ermöglicht es, zusätzliche Conditioning-Informationen in den vorhandenen Satz zu integrieren.| `CONDITIONING`  
  
## Ausgaben

Parameter| Beschreibung| Comfy-Datentyp  
---|---|---  
`conditioning`| Die Ausgabe ist ein vereinheitlichter Satz von Conditioning-Vektoren, der aus der Verkettung der Vektoren aus `conditioning_from` mit den Vektoren aus `conditioning_to` resultiert.| `CONDITIONING`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningConcat/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ConditioningConcat.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ConditioningConcat)

[StableZero123_Conditioning_Batched](https://docs.comfy.org/de/built-in-nodes/StableZero123_Conditioning_Batched)[Konditionierung (Multiplizieren)](https://docs.comfy.org/de/built-in-nodes/ConditioningMultiply)
