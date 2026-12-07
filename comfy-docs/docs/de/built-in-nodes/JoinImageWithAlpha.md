---
url: https://docs.comfy.org/de/built-in-nodes/JoinImageWithAlpha/
title: Bild mit Alpha zusammenf\u00fchren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:32.212914+00:00
---

# Bild mit Alpha zusammenführen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/JoinImageWithAlpha/

Compositing

# Bild mit Alpha zusammenführen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ist für Compositing-Operationen konzipiert

Seite kopierenSeite kopieren

Dieser Node ist für Compositing-Operationen konzipiert, insbesondere um ein Bild mit seiner zugehörigen Alpha-Maske zu einem einzelnen Ausgabebild zusammenzufügen. Er kombiniert visuellen Inhalt effektiv mit Transparenzinformationen, wodurch Bilder erstellt werden können, bei denen bestimmte Bereiche transparent oder halbtransparent sind.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Bild`| Der Hauptbildinhalt, der mit einer Alpha-Maske kombiniert werden soll. Er stellt das Bild ohne Transparenzinformationen dar.| `IMAGE`  
`Alpha`| Die Alpha-Maske, die die Transparenz des zugehörigen Bildes definiert. Sie wird verwendet, um zu bestimmen, welche Teile des Bildes transparent oder halbtransparent sein sollen.| `MASK`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`image`| Die Ausgabe ist ein einzelnes Bild, das das Eingabebild mit der Alpha-Maske kombiniert und Transparenzinformationen in den visuellen Inhalt integriert.| `IMAGE`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/JoinImageWithAlpha/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/JoinImageWithAlpha.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/JoinImageWithAlpha)

[Maskierte Bildkomposition](https://docs.comfy.org/de/built-in-nodes/ImageCompositeMasked)[Porter-Duff-Bildkomposition](https://docs.comfy.org/de/built-in-nodes/PorterDuffImageComposite)
