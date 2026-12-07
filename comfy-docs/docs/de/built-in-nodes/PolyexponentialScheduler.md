---
url: https://docs.comfy.org/de/built-in-nodes/PolyexponentialScheduler/
title: PolyexponentialScheduler - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:59.040747+00:00
---

# PolyexponentialScheduler - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/PolyexponentialScheduler/

Schedulers

# PolyexponentialScheduler - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node PolyexponentialScheduler ist dafür ausgelegt, eine Folge von Rauschpegeln (Sigmas) basierend auf einem polyexponentiellen Rauschplan zu erzeugen.

Seite kopierenSeite kopieren

Der Node PolyexponentialScheduler ist dafür ausgelegt, eine Folge von Rauschpegeln (Sigmas) basierend auf einem polyexponentiellen Rauschplan zu erzeugen. Dieser Plan ist eine Polynomfunktion im Logarithmus von Sigma und ermöglicht eine flexible und anpassbare Progression der Rauschpegel während des Diffusionsprozesses.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Schritte`| Gibt die Anzahl der Schritte im Diffusionsprozess an und beeinflusst damit die Granularität der erzeugten Rauschpegel.| INT  
`sigma_max`| Der maximale Rauschpegel, der die Obergrenze des Rauschplans festlegt.| FLOAT  
`sigma_min`| Der minimale Rauschpegel, der die Untergrenze des Rauschplans festlegt.| FLOAT  
`rho`| Ein Parameter, der die Form des polyexponentiellen Rauschplans steuert und beeinflusst, wie sich die Rauschpegel zwischen Minimal- und Maximalwert entwickeln.| FLOAT  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`sigmas`| Die Ausgabe ist eine Folge von Rauschpegeln (Sigmas), die auf den angegebenen polyexponentiellen Rauschplan zugeschnitten ist.| SIGMAS  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PolyexponentialScheduler/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/PolyexponentialScheduler.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/PolyexponentialScheduler)

[OptimalStepsScheduler](https://docs.comfy.org/de/built-in-nodes/OptimalStepsScheduler)[SDTurboScheduler](https://docs.comfy.org/de/built-in-nodes/SDTurboScheduler)
