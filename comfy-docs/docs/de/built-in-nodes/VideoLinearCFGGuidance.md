---
url: https://docs.comfy.org/de/built-in-nodes/VideoLinearCFGGuidance/
title: Lineare CFG-Steuerung f\u00fcr Video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:26.755836+00:00
---

# Lineare CFG-Steuerung für Video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/VideoLinearCFGGuidance/

Guiders

# Lineare CFG-Steuerung für Video - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der VideoLinearCFGGuidance-Node wendet eine lineare Conditioning-Guidance-Skala auf ein Videomodell an und passt den Einfluss der konditionierten und

Seite kopierenSeite kopieren

Der VideoLinearCFGGuidance-Node wendet eine lineare Conditioning-Guidance-Skala auf ein Videomodell an und passt den Einfluss der konditionierten und unkonditionierten Komponenten über einen angegebenen Bereich an. Dadurch wird eine dynamische Steuerung des Generierungsprozesses ermöglicht, sodass die Ausgabe des Modells basierend auf dem gewünschten Grad der Konditionierung fein abgestimmt werden kann.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`model`| Der Parameter `model` repräsentiert das Videomodell, auf das die lineare CFG-Guidance angewendet wird. Er ist entscheidend für die Definition des Basismodells, das mit der Guidance-Skala modifiziert wird.| MODEL  
`min_cfg`| Der Parameter `min_cfg` gibt die minimale Conditioning-Guidance-Skala an, die angewendet wird, und dient als Ausgangspunkt für die lineare Skalenanpassung. Er spielt eine Schlüsselrolle bei der Bestimmung der unteren Grenze der Guidance-Skala und beeinflusst die Ausgabe des Modells.| `FLOAT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`model`| Die Ausgabe ist eine modifizierte Version des Eingabemodells, auf die die lineare CFG-Guidance-Skala angewendet wurde. Dieses angepasste Modell ist in der Lage, Ausgaben mit unterschiedlichem Grad der Konditionierung basierend auf der angegebenen Guidance-Skala zu generieren.| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VideoLinearCFGGuidance/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/VideoLinearCFGGuidance.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/VideoLinearCFGGuidance)

[LTXV Dual CFG Guider](https://docs.comfy.org/de/built-in-nodes/LTXVDualCFGGuider)[Video-Dreiecks-CFG-Führung](https://docs.comfy.org/de/built-in-nodes/VideoTriangleCFGGuidance)
