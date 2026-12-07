---
url: https://docs.comfy.org/de/built-in-nodes/ImageColorToMask/
title: Bildfarbe in Maske umwandeln - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:29.668712+00:00
---

# Bildfarbe in Maske umwandeln - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageColorToMask/

Mask

# Bildfarbe in Maske umwandeln - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ImageColorToMask ist darauf ausgelegt, eine angegebene Farbe in einem Bild in eine Maske umzuwandeln.

Seite kopierenSeite kopieren

Der Node `ImageColorToMask` ist darauf ausgelegt, eine angegebene Farbe in einem Bild in eine Maske umzuwandeln. Er verarbeitet ein Bild und eine Zielfarbe und erzeugt eine Maske, in der die angegebene Farbe hervorgehoben wird, was Vorgänge wie farbbasierte Segmentierung oder Objektisolierung erleichtert.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Bild`| Der Parameter `image` repräsentiert das zu verarbeitende Eingabebild. Er ist entscheidend, um die Bereiche des Bildes zu bestimmen, die der angegebenen Farbe entsprechen und in eine Maske umgewandelt werden sollen.| `IMAGE`  
`Farbe`| Der Parameter `color` gibt die Zielfarbe im Bild an, die in eine Maske umgewandelt werden soll. Er spielt eine entscheidende Rolle beim Identifizieren der spezifischen Farbbereiche, die in der resultierenden Maske hervorgehoben werden sollen.| `INT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`mask`| Die Ausgabe ist eine Maske, die die Bereiche des Eingabebildes hervorhebt, die der angegebenen Farbe entsprechen. Diese Maske kann für weitere Bildverarbeitungsaufgaben verwendet werden, wie Segmentierung oder Objektisolierung.| `MASK`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageColorToMask/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageColorToMask.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageColorToMask)

[Maske erweitern](https://docs.comfy.org/de/built-in-nodes/GrowMask)[Bild in Maske umwandeln](https://docs.comfy.org/de/built-in-nodes/ImageToMask)
