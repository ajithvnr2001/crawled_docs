---
url: https://docs.comfy.org/de/built-in-nodes/SelfAttentionGuidance/
title: Self-Attention-F\u00fchrung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:12.241681+00:00
---

# Self-Attention-Führung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SelfAttentionGuidance/

Experimental

# Self-Attention-Führung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Knoten Self-Attention Guidance wendet Guidance auf Diffusionsmodelle an, indem er den Attention-Mechanismus während des Sampling-Prozesses modifiziert.

Seite kopierenSeite kopieren

Der Knoten Self-Attention Guidance wendet Guidance auf Diffusionsmodelle an, indem er den Attention-Mechanismus während des Sampling-Prozesses modifiziert. Er erfasst Attention-Scores aus unbedingten Denoising-Schritten und verwendet sie, um unscharfe Guidance-Karten zu erstellen, die die endgültige Ausgabe beeinflussen. Diese Technik hilft, den Generierungsprozess zu steuern, indem sie die eigenen Attention-Muster des Modells nutzt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Das Diffusionsmodell, auf das Self-Attention-Guidance angewendet werden soll| MODEL| Ja| -  
`Skalierung`| Die Stärke des Self-Attention-Guidance-Effekts (Standard: 0.5)| FLOAT| Nein| -2.0 bis 5.0  
`Unschärfe-Sigma`| Der Grad der Unschärfe, der zum Erstellen der Guidance-Karte angewendet wird (Standard: 2.0)| FLOAT| Nein| 0.0 bis 10.0  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`model`| Das modifizierte Modell mit angewendeter Self-Attention-Guidance| MODEL  
  
**Hinweis:** Dieser Knoten ist derzeit experimentell und weist Einschränkungen bei Chunked-Batches auf. Er kann Attention-Scores nur aus einem UNet-Aufruf speichern und funktioniert möglicherweise nicht ordnungsgemäß bei größeren Batchgrößen.

> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SelfAttentionGuidance/de.md)

* * *

**Source fingerprint (SHA-256):** `ab8f7a0cf19c85f8e77b2d6b380c0224a407a900a42341de7503f5394a3216fb`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SelfAttentionGuidance.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SelfAttentionGuidance)

[SamplerEulerCFG++](https://docs.comfy.org/de/built-in-nodes/SamplerEulerCFGpp)[TorchCompileModel](https://docs.comfy.org/de/built-in-nodes/TorchCompileModel)
