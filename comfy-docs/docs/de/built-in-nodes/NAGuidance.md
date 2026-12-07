---
url: https://docs.comfy.org/de/built-in-nodes/NAGuidance/
title: Normalisierte Attention-Guidance - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:54.618622+00:00
---

# Normalisierte Attention-Guidance - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/NAGuidance/

Guidance

# Normalisierte Attention-Guidance - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der NAGuidance-Node wendet Normalized Attention Guidance auf ein Modell an.

Seite kopierenSeite kopieren

Der NAGuidance-Node wendet Normalized Attention Guidance auf ein Modell an. Diese Technik ermöglicht die Verwendung negativer Prompts mit destillierten oder Schnell-Modellen, indem der Aufmerksamkeitsmechanismus des Modells während des Sampling-Prozesses modifiziert wird, um die Generierung von unerwünschten Konzepten wegzulenken.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Das Modell, auf das Normalized Attention Guidance angewendet werden soll.| MODEL| Ja| -  
`nag_scale`| Der Skalierungsfaktor für die Guidance. Höhere Werte treiben die Generierung weiter vom negativen Prompt weg. (Standard: 5.0)| FLOAT| Ja| 0.0 - 50.0  
`nag_alpha`| Der Mischungsfaktor für die normalisierte Attention. Ein Wert von 1.0 ersetzt die ursprüngliche Attention vollständig, während 0.0 keine Wirkung hat. (Standard: 0.5)| FLOAT| Ja| 0.0 - 1.0  
`nag_tau`| Ein Skalierungsfaktor, der verwendet wird, um das Normalisierungsverhältnis zu begrenzen. (Standard: 1.5)| FLOAT| Ja| 1.0 - 10.0  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`model`| Das gepatchte Modell mit aktivierter Normalized Attention Guidance.| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/NAGuidance/de.md)

* * *

**Source fingerprint (SHA-256):** `42b4d601312dcbb1c934c6a79bbb5e9fd6598fa5f32b18f5c0affcb596672cba`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/NAGuidance.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/NAGuidance)

[LTXV Raumzeitführung (STG)](https://docs.comfy.org/de/built-in-nodes/LTXVSpatioTemporalGuidance)[SkipLayerGuidanceDiT](https://docs.comfy.org/de/built-in-nodes/SkipLayerGuidanceDiT)
