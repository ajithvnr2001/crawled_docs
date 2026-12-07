---
url: https://docs.comfy.org/de/built-in-nodes/Trellis2UpsampleStage/
title: Trellis2-Upsample-Stufe - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:19.733182+00:00
---

# Trellis2-Upsample-Stufe - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Trellis2UpsampleStage/

Trellis

# Trellis2-Upsample-Stufe - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node skaliert ein Shape-Latent mit 512-Auflösung in hochauflösende Sparse-Koordinaten hoch und bereitet den zweiten Sampling-Durchlauf der Shape-Stufe

Seite kopierenSeite kopieren

Dieser Node skaliert ein Shape-Latent mit 512-Auflösung in hochauflösende Sparse-Koordinaten hoch und bereitet den zweiten Sampling-Durchlauf der Shape-Stufe bei der Zielauflösung vor. Er hängt Metadaten pro Stufe an das Conditioning an, damit das Modell sie während der Generierung nutzen kann.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`positiv`| Das positive Conditioning, an das die Shape-Metadaten der Upsampling-Stufe angehängt werden.| CONDITIONING| Ja|   
`negativ`| Das negative Conditioning, an das die Shape-Metadaten der Upsampling-Stufe angehängt werden.| CONDITIONING| Ja|   
`shape_latent`| Das Shape-Latent mit 512-Auflösung aus dem ersten KSampler der Shape-Stufe.| LATENT| Ja|   
`vae`| Der Trellis2-VAE, der verwendet wird, um das Shape-Latent in hochauflösende Sparse-Koordinaten zu dekodieren.| VAE| Ja|   
`target_resolution`| Voxel-Auflösung der hochskalierten Shape. Höher = mehr Details, mehr VRAM. Standard: 1024.| INT| Ja| 1024 - 2048 (Schritt: 128)  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`positive`| Positives Conditioning mit angehängten Shape-Metadaten der Upsampling-Stufe.| CONDITIONING  
`negative`| Negatives Conditioning mit angehängten Shape-Metadaten der Upsampling-Stufe.| CONDITIONING  
`latent`| Mit Nullen gefülltes Latent, das für den zweiten Sampling-Durchlauf der Shape-Stufe bei der Zielauflösung vorbereitet wurde und die hochskalierten Koordinaten, Koordinatenanzahlen pro Sample sowie Metadaten zur Koordinatenauflösung enthält.| LATENT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Trellis2UpsampleStage/de.md)

* * *

**Source fingerprint (SHA-256):** `0582579bfab487718d69789de508a5ec243d98a0e06ad7165c406154a64677d6`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Trellis2UpsampleStage.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Trellis2UpsampleStage)

[Trellis2-Texturphase](https://docs.comfy.org/de/built-in-nodes/Trellis2TextureStage)[TripoSplat-Konditionierung](https://docs.comfy.org/de/built-in-nodes/TripoSplatConditioning)
