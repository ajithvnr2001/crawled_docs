---
url: https://docs.comfy.org/de/built-in-nodes/ConditioningSetDefaultCombine/
title: Kond.-Standardkombination festlegen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:09.986506+00:00
---

# Kond.-Standardkombination festlegen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ConditioningSetDefaultCombine/

Hooks

# Kond.-Standardkombination festlegen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node kombiniert eine primäre Conditioning-Eingabe mit einer Standard-Conditioning-Eingabe mithilfe eines Hook-basierten Systems.

Seite kopierenSeite kopieren

Dieser Node kombiniert eine primäre Conditioning-Eingabe mit einer Standard-Conditioning-Eingabe mithilfe eines Hook-basierten Systems. Er führt die beiden Conditioning-Quellen zu einer einzigen Ausgabe zusammen, wodurch das Standard-Conditioning als Fallback oder Basis dienen kann, wenn das primäre Conditioning unvollständig ist.

## Eingaben

Parameter| Beschreibung| Datentyp| Eingabetyp| Standardwert| Bereich  
---|---|---|---|---|---  
`cond`| Die primäre Conditioning-Eingabe, die verarbeitet und kombiniert werden soll| CONDITIONING| Erforderlich| -| -  
`cond_DEFAULT`| Die Standard-Conditioning-Daten, die mit dem primären Conditioning kombiniert werden sollen| CONDITIONING| Erforderlich| -| -  
`Hooks`| Optionale Hook-Konfiguration, die steuert, wie die Conditioning-Daten verarbeitet und kombiniert werden| HOOKS| Optional| -| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`CONDITIONING`| Die kombinierten Conditioning-Daten, die aus dem Zusammenführen der primären und der Standard-Conditioning-Eingaben resultieren| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningSetDefaultCombine/de.md)

* * *

**Source fingerprint (SHA-256):** `5e6c95f454c7e262878cc362c6b199e01abff10f803c81afe6e76a317c30d039`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ConditioningSetDefaultCombine.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ConditioningSetDefaultCombine)

[Hooks kombinieren [8]](https://docs.comfy.org/de/built-in-nodes/CombineHooks8)[Cond-Paar mit Standardwerten kombinieren](https://docs.comfy.org/de/built-in-nodes/PairConditioningSetDefaultCombine)
