---
url: https://docs.comfy.org/de/built-in-nodes/Mahiro/
title: Positiv gewichtete Guidance - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:46.064039+00:00
---

# Positiv gewichtete Guidance - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Mahiro/

Experimental

# Positiv gewichtete Guidance - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Mahiro-Node modifiziert die Guidance-Funktion, um stärker auf die Richtung des positiven Prompts zu fokussieren

Seite kopierenSeite kopieren

Der Mahiro-Node modifiziert die Guidance-Funktion, um stärker auf die Richtung des positiven Prompts zu fokussieren, anstatt auf die Differenz zwischen positivem und negativem Prompt. Er erstellt ein gepatchtes Modell, das einen benutzerdefinierten Guidance-Skalierungsansatz unter Verwendung der Kosinusähnlichkeit zwischen normalisierten bedingten und unbedingten entrauschten Ausgaben anwendet. Dieser experimentelle Node hilft dabei, die Generierung stärker in die beabsichtigte Richtung des positiven Prompts zu lenken.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Das Modell, das mit der modifizierten Guidance-Funktion gepatcht werden soll| MODEL| Ja|   
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`patched_model`| Das modifizierte Modell mit angewendeter Mahiro-Guidance-Funktion| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Mahiro/de.md)

* * *

**Source fingerprint (SHA-256):** `56f13cd14ffde21ab980850b62e07bdd4db6733a545f9329bf908c6030147981`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Mahiro.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Mahiro)

[LoRA extrahieren und speichern](https://docs.comfy.org/de/built-in-nodes/LoraSave)[Perp-Neg (VERALTET – durch Perp-Neg Guider ersetzt)](https://docs.comfy.org/de/built-in-nodes/PerpNeg)
