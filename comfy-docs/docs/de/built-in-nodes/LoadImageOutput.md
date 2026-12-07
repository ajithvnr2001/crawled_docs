---
url: https://docs.comfy.org/de/built-in-nodes/LoadImageOutput/
title: Bild laden (aus Ausgaben) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:41.527890+00:00
---

# Bild laden (aus Ausgaben) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LoadImageOutput/

Bild

# Bild laden (aus Ausgaben) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der LoadImageOutput-Node lädt Bilder aus dem Ausgabeordner.

Seite kopierenSeite kopieren

Der LoadImageOutput-Node lädt Bilder aus dem Ausgabeordner. Wenn Sie auf die Aktualisierungsschaltfläche klicken, wird die Liste der verfügbaren Bilder aktualisiert und automatisch das erste ausgewählt, was die Iteration durch Ihre generierten Bilder erleichtert.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Lädt ein Bild aus dem Ausgabeordner. Enthält eine Upload-Option und eine Aktualisierungsschaltfläche zum Aktualisieren der Bildliste. Wenn die Aktualisierungsschaltfläche angeklickt wird, aktualisiert der Node die Bildliste und wählt automatisch das erste Bild aus, was eine einfache Iteration ermöglicht.| COMBO| Ja| Mehrere Optionen verfügbar  
  
## Ausgaben

Ausgabenamen| Beschreibung| Datentyp  
---|---|---  
`image`| Das geladene Bild aus dem Ausgabeordner| IMAGE  
`mask`| Die dem geladenen Bild zugeordnete Maske| MASK  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LoadImageOutput/de.md)

* * *

**Source fingerprint (SHA-256):** `d1de0140765c9d5dd393715faa84dc5c3f0e49117391b8823a51b176bcb568d8`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LoadImageOutput.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LoadImageOutput)

[Bild laden (als mask)](https://docs.comfy.org/de/built-in-nodes/LoadImageMask)[LoadImageSetFromFolderNode](https://docs.comfy.org/de/built-in-nodes/LoadImageSetFromFolderNode)
