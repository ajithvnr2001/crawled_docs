---
url: https://docs.comfy.org/de/built-in-nodes/InvertMask/
title: Maske invertieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:32.279068+00:00
---

# Maske invertieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/InvertMask/

Mask

# Maske invertieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der InvertMask-Node dient dazu, die Werte einer gegebenen Maske zu invertieren, wodurch maskierte und nicht maskierte Bereiche effektiv vertauscht werden.

Seite kopierenSeite kopieren

Der InvertMask-Node dient dazu, die Werte einer gegebenen Maske zu invertieren, wodurch maskierte und nicht maskierte Bereiche effektiv vertauscht werden. Dieser Vorgang ist grundlegend für Bildverarbeitungsaufgaben, bei denen der Fokus des Interesses zwischen Vordergrund und Hintergrund gewechselt werden muss.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Maske`| Der Parameter `mask` stellt die Eingabemaske dar, die invertiert werden soll. Er ist entscheidend dafür, die Bereiche zu bestimmen, die beim Inversionsprozess vertauscht werden.| MASK  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`mask`| Die Ausgabe ist eine invertierte Version der Eingabemaske, wobei zuvor maskierte Bereiche unmaskiert werden und umgekehrt.| MASK  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/InvertMask/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/InvertMask.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/InvertMask)

[Bild in Maske umwandeln](https://docs.comfy.org/de/built-in-nodes/ImageToMask)[Masken kombinieren](https://docs.comfy.org/de/built-in-nodes/MaskComposite)
