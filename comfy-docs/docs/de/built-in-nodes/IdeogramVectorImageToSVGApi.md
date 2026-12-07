---
url: https://docs.comfy.org/de/built-in-nodes/IdeogramVectorImageToSVGApi/
title: Ideogram Vector Bild zu SVG - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:28.756684+00:00
---

# Ideogram Vector Bild zu SVG - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/IdeogramVectorImageToSVGApi/

Image

# Ideogram Vector Bild zu SVG - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node konvertiert ein Bild mit Ideogram Vector in ein bearbeitbares SVG.

Seite kopierenSeite kopieren

Dieser Node konvertiert ein Bild mit Ideogram Vector in ein bearbeitbares SVG. Das Ergebnis ist Vektormarkup statt eines Rasterbildes, sodass die nachgezeichneten Formen in einem Vektoreditor bearbeitbar bleiben. Transparente Bereiche eines Bildes mit Alpha bleiben transparent.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Zu verwendendes Modell. Standard: `"ideogram-vector-1"`.| DYNAMIC_COMBO| Ja| `"ideogram-vector-1"`  
`image`| Das zu konvertierende Bild. Eine Batch-Eingabe wird Bild für Bild konvertiert und die resultierenden SVGs werden zusammen zurückgegeben.| IMAGE| Ja| -  
`mode`| `"simple"` zeichnet weniger, größere Formen nach; `"default"` behält feinere Details bei. Standard: `"default"`.| COMBO| Ja| `"simple"`  
`"default"`  
  
**Einschränkungen:**

  * Bilder, deren längste Seite mehr als 2048 Pixel beträgt, werden vor dem Hochladen herunterskaliert.



## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`SVG`| Das konvertierte Bild als bearbeitbares Vektormarkup.| SVG  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/IdeogramVectorImageToSVGApi/de.md)

* * *

**Source fingerprint (SHA-256):** `6553291e9d887b31485b9cbf8f6ced4186470eb47e8621ebb0f4e5df6542123e`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/IdeogramVectorImageToSVGApi.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/IdeogramVectorImageToSVGApi)

[Ideogram Vector SVG generieren](https://docs.comfy.org/de/built-in-nodes/IdeogramVectorGenerateApi)[MiniMax H3 Image](https://docs.comfy.org/de/built-in-nodes/MinimaxH3ImageNode)
