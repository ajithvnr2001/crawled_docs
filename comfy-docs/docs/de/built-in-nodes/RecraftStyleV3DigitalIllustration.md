---
url: https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3DigitalIllustration/
title: Recraft Style \u2013 Digitale Illustration - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:02.235214+00:00
---

# Recraft Style – Digitale Illustration - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3DigitalIllustration/

Recraft

# Recraft Style – Digitale Illustration - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node konfiguriert einen Stil für die Verwendung mit der Recraft API und wählt dabei speziell den Stil „digitalillustration“ aus.

Seite kopierenSeite kopieren

Dieser Node konfiguriert einen Stil für die Verwendung mit der Recraft API und wählt dabei speziell den Stil „digital_illustration“ aus. Er ermöglicht die Auswahl eines optionalen Substils, um die künstlerische Ausrichtung des generierten Bildes weiter zu verfeinern.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Unterstil`| Ein optionaler Substil, um einen bestimmten Typ digitaler Illustration festzulegen. Wenn nicht ausgewählt, wird der Basisstil „digital_illustration“ verwendet.| STRING| Nein| `"digital_illustration"`  
`"digital_illustration_anime"`  
`"digital_illustration_cartoon"`  
`"digital_illustration_comic"`  
`"digital_illustration_concept_art"`  
`"digital_illustration_fantasy"`  
`"digital_illustration_futuristic"`  
`"digital_illustration_graffiti"`  
`"digital_illustration_graphic_novel"`  
`"digital_illustration_hyperrealistic"`  
`"digital_illustration_ink"`  
`"digital_illustration_manga"`  
`"digital_illustration_minimalist"`  
`"digital_illustration_pixel_art"`  
`"digital_illustration_pop_art"`  
`"digital_illustration_retro"`  
`"digital_illustration_sci_fi"`  
`"digital_illustration_sticker"`  
`"digital_illustration_street_art"`  
`"digital_illustration_surreal"`  
`"digital_illustration_vector"`  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`recraft_style`| Ein konfiguriertes Stilobjekt, das den ausgewählten Stil „digital_illustration“ und den optionalen Substil enthält und bereit ist, an andere Recraft-API-Nodes übergeben zu werden.| STYLEV3  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftStyleV3DigitalIllustration/de.md)

* * *

**Source fingerprint (SHA-256):** `b6901d81bc11c3226d847ed61386b9bcf4ece90f6a95b6ad9888f102ef355594`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RecraftStyleV3DigitalIllustration.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RecraftStyleV3DigitalIllustration)

[Recraft Hintergrund ersetzen](https://docs.comfy.org/de/built-in-nodes/RecraftReplaceBackgroundNode)[Recraft Style – Infinite Style Library](https://docs.comfy.org/de/built-in-nodes/RecraftStyleV3InfiniteStyleLibrary)
