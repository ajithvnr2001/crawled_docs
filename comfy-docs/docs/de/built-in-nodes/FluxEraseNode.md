---
url: https://docs.comfy.org/de/built-in-nodes/FluxEraseNode/
title: Flux Bild l\u00f6schen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:18.930930+00:00
---

# Flux Bild löschen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/FluxEraseNode/

BFL

# Flux Bild löschen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Entfernt das maskierte Objekt aus einem Bild und rekonstruiert den Hintergrund.

Seite kopierenSeite kopieren

Entfernt das maskierte Objekt aus einem Bild und rekonstruiert den Hintergrund. Malen Sie die Maske über den Bereich, den Sie entfernen möchten, und der Node füllt den Bereich mit plausiblen Hintergrundinhalten.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Das zu verarbeitende Eingabebild| IMAGE| Ja| -  
`Maske`| Weiße Bereiche werden entfernt; schwarze Bereiche bleiben erhalten| MASK| Ja| -  
`dilate_pixels`| Erweitert die Maskengrenzen, um eine saubere Abdeckung der Objektkanten sicherzustellen (Standard: 10)| INT| Ja| 0 bis 25  
`Seed`| Der Zufallsseed, der zum Erzeugen des Rauschens verwendet wird (Standard: 0)| INT| Nein| 0 bis 2147483647  
  
**Hinweis:** Das Eingabebild muss in beiden Dimensionen mindestens 256x256 Pixel groß sein. Die Maske wird automatisch an die Bildabmessungen angepasst, und der Alphakanal des Bildes wird vor der Verarbeitung entfernt.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`IMAGE`| Das resultierende Bild, bei dem das maskierte Objekt entfernt und der Hintergrund rekonstruiert wurde| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FluxEraseNode/de.md)

* * *

**Source fingerprint (SHA-256):** `124be59b9829aa9f865d7ec76cd68f7978e2010cd3a84f25742a1c17f2d70b76`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/FluxEraseNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/FluxEraseNode)

[FLUX 3 Image](https://docs.comfy.org/de/built-in-nodes/Flux3ImageNode)[Flux.1 Bild erweitern](https://docs.comfy.org/de/built-in-nodes/FluxProExpandNode)
