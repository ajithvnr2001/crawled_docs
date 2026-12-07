---
url: https://docs.comfy.org/de/built-in-nodes/CFGZeroStar/
title: CFGZeroStar - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:04.757573+00:00
---

# CFGZeroStar - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/CFGZeroStar/

Guidance

# CFGZeroStar - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der CFGZeroStar-Node wendet eine spezialisierte Guidance-Skalierungstechnik auf Diffusionsmodelle an.

Seite kopierenSeite kopieren

Der CFGZeroStar-Node wendet eine spezialisierte Guidance-Skalierungstechnik auf Diffusionsmodelle an. Er modifiziert den Classifier-Free-Guidance-Prozess, indem er einen optimierten Skalierungsfaktor auf Basis der Differenz zwischen bedingten und unbedingten Vorhersagen berechnet. Dieser Ansatz passt die endgültige Ausgabe an, um eine verbesserte Kontrolle über den Generierungsprozess zu ermöglichen und gleichzeitig die Modellstabilität zu erhalten.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Das Diffusionsmodell, das mit der CFGZeroStar-Guidance-Skalierungstechnik modifiziert werden soll| MODEL| Ja| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`patched_model`| Das modifizierte Modell mit angewendeter CFGZeroStar-Guidance-Skalierung| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/CFGZeroStar/de.md)

* * *

**Source fingerprint (SHA-256):** `4ec70f67eed8aaca964ce3dfb5b650af2f44d34bcde3b74c3886c91e1e8e8cc0`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/CFGZeroStar.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/CFGZeroStar)

[CFGNorm](https://docs.comfy.org/de/built-in-nodes/CFGNorm)[LTXV Modalitätssteuerung (A/V-Kopplung)](https://docs.comfy.org/de/built-in-nodes/LTXVModalityGuidance)
