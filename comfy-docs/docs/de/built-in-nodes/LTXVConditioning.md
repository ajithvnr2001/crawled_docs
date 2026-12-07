---
url: https://docs.comfy.org/de/built-in-nodes/LTXVConditioning/
title: LTXVConditioning - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:36.162906+00:00
---

# LTXVConditioning - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LTXVConditioning/

Ltxv

# LTXVConditioning - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der LTXVConditioning-Node fügt sowohl positiven als auch negativen Konditionierungseingaben Bildrateninformationen für Videogenerierungsmodelle hinzu.

Seite kopierenSeite kopieren

Der LTXVConditioning-Node fügt sowohl positiven als auch negativen Konditionierungseingaben Bildrateninformationen für Videogenerierungsmodelle hinzu. Er nimmt vorhandene Konditionierungsdaten und wendet den angegebenen Bildratenwert auf beide Konditionierungssätze an, sodass sie für die Verarbeitung durch Videomodelle geeignet sind.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`positive`| Die positive Konditionierungseingabe, die die Bildrateninformationen erhält| CONDITIONING| Ja| -  
`negative`| Die negative Konditionierungseingabe, die die Bildrateninformationen erhält| CONDITIONING| Ja| -  
`frame_rate`| Der Bildratenwert, der auf beide Konditionierungssätze angewendet wird (Standard: 25.0)| FLOAT| Ja| 0.0 - 1000.0 (Schritt: 0.01)  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`positive`| Die positive Konditionierung mit angewendeten Bildrateninformationen| CONDITIONING  
`negative`| Die negative Konditionierung mit angewendeten Bildrateninformationen| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LTXVConditioning/de.md)

* * *

**Source fingerprint (SHA-256):** `c8546b691329f2934995f97a6db2e1393d2928bf1a7438fd079d52f87bee1c35`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LTXVConditioning.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LTXVConditioning)

[LTXV Latent-Guide hinzufügen](https://docs.comfy.org/de/built-in-nodes/LTXVAddLatentGuide)[LTXVCropGuides](https://docs.comfy.org/de/built-in-nodes/LTXVCropGuides)
