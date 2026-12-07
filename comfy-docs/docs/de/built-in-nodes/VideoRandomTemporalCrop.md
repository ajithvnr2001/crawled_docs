---
url: https://docs.comfy.org/de/built-in-nodes/VideoRandomTemporalCrop/
title: Video zuschneiden (zeitlich zuf\u00e4llig) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:26.828417+00:00
---

# Video zuschneiden (zeitlich zufällig) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/VideoRandomTemporalCrop/

Transform

# Video zuschneiden (zeitlich zufällig) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Schneidet auf zufällige Weise einen fortlaufenden Bereich von Frames aus einem Eingabevideo heraus.

Seite kopierenSeite kopieren

Schneidet auf zufällige Weise einen fortlaufenden Bereich von Frames aus einem Eingabevideo heraus. Die Anzahl der beizubehaltenden Frames wird durch den Parameter `length` festgelegt, und die Startposition wird mithilfe des Parameters `seed` zufällig gewählt. Der Node arbeitet lazy, was bedeutet, dass das gesamte Video nicht verarbeitet wird, bis die Ausgabe nachgelagert verwendet wird.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`video`| Eingabevideo.| VIDEO| Ja| –  
`Länge`| Anzahl der beizubehaltenden Frames. Wenn `length` größer als die Gesamtzahl der Frames im Video ist, wird das gesamte Video beibehalten. (Standard: 16)| INT| Ja| Min. 1, Max. 99999  
`Seed`| Zufälliger Seed. (Standard: 0)| INT| Ja| Min. 0, Max. 0xFFFFFFFFFFFFFFFF  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`video`| Zugeschnittenes Video (lazy).| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VideoRandomTemporalCrop/de.md)

* * *

**Source fingerprint (SHA-256):** `8249feb5ac3607fcabf3de0ec4d2eb90ab4aa46c18613040c341b825c9db1b1e`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/VideoRandomTemporalCrop.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/VideoRandomTemporalCrop)

[LTXV-Vorverarbeitung](https://docs.comfy.org/de/built-in-nodes/LTXVPreprocess)[Video zuschneiden (temporal)](https://docs.comfy.org/de/built-in-nodes/VideoTemporalCrop)
