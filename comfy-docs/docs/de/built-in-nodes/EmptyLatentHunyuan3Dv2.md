---
url: https://docs.comfy.org/de/built-in-nodes/EmptyLatentHunyuan3Dv2/
title: Leeres Hunyuan 3D v2 Latent - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:17.228475+00:00
---

# Leeres Hunyuan 3D v2 Latent - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/EmptyLatentHunyuan3Dv2/

Hunyuan 3d

# Leeres Hunyuan 3D v2 Latent - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node erstellt einen Batch leerer (ausschließlich aus Nullen bestehender) Latent-Samples, die für Hunyuan3Dv2-3D-Generierungsmodelle formatiert sind.

Seite kopierenSeite kopieren

Dieser Node erstellt einen Batch leerer (ausschließlich aus Nullen bestehender) Latent-Samples, die für Hunyuan3Dv2-3D-Generierungsmodelle formatiert sind. Er erzeugt den korrekt geformten Latent-Tensor, der als Ausgangspunkt für 3D-Generierungsworkflows dient, wobei das Latent mit dem Typ „hunyuan3dv2“ gekennzeichnet ist.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`resolution`| Die Auflösungsdimension des zu erzeugenden latenten Raums (Standard: 3072)| INT| Ja| 1 - 8192  
`batch_size`| Die Anzahl der latenten Bilder im Batch (Standard: 1)| INT| Ja| 1 - 4096  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`LATENT`| Ein leerer Latent-Tensor der Form [batch_size, 64, resolution], der mit Nullen gefüllte Samples enthält und mit dem Typ „hunyuan3dv2“ gekennzeichnet ist| LATENT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyLatentHunyuan3Dv2/de.md)

* * *

**Source fingerprint (SHA-256):** `e9061301341ab84290cd2b16d5307636310a0772562cf485e3444876e4786ddd`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/EmptyLatentHunyuan3Dv2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/EmptyLatentHunyuan3Dv2)

[Leeres HiDream-O1-Latent-Bild](https://docs.comfy.org/de/built-in-nodes/EmptyHiDreamO1LatentImage)[Hunyuan 3D VAE-Dekodierung](https://docs.comfy.org/de/built-in-nodes/VAEDecodeHunyuan3D)
