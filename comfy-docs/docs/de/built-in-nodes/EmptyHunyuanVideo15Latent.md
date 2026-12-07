---
url: https://docs.comfy.org/de/built-in-nodes/EmptyHunyuanVideo15Latent/
title: Leeres Hunyuan Video 1.5 Latent - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:15.487083+00:00
---

# Leeres Hunyuan Video 1.5 Latent - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/EmptyHunyuanVideo15Latent/

Hunyuan Video

# Leeres Hunyuan Video 1.5 Latent - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node erstellt einen leeren latenten Tensor, der speziell für die Verwendung mit dem HunyuanVideo 1.5-Modell formatiert ist.

Seite kopierenSeite kopieren

Dieser Node erstellt einen leeren latenten Tensor, der speziell für die Verwendung mit dem HunyuanVideo 1.5-Modell formatiert ist. Er erzeugt einen leeren Ausgangspunkt für die Videogenerierung, indem er einen Tensor aus Nullen mit der richtigen Kanalanzahl und den räumlichen Dimensionen für den latenten Raum des Modells zuweist.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`width`| Die Breite des Videobilds in Pixeln.| INT| Ja| -  
`height`| Die Höhe des Videobilds in Pixeln.| INT| Ja| -  
`length`| Die Anzahl der Frames in der Videosequenz.| INT| Ja| -  
`batch_size`| Die Anzahl der Videobeispiele, die in einem Batch generiert werden sollen (Standard: 1).| INT| Nein| -  
  
**Hinweis:** Die räumlichen Dimensionen des erzeugten latenten Tensors werden berechnet, indem die Eingaben `width` und `height` durch 16 geteilt werden (dieser Node verwendet einen räumlichen Skalierungsfaktor von 16 statt 8). Die zeitliche Dimension (Frames) wird als `((length - 1) // 4) + 1` berechnet. Diese Berechnungen verwenden die Ganzzahldivision, daher sollten `width` und `height` Vielfache von 16 sein, um Abschneidungen zu vermeiden.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`samples`| Ein leerer latenter Tensor mit Dimensionen, die für das HunyuanVideo 1.5-Modell geeignet sind. Der Tensor hat die Form `[batch_size, 32, ((length - 1) // 4) + 1, height // 16, width // 16]`. Die Ausgabe enthält außerdem einen `downscale_ratio_spacial`-Wert von 16.| LATENT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyHunyuanVideo15Latent/de.md)

* * *

**Source fingerprint (SHA-256):** `ce7ec75e8433c778d175a3e2ea260a4397aa5507428908b9a32f50fbe9e184c6`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/EmptyHunyuanVideo15Latent.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/EmptyHunyuanVideo15Latent)

[Leeres Hunyuan Video 1.0 Latent](https://docs.comfy.org/de/built-in-nodes/EmptyHunyuanLatentVideo)[Hunyuan Video 1.5 Latent-Upscale mit Modell](https://docs.comfy.org/de/built-in-nodes/HunyuanVideo15LatentUpscaleWithModel)
