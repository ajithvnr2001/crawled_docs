---
url: https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3LogoRaster/
title: Recraft Style \u2013 Logo-Raster - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:02.541833+00:00
---

# Recraft Style – Logo-Raster - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3LogoRaster/

Recraft

# Recraft Style – Logo-Raster - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node wählt den Logo-Raster-Stil und einen spezifischen Unterstil für die Generierung von Logobildern aus.

Seite kopierenSeite kopieren

Dieser Node wählt den Logo-Raster-Stil und einen spezifischen Unterstil für die Generierung von Logobildern aus. Er ist auf die Erstellung von Logodesigns mit rasterbasierten visuellen Behandlungen spezialisiert. Der ausgewählte Stil wird als Recraft-Stileinstellung zurückgegeben, die an andere Recraft-Nodes übergeben werden kann.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Unterstil`| Der spezifische Logo-Raster-Unterstil, der für die Logogenerierung angewendet werden soll| COMBO| Ja| `"bold"`  
`"minimal"`  
`"vibrant"`  
`"handdrawn"`  
`"geometric"`  
`"vintage"`  
`"neon"`  
`"gradient"`  
`"flat"`  
`"outline"`  
`"mascot"`  
`"badge"`  
`"abstract"`  
`"retro"`  
`"modern"`  
`"playful"`  
`"luxury"`  
`"tech"`  
`"nature"`  
`"food"`  
`"sport"`  
`"fashion"`  
`"music"`  
`"travel"`  
`"education"`  
`"health"`  
`"finance"`  
`"realestate"`  
`"nonprofit"`  
  
Hinweis: Es muss immer ein Unterstil ausgewählt werden; es gibt keine Option „none“.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`recraft_style`| Die ausgewählte Recraft-Stilkonfiguration, einschließlich des Logo-Raster-Stils und des gewählten Unterstils| CUSTOM  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftStyleV3LogoRaster/de.md)

* * *

**Source fingerprint (SHA-256):** `59c3af980261d2b20b6d401980639c6bbc3a8b7c4e2370ca048ccb07535b10e7`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RecraftStyleV3LogoRaster.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RecraftStyleV3LogoRaster)

[Recraft Style – Infinite Style Library](https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary)[Recraft Style – Realistisches Bild](https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3RealisticImage)
