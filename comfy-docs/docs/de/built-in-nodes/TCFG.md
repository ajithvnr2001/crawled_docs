---
url: https://docs.comfy.org/de/built-in-nodes/TCFG/
title: CFG mit tangentialer D\u00e4mpfung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:15.986003+00:00
---

# CFG mit tangentialer Dämpfung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/TCFG/

Guidance

# CFG mit tangentialer Dämpfung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

TCFG (Tangential Damping CFG) verfeinert die unbedingten (negativen) Vorhersagen

Seite kopierenSeite kopieren

TCFG (Tangential Damping CFG) verfeinert die unbedingten (negativen) Vorhersagen, um sie während des Sampling-Prozesses besser an den bedingten (positiven) Vorhersagen auszurichten. Diese Technik verbessert die Ausgabequalität, indem sie eine tangentiale Dämpfung auf die unbedingte Führung anwendet, basierend auf dem Forschungspapier 2503.18137. Der Node ändert das Sampling-Verhalten des Modells, indem er anpasst, wie unbedingte Vorhersagen während der Classifier-Free-Guidance verarbeitet werden.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Das Modell, auf das Tangential Damping CFG angewendet wird| MODEL| Ja| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`patched_model`| Das geänderte Modell mit angewendetem Tangential Damping CFG| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TCFG/de.md)

* * *

**Source fingerprint (SHA-256):** `6e0e1df09bdc29f14a4828ec54fd29f89926b9d8121bc8ba9f95ce066b899e95`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/TCFG.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/TCFG)

[SkipLayerGuidanceSD3](https://docs.comfy.org/de/built-in-nodes/SkipLayerGuidanceSD3)[CLIP-Hooks festlegen](https://docs.comfy.org/de/built-in-nodes/SetClipHooks)
