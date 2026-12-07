---
url: https://docs.comfy.org/de/built-in-nodes/EmptyHunyuanLatentVideo/
title: Leeres Hunyuan Video 1.0 Latent - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:15.417156+00:00
---

# Leeres Hunyuan Video 1.0 Latent - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/EmptyHunyuanLatentVideo/

Hunyuan Video

# Leeres Hunyuan Video 1.0 Latent - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node EmptyHunyuanLatentVideo ähnelt dem Node EmptyLatentImage.

Seite kopierenSeite kopieren

Der Node `EmptyHunyuanLatentVideo` ähnelt dem Node `EmptyLatentImage`. Man kann ihn als leere Leinwand für die Videogenerierung betrachten, wobei Breite, Höhe und Länge die Eigenschaften der Leinwand definieren und die Batch-Größe die Anzahl der zu erstellenden Leinwände bestimmt. Dieser Node erstellt leere Leinwände, die für nachfolgende Videogenerierungsaufgaben bereit sind.

## Eingaben

Parameter| Beschreibung| Comfy-Typ  
---|---|---  
`width`| Videobreite, Standard 848, Minimum 16, Maximum `nodes.MAX_RESOLUTION`, Schrittweite 16.| `INT`  
`height`| Videohöhe, Standard 480, Minimum 16, Maximum `nodes.MAX_RESOLUTION`, Schrittweite 16.| `INT`  
`length`| Videolänge, Standard 25, Minimum 1, Maximum `nodes.MAX_RESOLUTION`, Schrittweite 4.| `INT`  
`batch_size`| Batch-Größe, Standard 1, Minimum 1, Maximum 4096.| `INT`  
  
## Ausgaben

Parameter| Beschreibung| Comfy-Typ  
---|---|---  
`samples`| Generierte latente Video-Samples, die Null-Tensoren enthalten und für Verarbeitungs- und Generierungsaufgaben bereit sind.| `LATENT`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyHunyuanLatentVideo/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/EmptyHunyuanLatentVideo.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/EmptyHunyuanLatentVideo)

[Leeres Hunyuan Bild-Latent](https://docs.comfy.org/de/built-in-nodes/EmptyHunyuanImageLatent)[Leeres Hunyuan Video 1.5 Latent](https://docs.comfy.org/de/built-in-nodes/EmptyHunyuanVideo15Latent)
