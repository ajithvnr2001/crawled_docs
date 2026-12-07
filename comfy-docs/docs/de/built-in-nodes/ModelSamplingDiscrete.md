---
url: https://docs.comfy.org/de/built-in-nodes/ModelSamplingDiscrete/
title: ModelSamplingDiscrete - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:53.754715+00:00
---

# ModelSamplingDiscrete - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ModelSamplingDiscrete/

Patch

# ModelSamplingDiscrete - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ist darauf ausgelegt, das Sampling-Verhalten eines Modells zu ändern, indem eine diskrete Sampling-Strategie angewendet wird.

Seite kopierenSeite kopieren

Dieser Node ist darauf ausgelegt, das Sampling-Verhalten eines Modells zu ändern, indem eine diskrete Sampling-Strategie angewendet wird. Er ermöglicht die Auswahl verschiedener Sampling-Methoden wie epsilon, v_prediction, lcm oder x0 und passt optional die Rauschreduzierungsstrategie des Modells basierend auf der Einstellung für das Zero-Shot-Rauschverhältnis (zsnr) an.

## Eingaben

Parameter| Beschreibung| Datentyp| Python-Datentyp  
---|---|---|---  
`model`| Das Modell, auf das die diskrete Sampling-Strategie angewendet wird. Dieser Parameter ist entscheidend, da er das Basismodell definiert, das modifiziert wird.| MODEL| `torch.nn.Module`  
`sampling`| Gibt die diskrete Sampling-Methode an, die auf das Modell angewendet werden soll. Die Wahl der Methode beeinflusst, wie das Modell Samples erzeugt, und bietet unterschiedliche Strategien für das Sampling.| COMBO[STRING]| `str`  
`zsnr`| Ein boolesches Flag, das, wenn aktiviert, die Rauschreduzierungsstrategie des Modells basierend auf dem Zero-Shot-Rauschverhältnis (zsnr) anpasst. Dies kann die Qualität und die Eigenschaften der erzeugten Samples beeinflussen.| `BOOLEAN`| `bool`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp| Python-Datentyp  
---|---|---|---  
`model`| Das modifizierte Modell mit der angewendeten diskreten Sampling-Strategie. Dieses Modell ist nun in der Lage, Samples mit der angegebenen Methode und den Anpassungen zu erzeugen.| MODEL| `torch.nn.Module`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ModelSamplingDiscrete/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ModelSamplingDiscrete.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ModelSamplingDiscrete)

[ModelSamplingContinuousV](https://docs.comfy.org/de/built-in-nodes/ModelSamplingContinuousV)[RenormCFG](https://docs.comfy.org/de/built-in-nodes/RenormCFG)
