---
url: https://docs.comfy.org/de/built-in-nodes/SetFirstSigma/
title: SetFirstSigma - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:12.798945+00:00
---

# SetFirstSigma - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SetFirstSigma/

Sigmas

# SetFirstSigma - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der SetFirstSigma-Node ändert eine Sigma-Sequenz, indem nur ihr erster Wert durch einen benutzerdefinierten Sigma-Wert ersetzt wird.

Seite kopierenSeite kopieren

Der SetFirstSigma-Node ändert eine Sigma-Sequenz, indem nur ihr erster Wert durch einen benutzerdefinierten Sigma-Wert ersetzt wird. Er nimmt eine vorhandene Sigma-Sequenz und einen neuen Sigma-Wert entgegen und gibt eine neue Sigma-Sequenz zurück, in der alle Werte außer dem ersten unverändert bleiben.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Sigmas`| Die Eingabesequenz der zu ändernden Sigma-Werte| SIGMAS| Ja| -  
`Sigma`| Der neue Sigma-Wert, der als erstes Element in der Sequenz festgelegt werden soll (Standard: 136.0)| FLOAT| Ja| 0.0 bis 20000.0 (Schritt: 0.001)  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`sigmas`| Die geänderte Sigma-Sequenz, bei der das erste Element durch den benutzerdefinierten Sigma-Wert ersetzt wurde| SIGMAS  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SetFirstSigma/de.md)

* * *

**Source fingerprint (SHA-256):** `5302bc61a7ca094fee9ee2ad8c9dc32997ef0bbf27c9945acd7287e7df6b6db3`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SetFirstSigma.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SetFirstSigma)

[SamplingPercentToSigma](https://docs.comfy.org/de/built-in-nodes/SamplingPercentToSigma)[SplitSigmas](https://docs.comfy.org/de/built-in-nodes/SplitSigmas)
