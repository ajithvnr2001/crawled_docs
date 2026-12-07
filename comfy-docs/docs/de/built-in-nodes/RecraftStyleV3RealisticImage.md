---
url: https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3RealisticImage/
title: Recraft Style \u2013 Realistisches Bild - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:02.307354+00:00
---

# Recraft Style – Realistisches Bild - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3RealisticImage/

Recraft

# Recraft Style – Realistisches Bild - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node erstellt eine Stilkonfiguration zur Generierung realistischer Bilder über die Recraft-API.

Seite kopierenSeite kopieren

Dieser Node erstellt eine Stilkonfiguration zur Generierung realistischer Bilder über die Recraft-API. Er wählt den Stil `realistic_image` aus und ermöglicht Ihnen, einen optionalen Substil auszuwählen, um das Erscheinungsbild der Ausgabe fein abzustimmen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Unterstil`| Der spezifische Substil, der auf den Stil `realistic_image` angewendet werden soll. Wenn auf “None” gesetzt, wird kein Substil angewendet.| STRING| Ja| Mehrere Optionen verfügbar (durch Recraft-API festgelegt)  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`recraft_style`| Ein Recraft-Stilkonfigurationsobjekt, das den Stil `realistic_image` und die Einstellungen des ausgewählten Substils enthält. Diese Ausgabe kann mit anderen Recraft-Nodes verbunden werden, die eine Stil-Eingabe akzeptieren.| STYLEV3  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftStyleV3RealisticImage/de.md)

* * *

**Source fingerprint (SHA-256):** `df3a09ae0956dd5807b7475248359085fdbe5abb5c40291e37db3ceabafef2ac`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RecraftStyleV3RealisticImage.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RecraftStyleV3RealisticImage)

[Recraft Style – Logo-Raster](https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3LogoRaster)[Recraft V3 Text zu Bild](https://docs.comfy.org/de/built-in-nodes/RecraftTextToImageNode)
