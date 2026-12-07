---
url: https://docs.comfy.org/de/built-in-nodes/ImageBlur/
title: Bild weichzeichnen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:29.386139+00:00
---

# Bild weichzeichnen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageBlur/

Filters

# Bild weichzeichnen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ImageBlur wendet einen Gaußschen Weichzeichner auf ein Bild an, wodurch Kanten weicher werden und Details sowie Rauschen reduziert werden.

Seite kopierenSeite kopieren

Der Node `ImageBlur` wendet einen Gaußschen Weichzeichner auf ein Bild an, wodurch Kanten weicher werden und Details sowie Rauschen reduziert werden. Er bietet über Parameter Kontrolle über Intensität und Ausbreitung der Weichzeichnung.

## Eingaben

Feld| Beschreibung| Datentyp  
---|---|---  
`Bild`| Das Eingabebild, das weichgezeichnet werden soll. Dies ist das primäre Ziel für den Weichzeichnungseffekt.| `IMAGE`  
`Weichzeichnungsradius`| Bestimmt den Radius des Weichzeichnungseffekts. Ein größerer Radius führt zu einer stärkeren Weichzeichnung.| `INT`  
`Sigma`| Steuert die Ausbreitung der Weichzeichnung. Ein höherer Sigma-Wert bedeutet, dass die Weichzeichnung einen größeren Bereich um jeden Pixel herum beeinflusst.| `FLOAT`  
  
## Ausgaben

Feld| Beschreibung| Datentyp  
---|---|---  
`image`| Die Ausgabe ist die weichgezeichnete Version des Eingabebildes, wobei der Grad der Weichzeichnung durch die Eingabeparameter bestimmt wird.| `IMAGE`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageBlur/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageBlur.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageBlur)

[Bilder überblenden](https://docs.comfy.org/de/built-in-nodes/ImageBlend)[Bild quantisieren](https://docs.comfy.org/de/built-in-nodes/ImageQuantize)
