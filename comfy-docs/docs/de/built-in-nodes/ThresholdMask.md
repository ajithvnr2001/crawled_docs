---
url: https://docs.comfy.org/de/built-in-nodes/ThresholdMask/
title: Schwellenwertmaske - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:19.802954+00:00
---

# Schwellenwertmaske - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ThresholdMask/

Mask

# Schwellenwertmaske - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der ThresholdMask-Node wandelt eine Maske in eine binäre Maske um, indem er einen Schwellenwert anwendet.

Seite kopierenSeite kopieren

Der ThresholdMask-Node wandelt eine Maske in eine binäre Maske um, indem er einen Schwellenwert anwendet. Er vergleicht jedes Pixel in der Eingabemaske mit dem angegebenen Schwellenwert und erstellt eine neue Maske, in der Pixel oberhalb des Schwellenwerts 1 (weiß) werden und Pixel auf oder unterhalb des Schwellenwerts 0 (schwarz) werden.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`mask`| Die zu verarbeitende Eingabemaske| MASK| Ja| -  
`Wert`| Der Schwellenwert für die Binarisierung (Standard: 0.5)| FLOAT| Ja| 0.0 - 1.0  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`mask`| Die resultierende binäre Maske nach der Schwellenwertanwendung| MASK  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ThresholdMask/de.md)

* * *

**Source fingerprint (SHA-256):** `eff4479b70c1ca87ba9ba17b771edf5d816cf13c12ac0767cd7ee79d18e326c3`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ThresholdMask.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ThresholdMask)

[Einfarbige Maske erstellen](https://docs.comfy.org/de/built-in-nodes/SolidMask)[VOID-Quadmask-Vorverarbeitung](https://docs.comfy.org/de/built-in-nodes/VOIDQuadmaskPreprocess)
