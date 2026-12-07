---
url: https://docs.comfy.org/de/built-in-nodes/ImageBatch/
title: Bilder stapeln (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:28.928318+00:00
---

# Bilder stapeln (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageBatch/

Bild

# Bilder stapeln (VERALTET) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ImageBatch ist darauf ausgelegt, zwei Bilder zu einem einzigen Batch zusammenzufassen.

Seite kopierenSeite kopieren

Der Node `ImageBatch` ist darauf ausgelegt, zwei Bilder zu einem einzigen Batch zusammenzufassen. Wenn die Abmessungen der Bilder nicht übereinstimmen, skaliert er das zweite Bild automatisch auf die Abmessungen des ersten Bildes, bevor er sie zusammenfügt.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Bild 1`| Das erste Bild, das in den Batch aufgenommen werden soll. Es dient als Referenz für die Abmessungen, an die das zweite Bild bei Bedarf angepasst wird.| `IMAGE`  
`Bild 2`| Das zweite Bild, das in den Batch aufgenommen werden soll. Es wird automatisch auf die Abmessungen des ersten Bildes skaliert, falls diese abweichen.| `IMAGE`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`image`| Der kombinierte Batch aus Bildern, wobei das zweite Bild bei Bedarf auf die Abmessungen des ersten Bildes skaliert wurde.| `IMAGE`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageBatch/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageBatch.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageBatch)

[Bildgröße abrufen](https://docs.comfy.org/de/built-in-nodes/GetImageSize)[Bilder vergleichen](https://docs.comfy.org/de/built-in-nodes/ImageCompare)
