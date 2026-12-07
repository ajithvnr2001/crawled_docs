---
url: https://docs.comfy.org/de/built-in-nodes/VPScheduler/
title: VPScheduler - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:25.029013+00:00
---

# VPScheduler - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/VPScheduler/

Schedulers

# VPScheduler - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node VPScheduler dient dazu, eine Sequenz von Rauschpegeln (Sigmas) basierend auf der Variance-Preserving-(VP)-Scheduling-Methode zu erzeugen.

Seite kopierenSeite kopieren

Der Node VPScheduler dient dazu, eine Sequenz von Rauschpegeln (Sigmas) basierend auf der Variance-Preserving-(VP)-Scheduling-Methode zu erzeugen. Diese Sequenz ist entscheidend für die Steuerung des Denoising-Prozesses in Diffusionsmodellen und ermöglicht die kontrollierte Generierung von Bildern oder anderen Datentypen.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`steps`| Gibt die Anzahl der Schritte im Diffusionsprozess an und beeinflusst die Granularität der erzeugten Rauschpegel.| INT  
`beta_d`| Bestimmt die Gesamtverteilung des Rauschpegels und beeinflusst die Varianz der erzeugten Rauschpegel.| FLOAT  
`beta_min`| Legt die Untergrenze für den Rauschpegel fest, sodass das Rauschen einen bestimmten Schwellenwert nicht unterschreitet.| FLOAT  
`eps_s`| Passt den Start-Epsilon-Wert an und optimiert den anfänglichen Rauschpegel im Diffusionsprozess fein.| FLOAT  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`sigmas`| Eine Sequenz von Rauschpegeln (Sigmas), die basierend auf der VP-Scheduling-Methode erzeugt wird und dazu dient, den Denoising-Prozess in Diffusionsmodellen zu steuern.| SIGMAS  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VPScheduler/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/VPScheduler.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/VPScheduler)

[SDTurboScheduler](https://docs.comfy.org/de/built-in-nodes/SDTurboScheduler)[ExtendIntermediateSigmas](https://docs.comfy.org/de/built-in-nodes/ExtendIntermediateSigmas)
