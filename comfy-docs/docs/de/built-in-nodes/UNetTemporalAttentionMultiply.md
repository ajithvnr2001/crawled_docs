---
url: https://docs.comfy.org/de/built-in-nodes/UNetTemporalAttentionMultiply/
title: UNetTemporalAttentionMultiply - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:23.536940+00:00
---

# UNetTemporalAttentionMultiply - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/UNetTemporalAttentionMultiply/

Attention Experiments

# UNetTemporalAttentionMultiply - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node UNetTemporalAttentionMultiply wendet Multiplikationsfaktoren auf verschiedene Arten von Attention-Mechanismen in einem temporalen UNet-Modell an.

Seite kopierenSeite kopieren

Der Node UNetTemporalAttentionMultiply wendet Multiplikationsfaktoren auf verschiedene Arten von Attention-Mechanismen in einem temporalen UNet-Modell an. Er modifiziert das Modell, indem er die Gewichtungen von Self-Attention- und Cross-Attention-Schichten anpasst und dabei zwischen strukturellen und temporalen Komponenten unterscheidet. Dies ermöglicht eine Feinabstimmung des Einflusses, den jeder Attention-Typ auf die Ausgabe des Modells hat.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Das Eingabemodell, das mit Attention-Multiplikatoren modifiziert werden soll| MODEL| Ja| -  
`self_structural`| Multiplikator für strukturelle Komponenten der Self-Attention (Standard: 1.0)| FLOAT| Nein| 0.0 - 10.0  
`self_temporal`| Multiplikator für temporale Komponenten der Self-Attention (Standard: 1.0)| FLOAT| Nein| 0.0 - 10.0  
`cross_structural`| Multiplikator für strukturelle Komponenten der Cross-Attention (Standard: 1.0)| FLOAT| Nein| 0.0 - 10.0  
`cross_temporal`| Multiplikator für temporale Komponenten der Cross-Attention (Standard: 1.0)| FLOAT| Nein| 0.0 - 10.0  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`model`| Das modifizierte Modell mit angepassten Attention-Gewichtungen| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/UNetTemporalAttentionMultiply/de.md)

* * *

**Source fingerprint (SHA-256):** `b43c7c51cbc71349dd267c4abe1704899a394e205a60a13b45869f690d83a0f0`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/UNetTemporalAttentionMultiply.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/UNetTemporalAttentionMultiply)

[UNetSelfAttentionMultiply](https://docs.comfy.org/de/built-in-nodes/UNetSelfAttentionMultiply)[StableCascade_SuperResolutionControlnet](https://docs.comfy.org/de/built-in-nodes/StableCascade_SuperResolutionControlnet)
