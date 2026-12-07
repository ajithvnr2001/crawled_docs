---
url: https://docs.comfy.org/de/built-in-nodes/SamplerDPMPP_SDE/
title: SamplerDPMPP_SDE - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:08.224105+00:00
---

# SamplerDPMPP_SDE - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SamplerDPMPP_SDE/

Samplers

# SamplerDPMPP_SDE - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

SamplerDPMPPSDE erstellt einen DPM++ SDE-Sampler (stochastische Differentialgleichung) zur Verwendung im Sampling-Prozess.

Seite kopierenSeite kopieren

## Überblick

SamplerDPMPP_SDE erstellt einen DPM++ SDE-Sampler (stochastische Differentialgleichung) zur Verwendung im Sampling-Prozess. Dieser Sampler bietet eine stochastische Sampling-Methode mit konfigurierbaren Rauschparametern und Geräteauswahl. Er gibt ein Sampler-Objekt zurück, das in der Sampling-Pipeline verwendet werden kann.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`eta`| Steuert die Stochastizität des Sampling-Prozesses (Standard: 1.0)| FLOAT| Ja| 0.0 - 100.0  
`s_noise`| Steuert die Menge an Rauschen, die während des Samplings hinzugefügt wird (Standard: 1.0)| FLOAT| Ja| 0.0 - 100.0  
`r`| Ein Parameter, der das Sampling-Verhalten beeinflusst (Standard: 0.5)| FLOAT| Ja| 0.0 - 100.0  
`Noise-Device`| Wählt das Gerät aus, auf dem Rauschberechnungen durchgeführt werden. Bei Einstellung auf “cpu” wird der `dpmpp_sde`-Sampler erstellt; bei Einstellung auf “gpu” wird der `dpmpp_sde_gpu`-Sampler erstellt (Standard: “gpu”)| COMBO| Ja| ”gpu"  
"cpu”  
  
Hinweis: Alle Eingaben sind als erweiterte Parameter markiert. Die Auswahl von `noise_device` ändert, welche Sampler-Variante erstellt wird: “cpu” wird `dpmpp_sde` zugeordnet und “gpu” wird `dpmpp_sde_gpu` zugeordnet.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`sampler`| Gibt ein konfiguriertes DPM++ SDE-Sampler-Objekt zur Verwendung in Sampling-Pipelines zurück| SAMPLER  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SamplerDPMPP_SDE/de.md)

* * *

**Source fingerprint (SHA-256):** `56949712f245abfcc48c09d7d14a1a7778e80ba58535e538484c382d7e0d02c6`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SamplerDPMPP_SDE.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SamplerDPMPP_SDE)

[SamplerDPMPP_3M_SDE](https://docs.comfy.org/de/built-in-nodes/SamplerDPMPP_3M_SDE)[SamplerER_SDE](https://docs.comfy.org/de/built-in-nodes/SamplerER_SDE)
