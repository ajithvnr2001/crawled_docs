---
url: https://docs.comfy.org/de/built-in-nodes/FlipSigmas/
title: FlipSigmas - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:17.697800+00:00
---

# FlipSigmas - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/FlipSigmas/

Sigmas

# FlipSigmas - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der FlipSigmas-Node dient dazu, die Reihenfolge der in Diffusionsmodellen verwendeten Sigma-Werte umzukehren und sicherzustellen

Seite kopierenSeite kopieren

Der `FlipSigmas`-Node dient dazu, die Reihenfolge der in Diffusionsmodellen verwendeten Sigma-Werte umzukehren und sicherzustellen, dass der erste Wert ungleich null ist, falls er ursprünglich null war. Dieser Vorgang ist entscheidend, um die Rauschpegel in umgekehrter Reihenfolge anzupassen und so den Generierungsprozess in Modellen zu ermöglichen, die durch schrittweises Reduzieren des Rauschens aus den Daten arbeiten.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`sigmas`| Der Parameter `sigmas` repräsentiert die Sequenz der umzukehrenden Sigma-Werte. Diese Sequenz ist entscheidend für die Steuerung der während des Diffusionsprozesses angewendeten Rauschpegel, und ihre Umkehrung ist wesentlich für den umgekehrten Generierungsprozess.| `SIGMAS`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`sigmas`| Die Ausgabe ist die modifizierte Sequenz der Sigma-Werte, umgekehrt und angepasst, um sicherzustellen, dass der erste Wert ungleich null ist, falls er ursprünglich null war, bereit zur Verwendung in nachfolgenden Diffusionsmodell-Operationen.| `SIGMAS`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FlipSigmas/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/FlipSigmas.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/FlipSigmas)

[ExtendIntermediateSigmas](https://docs.comfy.org/de/built-in-nodes/ExtendIntermediateSigmas)[ManualSigmas](https://docs.comfy.org/de/built-in-nodes/ManualSigmas)
