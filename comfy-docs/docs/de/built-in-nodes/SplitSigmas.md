---
url: https://docs.comfy.org/de/built-in-nodes/SplitSigmas/
title: SplitSigmas - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:14.310955+00:00
---

# SplitSigmas - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SplitSigmas/

Sigmas

# SplitSigmas - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der SplitSigmas-Node dient dazu, eine Sequenz von Sigma-Werten anhand eines angegebenen Schritts in zwei Teile zu unterteilen.

Seite kopierenSeite kopieren

Der SplitSigmas-Node dient dazu, eine Sequenz von Sigma-Werten anhand eines angegebenen Schritts in zwei Teile zu unterteilen. Diese Funktionalität ist entscheidend für Vorgänge, die eine unterschiedliche Behandlung oder Verarbeitung des Anfangs- und des nachfolgenden Teils der Sigma-Sequenz erfordern, und ermöglicht eine flexiblere und gezieltere Manipulation dieser Werte.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`sigmas`| Der Parameter `sigmas` stellt die Sequenz der zu teilenden Sigma-Werte dar. Er ist entscheidend für die Bestimmung des Teilungspunkts und der resultierenden beiden Sigma-Wert-Sequenzen und beeinflusst die Ausführung und die Ergebnisse des Nodes.| `SIGMAS`  
`step`| Der Parameter `step` gibt den Index an, an dem die Sigma-Sequenz geteilt werden soll. Er spielt eine entscheidende Rolle bei der Definition der Grenze zwischen den beiden resultierenden Sigma-Sequenzen und beeinflusst die Funktionalität des Nodes sowie die Eigenschaften der Ausgabe.| `INT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`sigmas`| Der Node gibt zwei Sequenzen von Sigma-Werten aus, die jeweils einen Teil der ursprünglichen, am angegebenen Schritt geteilten Sequenz darstellen. Diese Ausgaben sind entscheidend für nachfolgende Vorgänge, die eine unterschiedliche Behandlung von Sigma-Werten erfordern.| `SIGMAS`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SplitSigmas/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SplitSigmas.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SplitSigmas)

[SetFirstSigma](https://docs.comfy.org/de/built-in-nodes/SetFirstSigma)[SplitSigmasDenoise](https://docs.comfy.org/de/built-in-nodes/SplitSigmasDenoise)
