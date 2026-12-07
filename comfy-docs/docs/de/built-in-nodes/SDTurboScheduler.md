---
url: https://docs.comfy.org/de/built-in-nodes/SDTurboScheduler/
title: SDTurboScheduler - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:07.582384+00:00
---

# SDTurboScheduler - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SDTurboScheduler/

Schedulers

# SDTurboScheduler - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

SDTurboScheduler dient dazu, eine Sequenz von Sigma-Werten für das Bild-Sampling zu erzeugen und die Sequenz abhängig vom Denoise-Level und der angegebenen

Seite kopierenSeite kopieren

SDTurboScheduler dient dazu, eine Sequenz von Sigma-Werten für das Bild-Sampling zu erzeugen und die Sequenz abhängig vom Denoise-Level und der angegebenen Anzahl von Schritten anzupassen. Er nutzt die Sampling-Fähigkeiten eines bestimmten Modells, um diese Sigma-Werte zu erzeugen, die entscheidend für die Steuerung des Denoising-Prozesses während der Bilderzeugung sind.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`model`| Der Parameter `model` gibt das generative Modell an, das zur Erzeugung der Sigma-Werte verwendet werden soll. Er ist entscheidend für das spezifische Sampling-Verhalten und die Fähigkeiten des Schedulers.| `MODEL`  
`steps`| Der Parameter `steps` bestimmt die Länge der zu erzeugenden Sigma-Sequenz und beeinflusst direkt die Granularität des Denoising-Prozesses.| `INT`  
`denoise`| Der Parameter `denoise` passt den Startpunkt der Sigma-Sequenz an und ermöglicht eine feinere Steuerung des Denoising-Levels, das während der Bilderzeugung angewendet wird.| `FLOAT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`sigmas`| Eine Sequenz von Sigma-Werten, die basierend auf dem angegebenen Modell, den Schritten und dem Denoise-Level erzeugt wird. Diese Werte sind wesentlich für die Steuerung des Denoising-Prozesses bei der Bilderzeugung.| `SIGMAS`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SDTurboScheduler/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SDTurboScheduler.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SDTurboScheduler)

[PolyexponentialScheduler](https://docs.comfy.org/de/built-in-nodes/PolyexponentialScheduler)[VPScheduler](https://docs.comfy.org/de/built-in-nodes/VPScheduler)
