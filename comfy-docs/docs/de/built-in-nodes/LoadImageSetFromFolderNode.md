---
url: https://docs.comfy.org/de/built-in-nodes/LoadImageSetFromFolderNode/
title: LoadImageSetFromFolderNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:41.459940+00:00
---

# LoadImageSetFromFolderNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LoadImageSetFromFolderNode/

Bild

# LoadImageSetFromFolderNode - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der LoadImageSetFromFolderNode lädt mehrere Bilder aus einem angegebenen Ordnerverzeichnis für Trainingszwecke.

Seite kopierenSeite kopieren

Der LoadImageSetFromFolderNode lädt mehrere Bilder aus einem angegebenen Ordnerverzeichnis für Trainingszwecke. Er erkennt automatisch gängige Bildformate und kann die Bilder optional mit verschiedenen Methoden skalieren, bevor er sie als Batch zurückgibt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`folder`| Der Ordner, aus dem Bilder geladen werden.| STRING| Ja| Mehrere Optionen verfügbar  
`resize_method`| Die Methode zum Ändern der Bildgröße (Standard: “None”).| STRING| Nein| ”None"  
"Stretch"  
"Crop"  
"Pad”  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`IMAGE`| Der Batch der geladenen Bilder als einzelner Tensor.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadImageSetFromFolderNode/de.md)

* * *

**Source fingerprint (SHA-256):** `46fcfbf6a2ad95e707e32e54ed7b4c06bfd1cc290df122042187689f41bed828`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LoadImageSetFromFolderNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LoadImageSetFromFolderNode)

[Bild laden (aus Ausgaben)](https://docs.comfy.org/de/built-in-nodes/LoadImageOutput)[LoadImageSetNode](https://docs.comfy.org/de/built-in-nodes/LoadImageSetNode)
