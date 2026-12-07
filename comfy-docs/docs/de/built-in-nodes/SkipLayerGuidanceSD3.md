---
url: https://docs.comfy.org/de/built-in-nodes/SkipLayerGuidanceSD3/
title: SkipLayerGuidanceSD3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:13.070875+00:00
---

# SkipLayerGuidanceSD3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SkipLayerGuidanceSD3/

Guidance

# SkipLayerGuidanceSD3 - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der SkipLayerGuidanceSD3-Node verbessert die Führung in Richtung detaillierter Struktur

Seite kopierenSeite kopieren

Der SkipLayerGuidanceSD3-Node verbessert die Führung in Richtung detaillierter Struktur, indem er einen zusätzlichen Satz Classifier-Free-Guidance mit übersprungenen Layern anwendet. Diese experimentelle Implementierung ist von Perturbed Attention Guidance inspiriert und funktioniert, indem sie während des negativen Konditionierungsprozesses selektiv bestimmte Layer umgeht, um strukturelle Details in der generierten Ausgabe zu verbessern.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Das Modell, auf das die Skip-Layer-Guidance angewendet werden soll| MODEL| Ja| -  
`Ebenen`| Kommagetrennte Liste der zu überspringenden Layer-Indizes (Standard: “7, 8, 9”)| STRING| Ja| -  
`Skalierung`| Die Stärke des Skip-Layer-Guidance-Effekts (Standard: 3.0)| FLOAT| Ja| 0.0 - 10.0  
`Startprozentsatz`| Der Startpunkt der Guidance-Anwendung als Prozentsatz der Gesamtschritte (Standard: 0.01)| FLOAT| Ja| 0.0 - 1.0  
`Endprozentsatz`| Der Endpunkt der Guidance-Anwendung als Prozentsatz der Gesamtschritte (Standard: 0.15)| FLOAT| Ja| 0.0 - 1.0  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`model`| Das modifizierte Modell mit angewendeter Skip-Layer-Guidance| MODEL  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SkipLayerGuidanceSD3/de.md)

* * *

**Source fingerprint (SHA-256):** `8fba6e3037387e6beab64175099de1c96babdd492609099ba8ad3a49a6c34efe`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SkipLayerGuidanceSD3.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SkipLayerGuidanceSD3)

[SkipLayerGuidanceDiTSimple](https://docs.comfy.org/de/built-in-nodes/SkipLayerGuidanceDiTSimple)[CFG mit tangentialer Dämpfung](https://docs.comfy.org/de/built-in-nodes/TCFG)
