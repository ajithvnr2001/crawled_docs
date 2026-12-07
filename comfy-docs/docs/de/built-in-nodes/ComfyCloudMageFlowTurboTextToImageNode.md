---
url: https://docs.comfy.org/de/built-in-nodes/ComfyCloudMageFlowTurboTextToImageNode/
title: Comfy Cloud Mage Flow Turbo Text zu Bild [BETA] - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:08.278117+00:00
---

# Comfy Cloud Mage Flow Turbo Text zu Bild [BETA] - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ComfyCloudMageFlowTurboTextToImageNode/

Advanced

# Comfy Cloud Mage Flow Turbo Text zu Bild [BETA] - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Comfy-Cloud-Node erzeugt ein Bild aus einem Text-Prompt unter Verwendung des Mage-Flow-Turbo-Workflows (mage-flow-turbo/text-to-image).

Seite kopierenSeite kopieren

Dieser Comfy-Cloud-Node erzeugt ein Bild aus einem Text-Prompt unter Verwendung des Mage-Flow-Turbo-Workflows (`mage-flow-turbo/text-to-image`). Er führt eine destillierte Version des Mage-Flow-Modells aus, die das Bild in 4 Schritten bei einem cfg-Wert von 1 erzeugt und etwa ein Siebtel der GPU-Zeit eines vollständigen Mage-Flow-Durchlaufs benötigt, was ihn zur Variante für schnelle Iterationen macht.

## Eingaben

Die Node-Klasse selbst deklariert in der verfügbaren Quelle keine Eingabe-Widgets; ihr Eingabeschema wird von der gemeinsamen Basisklasse `_ComfyCloudMageFlowNode` geerbt, deren Definition nicht im Quell-Snapshot enthalten ist. Ausgehend von der Node-Zusammenfassung und dem Namen des Text-zu-Bild-Workflows erwartet der Node einen Text-Prompt, der das zu erzeugende Bild beschreibt.

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Prompt`| Der Text-Prompt, der das zu erzeugende Bild beschreibt. Der genaue Parametername wird durch das geerbte Basisschema `_ComfyCloudMageFlowNode` festgelegt und kann von dieser Bezeichnung abweichen.| STRING| Ja| Freitext  
  
Hinweis: In der geerbten Basis-Node-Definition, die in der bereitgestellten Quelle nicht verfügbar ist, können zusätzliche Eingabeparameter vorhanden sein.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`IMAGE`| Das aus dem Text-Prompt erzeugte Bild.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ComfyCloudMageFlowTurboTextToImageNode/de.md)

* * *

**Source fingerprint (SHA-256):** `8d867a0c906028597ef52c75f5c9a994fdc00211c7aae410ffca8204943f0c34`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ComfyCloudMageFlowTurboTextToImageNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ComfyCloudMageFlowTurboTextToImageNode)

[Comfy Cloud Mage Flow Text zu Bild [BETA]](https://docs.comfy.org/de/built-in-nodes/ComfyCloudMageFlowTextToImageNode)[Comfy Cloud Z-Image Turbo Text zu Bild [BETA]](https://docs.comfy.org/de/built-in-nodes/ComfyCloudZImageTurboNode)
