---
url: https://docs.comfy.org/de/built-in-nodes/SamplerDPMPP_2S_Ancestral/
title: SamplerDPMPP_2S_Ancestral - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:08.374483+00:00
---

# SamplerDPMPP_2S_Ancestral - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SamplerDPMPP_2S_Ancestral/

Samplers

# SamplerDPMPP_2S_Ancestral - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der SamplerDPMPP2SAncestral-Node erstellt einen Sampler, der die Sampling-Methode DPM++ 2S Ancestral zur Bilderzeugung verwendet.

Seite kopierenSeite kopieren

Der SamplerDPMPP_2S_Ancestral-Node erstellt einen Sampler, der die Sampling-Methode DPM++ 2S Ancestral zur Bilderzeugung verwendet. Dieser Sampler kombiniert deterministische und stochastische Elemente, um variierte Ergebnisse zu erzeugen und dennoch eine gewisse Konsistenz beizubehalten. Er ermöglicht die Steuerung von Zufälligkeit und Rauschpegeln während des Sampling-Prozesses.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`eta`| Steuert die Menge des während des Samplings hinzugefügten stochastischen Rauschens (Standard: 1.0)| FLOAT| Ja| 0.0 - 100.0 (Schritt 0.01)  
`s_noise`| Steuert die Skalierung des während des Sampling-Prozesses angewendeten Rauschens (Standard: 1.0)| FLOAT| Ja| 0.0 - 100.0 (Schritt 0.01)  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`sampler`| Gibt ein konfiguriertes Sampler-Objekt zurück, das in der Sampling-Pipeline verwendet werden kann| SAMPLER  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SamplerDPMPP_2S_Ancestral/de.md)

* * *

**Source fingerprint (SHA-256):** `8d20ec21e6c699965753413d9ef8b6191553c4b7b606d93c10470aa9d988a308`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SamplerDPMPP_2S_Ancestral.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SamplerDPMPP_2S_Ancestral)

[SamplerDPMPP_2M_SDE](https://docs.comfy.org/de/built-in-nodes/SamplerDPMPP_2M_SDE)[SamplerDPMPP_3M_SDE](https://docs.comfy.org/de/built-in-nodes/SamplerDPMPP_3M_SDE)
