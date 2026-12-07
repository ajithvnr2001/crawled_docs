---
url: https://docs.comfy.org/de/built-in-nodes/ShuffleDataset/
title: Bilderliste mischen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:12.866060+00:00
---

# Bilderliste mischen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ShuffleDataset/

Batch

# Bilderliste mischen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Shuffle Dataset nimmt eine Liste von Bildern entgegen und ändert deren Reihenfolge zufällig.

Seite kopierenSeite kopieren

Der Node Shuffle Dataset nimmt eine Liste von Bildern entgegen und ändert deren Reihenfolge zufällig. Er verwendet einen Seed-Wert, um die Zufälligkeit zu steuern, wodurch sichergestellt wird, dass dieselbe Shuffle-Reihenfolge reproduziert werden kann. Dies ist nützlich, um die Reihenfolge der Bilder in einem Dataset vor der Verarbeitung zu randomisieren.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bilder`| Die Liste der Bilder, die gemischt werden sollen.| IMAGE| Ja| -  
`Seed`| Zufälliger Seed. (Standard: 0)| INT| Nein| 0 bis 18446744073709551615  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`images`| Dieselbe Liste von Bildern, aber in einer neuen, zufällig gemischten Reihenfolge.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ShuffleDataset/de.md)

* * *

**Source fingerprint (SHA-256):** `6cde5dcf15817ab98f35f7b2e40fe79a5451c86dba93c0e3cd2622d1cec76c36`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ShuffleDataset.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ShuffleDataset)

[Bild-Batch wiederholen](https://docs.comfy.org/de/built-in-nodes/RepeatImageBatch)[Bild-Text-Paare mischen](https://docs.comfy.org/de/built-in-nodes/ShuffleImageTextDataset)
