---
url: https://docs.comfy.org/de/built-in-nodes/RecraftRemoveBackgroundNode/
title: Recraft Hintergrund entfernen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:02.084304+00:00
---

# Recraft Hintergrund entfernen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/RecraftRemoveBackgroundNode/

Recraft

# Recraft Hintergrund entfernen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node entfernt den Hintergrund aus Bildern mithilfe des Recraft-API-Dienstes.

Seite kopierenSeite kopieren

Dieser Node entfernt den Hintergrund aus Bildern mithilfe des Recraft-API-Dienstes. Er verarbeitet jedes Bild im Eingabe-Batch einzeln und gibt sowohl die verarbeiteten Bilder mit transparentem Hintergrund als auch entsprechende Alpha-Masken zurück, die die entfernten Hintergrundbereiche anzeigen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Das oder die Eingabebilder, die für die Hintergrundentfernung verarbeitet werden sollen. Jedes Bild im Batch wird einzeln verarbeitet.| IMAGE| Ja| -  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`image`| Verarbeitete Bilder mit transparentem Hintergrund (RGBA-Format)| IMAGE  
`mask`| Alpha-Kanal-Masken, die die entfernten Hintergrundbereiche anzeigen, im B,H,W-Format| MASK  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/RecraftRemoveBackgroundNode/de.md)

* * *

**Source fingerprint (SHA-256):** `702dfdf2751d5ca33f23e10c0968496887514a21da7a0c42e3636a0ed4e82311`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/RecraftRemoveBackgroundNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/RecraftRemoveBackgroundNode)

[Recraft V3 Bild zu Bild](https://docs.comfy.org/de/built-in-nodes/RecraftImageToImageNode)[Recraft Hintergrund ersetzen](https://docs.comfy.org/de/built-in-nodes/RecraftReplaceBackgroundNode)
