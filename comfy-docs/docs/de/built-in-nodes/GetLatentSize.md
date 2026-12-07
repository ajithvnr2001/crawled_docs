---
url: https://docs.comfy.org/de/built-in-nodes/GetLatentSize/
title: Bild-/Video-Latentgr\u00f6\u00dfe abrufen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:23.342030+00:00
---

# Bild-/Video-Latentgröße abrufen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/GetLatentSize/

Latent

# Bild-/Video-Latentgröße abrufen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Liest ein Bild- oder Video-Latent und gibt dessen Breite, Höhe, Frame-Anzahl und Batch-Größe zurück, sodass die Geometrie wiederverwendet werden kann

Seite kopierenSeite kopieren

Liest ein Bild- oder Video-Latent und gibt dessen Breite, Höhe, Frame-Anzahl und Batch-Größe zurück, sodass die Geometrie wiederverwendet werden kann, ohne das Latent zu dekodieren. Verwenden Sie ihn, um Rauschmasken zu dimensionieren, Auflösungen auszurichten oder Überlappungen beim Kacheln eines Samplers zu ermitteln. Die gemessenen Werte werden außerdem direkt am Node angezeigt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`latent`| Das zu untersuchende Bild- oder Video-Latent. Enthält das Latent mehrere Streams, wird der erste gemessen.| LATENT| Ja| -  
  
## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`width`| Die Breite des Latents, in Latent-Zellen statt in Pixeln.| INT  
`height`| Die Höhe des Latents, in Latent-Zellen statt in Pixeln.| INT  
`frames`| Die Anzahl der Frames im Latent. Bild-Latents haben einen einzelnen Frame.| INT  
`batch_size`| Die Anzahl der Latents im Batch.| INT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GetLatentSize/de.md)

* * *

**Source fingerprint (SHA-256):** `f75b3347cb1853b035b0bb283d5487ab1532d561d66d3cae3c67f54bf693d31a`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/GetLatentSize.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/GetLatentSize)

[Webcam-Aufnahme](https://docs.comfy.org/de/built-in-nodes/WebcamCapture)[VSR-Dekodierung](https://docs.comfy.org/de/built-in-nodes/VSRDecode)
