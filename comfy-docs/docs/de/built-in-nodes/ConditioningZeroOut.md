---
url: https://docs.comfy.org/de/built-in-nodes/ConditioningZeroOut/
title: Konditionierung auf null setzen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:10.402694+00:00
---

# Konditionierung auf null setzen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ConditioningZeroOut/

Transform

# Konditionierung auf null setzen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node setzt bestimmte Elemente innerhalb der Conditioning-Datenstruktur auf null

Seite kopierenSeite kopieren

Dieser Node setzt bestimmte Elemente innerhalb der Conditioning-Datenstruktur auf null, wodurch ihr Einfluss in nachfolgenden Verarbeitungsschritten effektiv neutralisiert wird. Er ist für erweiterte Conditioning-Operationen konzipiert, bei denen eine direkte Manipulation der internen Repräsentation des Conditionings erforderlich ist.

## Eingaben

Parameter| Beschreibung| Comfy-Datentyp  
---|---|---  
`CONDITIONING`| Die zu ändernde Conditioning-Datenstruktur. Dieser Node setzt die ‘pooled_output’-Elemente innerhalb jedes Conditioning-Eintrags auf null, sofern vorhanden.| CONDITIONING  
  
## Ausgaben

Parameter| Beschreibung| Comfy-Datentyp  
---|---|---  
`CONDITIONING`| Die geänderte Conditioning-Datenstruktur, bei der die ‘pooled_output’-Elemente, sofern zutreffend, auf null gesetzt wurden.| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningZeroOut/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ConditioningZeroOut.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ConditioningZeroOut)

[ConditioningSetTimestepRange](https://docs.comfy.org/de/built-in-nodes/ConditioningSetTimestepRange)[Pixal3D-Konditionierung](https://docs.comfy.org/de/built-in-nodes/Pixal3DConditioning)
