---
url: https://docs.comfy.org/de/built-in-nodes/MergeImageLists/
title: Bildlisten zusammenf\u00fchren (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:46.932502+00:00
---

# Bildlisten zusammenführen (VERALTET) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/MergeImageLists/

Batch

# Bildlisten zusammenführen (VERALTET) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node „Merge Image Lists“ kombiniert mehrere separate Bildlisten zu einer einzigen, fortlaufenden Liste.

Seite kopierenSeite kopieren

Der Node „Merge Image Lists“ kombiniert mehrere separate Bildlisten zu einer einzigen, fortlaufenden Liste. Er nimmt alle Bilder aus jedem verbundenen Eingang und hängt sie in der Reihenfolge aneinander, in der sie empfangen werden. Dies ist nützlich, um Bilder aus verschiedenen Quellen für die weitere Verarbeitung zu organisieren oder zu stapeln. **Hinweis:** Dieser Node ist veraltet und wurde durch den Node „Create List“ ersetzt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`images`| Eine Liste von Bildern, die zusammengeführt werden sollen. Dieser Eingang kann mehrere Verbindungen annehmen, und jede verbundene Liste wird in die endgültige Ausgabe eingefügt.| IMAGE| Ja| -  
  
**Hinweis:** Dieser Node ist dafür ausgelegt, mehrere Eingaben zu empfangen. Sie können mehrere Bildlisten mit dem einzelnen `images`-Eingabe-Socket verbinden. Der Node verkettet automatisch alle Bilder aus allen verbundenen Listen zu einer Ausgabeliste.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`images`| Die einzelne, zusammengeführte Liste, die alle Bilder aus jeder verbundenen Eingabeliste enthält.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MergeImageLists/de.md)

* * *

**Source fingerprint (SHA-256):** `0c9e302b02694a6a23fc7776c872856b1a629df3efe914a3e591a89d5a28914a`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/MergeImageLists.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/MergeImageLists)

[Kachelliste zu Bild zusammenführen](https://docs.comfy.org/de/built-in-nodes/ImageMergeTileList)[Bilder neu bündeln](https://docs.comfy.org/de/built-in-nodes/RebatchImages)
