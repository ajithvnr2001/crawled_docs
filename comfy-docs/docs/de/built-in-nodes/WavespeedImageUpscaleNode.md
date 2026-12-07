---
url: https://docs.comfy.org/de/built-in-nodes/WavespeedImageUpscaleNode/
title: WaveSpeed-Bild-Upscaling - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:32.921775+00:00
---

# WaveSpeed-Bild-Upscaling - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/WavespeedImageUpscaleNode/

Wavespeed

# WaveSpeed-Bild-Upscaling - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der WaveSpeed Image Upscale-Node verwendet einen externen KI-Dienst, um die Auflösung und Qualität eines Bildes zu erhöhen.

Seite kopierenSeite kopieren

Der WaveSpeed Image Upscale-Node verwendet einen externen KI-Dienst, um die Auflösung und Qualität eines Bildes zu erhöhen. Er nimmt ein einzelnes Eingabefoto entgegen und skaliert es auf eine höhere Zielauflösung wie 2K, 4K oder 8K hoch, wodurch ein schärferes und detaillierteres Ergebnis entsteht.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Das für die Hochskalierung zu verwendende KI-Modell. „SeedVR2“ und „Ultimate“ bieten unterschiedliche Qualitäts- und Preisstufen.| STRING| Ja| `"SeedVR2"`  
`"Ultimate"`  
`image`| Das Eingabebild, das hochskaliert werden soll. Es ist genau ein Bild erforderlich.| IMAGE| Ja|   
`target_resolution`| Die gewünschte Ausgabeauflösung für das hochskalierte Bild.| STRING| Ja| `"2K"`  
`"4K"`  
`"8K"`  
  
**Hinweis:** Dieser Node erfordert genau ein Eingabebild. Die Angabe eines Bilderstapels führt zu einem Fehler.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`image`| Das hochskalierte Ausgabebild in hoher Auflösung.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/WavespeedImageUpscaleNode/de.md)

* * *

**Source fingerprint (SHA-256):** `1d715431efb690d30d9fc3b4769047a9d568b49c62eb318615e2748c780b8c20`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/WavespeedImageUpscaleNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/WavespeedImageUpscaleNode)

[Wan Text zu Bild](https://docs.comfy.org/de/built-in-nodes/WanTextToImageApi)[Bria Hintergrund gezielt entfernen](https://docs.comfy.org/de/built-in-nodes/BriaGuidedRemoveBackground)
