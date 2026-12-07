---
url: https://docs.comfy.org/de/built-in-nodes/ConditioningMultiply/
title: Konditionierung (Multiplizieren) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:09.497103+00:00
---

# Konditionierung (Multiplizieren) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ConditioningMultiply/

Transform

# Konditionierung (Multiplizieren) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node multipliziert die Konditionierungswerte mit einem angegebenen Faktor

Seite kopierenSeite kopieren

Dieser Node multipliziert die Konditionierungswerte mit einem angegebenen Faktor, sodass Sie den Einfluss der Konditionierung auf den Generierungsprozess skalieren können. Dazu wird der Multiplikator sowohl auf den Haupt-Konditionierungstensor als auch auf die gepoolten Ausgabewerte angewendet.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`conditioning`| Die zu skalierenden Konditionierungsdaten| CONDITIONING| Ja| -  
`Multiplikator`| Der Faktor, mit dem die Konditionierungswerte multipliziert werden (Standard: 1.0)| FLOAT| Ja| -100.0 bis 100.0 (Schritt: 0.01)  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`CONDITIONING`| Die skalierten Konditionierungsdaten mit multiplizierten Werten| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningMultiply/de.md)

* * *

**Source fingerprint (SHA-256):** `8d241e3d5d91e513c24ade5b4bece4bf879fe093a4be6d53dab11a5a0bf55616`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ConditioningMultiply.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ConditioningMultiply)

[Konditionierung (Verketten)](https://docs.comfy.org/de/built-in-nodes/ConditioningConcat)[Konditionierung (Bereich festlegen)](https://docs.comfy.org/de/built-in-nodes/ConditioningSetArea)
