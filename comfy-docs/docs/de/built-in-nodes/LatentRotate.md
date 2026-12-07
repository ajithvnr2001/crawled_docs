---
url: https://docs.comfy.org/de/built-in-nodes/LatentRotate/
title: latent drehen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:40.075185+00:00
---

# latent drehen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LatentRotate/

Transform

# latent drehen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der LatentRotate-Node dient dazu, latente Repräsentationen von Bildern um bestimmte Winkel zu drehen.

Seite kopierenSeite kopieren

Der LatentRotate-Node dient dazu, latente Repräsentationen von Bildern um bestimmte Winkel zu drehen. Er abstrahiert die Komplexität der Manipulation des latenten Raums, um Rotationseffekte zu erzielen, und ermöglicht es Anwendern, Bilder im latenten Raum eines generativen Modells auf einfache Weise zu transformieren.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`samples`| Der Parameter `samples` repräsentiert die latenten Repräsentationen der zu drehenden Bilder. Er ist entscheidend für die Bestimmung des Ausgangspunkts der Drehoperation.| `LATENT`  
`rotation`| Der Parameter `rotation` gibt den Winkel an, um den die latenten Bilder gedreht werden sollen. Er beeinflusst direkt die Ausrichtung der resultierenden Bilder.| COMBO[STRING]  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`latent`| Die Ausgabe ist eine modifizierte Version der latenten Eingaberepräsentationen, gedreht um den angegebenen Winkel.| `LATENT`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentRotate/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LatentRotate.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LatentRotate)

[latent spiegeln](https://docs.comfy.org/de/built-in-nodes/LatentFlip)[Leere Trellis2 Latent-Struktur](https://docs.comfy.org/de/built-in-nodes/EmptyTrellis2LatentStructure)
