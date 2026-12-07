---
url: https://docs.comfy.org/de/built-in-nodes/EmptyMochiLatentVideo/
title: EmptyMochiLatentVideo - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:17.075497+00:00
---

# EmptyMochiLatentVideo - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/EmptyMochiLatentVideo/

Mochi

# EmptyMochiLatentVideo - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

EmptyMochiLatentVideo erzeugt einen leeren latenten Video-Tensor mit den von Ihnen angegebenen Abmessungen.

Seite kopierenSeite kopieren

EmptyMochiLatentVideo erzeugt einen leeren latenten Video-Tensor mit den von Ihnen angegebenen Abmessungen. Er generiert eine mit Nullen gefüllte latente Darstellung, die als Ausgangspunkt für Workflows zur Videogenerierung verwendet werden kann. Mit diesem Node können Sie Breite, Höhe, Länge und Batch-Größe des latenten Video-Tensors festlegen.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Breite`| Die Breite des latenten Videos in Pixeln (Standard: 848, Werte erhöhen sich in Schritten von 16)| INT| Ja| 16 bis MAX_RESOLUTION  
`Höhe`| Die Höhe des latenten Videos in Pixeln (Standard: 480, Werte erhöhen sich in Schritten von 16)| INT| Ja| 16 bis MAX_RESOLUTION  
`Länge`| Die Anzahl der Frames im latenten Video (Standard: 25, Werte erhöhen sich in Schritten von 6, beginnend bei 7)| INT| Ja| 7 bis MAX_RESOLUTION  
`batch_size`| Die Anzahl der latenten Videos, die in einem Batch erzeugt werden sollen (Standard: 1)| INT| Nein| 1 bis 4096  
  
**Hinweis:** Die tatsächlichen latenten Abmessungen werden als width/8 und height/8 berechnet, die zeitliche Dimension wird als `((length - 1) // 6) + 1` berechnet, und der Tensor hat 12 Kanäle. Da `length` in Schritten von 6 ab 7 fortschreitet, sind gültige Werte 7, 13, 19, 25 und so weiter.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`samples`| Ein leerer latenter Video-Tensor mit den angegebenen Abmessungen, der ausschließlich Nullen enthält| LATENT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyMochiLatentVideo/de.md)

* * *

**Source fingerprint (SHA-256):** `1774e1b54b429a946172ba9f609b433d99c0ca2ced2d9e0e3b0b85c82e5141b2`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/EmptyMochiLatentVideo.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/EmptyMochiLatentVideo)

[Leeres MiniMax Music3 Audio-Latent](https://docs.comfy.org/de/built-in-nodes/EmptyMiniMaxMusic3LatentAudio)[Leeres Qwen Image Layered Latent](https://docs.comfy.org/de/built-in-nodes/EmptyQwenImageLayeredLatentImage)
