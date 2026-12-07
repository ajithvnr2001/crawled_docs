---
url: https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary/
title: Recraft Style \u2013 Infinite Style Library - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:02.445852+00:00
---

# Recraft Style – Infinite Style Library - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary/

Recraft

# Recraft Style – Infinite Style Library - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ermöglicht es Ihnen, einen Stil aus Recrafts Infinite Style Library mithilfe einer vorhandenen UUID auszuwählen.

Seite kopierenSeite kopieren

Dieser Node ermöglicht es Ihnen, einen Stil aus Recrafts Infinite Style Library mithilfe einer vorhandenen UUID auszuwählen. Er ruft die Stilinformationen anhand der bereitgestellten Stil-ID ab und gibt sie zur Verwendung in anderen Recraft-Nodes zurück.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`style_id`| UUID des Stils aus der Infinite Style Library.| STRING| Ja| Beliebige gültige UUID  
  
**Hinweis:** Die Eingabe `style_id` darf nicht leer sein. Wenn eine leere Zeichenkette bereitgestellt wird, löst der Node eine Ausnahme aus.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`recraft_style`| Das ausgewählte Stilobjekt aus Recrafts Infinite Style Library| STYLEV3  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftStyleV3InfiniteStyleLibrary/de.md)

* * *

**Source fingerprint (SHA-256):** `4554acaaba9e83373d6fb44ea5465175182efcf7c9220c2328c4749c2febd40f`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary)

[Recraft Style – Digitale Illustration](https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3DigitalIllustration)[Recraft Style – Logo-Raster](https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3LogoRaster)
