---
url: https://docs.comfy.org/de/built-in-nodes/Direct3DV3UpsampleStage/
title: Direct3D-V3-Upsample-Stufe - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:17.816045+00:00
---

# Direct3D-V3-Upsample-Stufe - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Direct3DV3UpsampleStage/

Direct3d V3

# Direct3D-V3-Upsample-Stufe - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Direct3D-V3 Upsample Stage richtet die nächste Stufe der Kaskade aus dem gesampelten Latent der vorherigen Stufe ein: Er dekodiert das Latent und

Seite kopierenSeite kopieren

Der Node Direct3D-V3 Upsample Stage richtet die nächste Stufe der Kaskade aus dem gesampelten Latent der vorherigen Stufe ein: Er dekodiert das Latent und voxelisiert das Mesh in der höheren Auflösung, wobei die Bildmerkmale der ersten Stufe wiederverwendet werden.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`positiv`| Die positive Konditionierung der vorherigen Stufe.| CONDITIONING| Ja| N/A  
`Samples`| Das gesampelte Latent der vorherigen Stufe.| LATENT| Ja| N/A  
`Auflösung`| SDF-Raster dieser Stufe; verwenden Sie das Modell mit derselben Auflösung (Standard: `"1024"`).| COMBO| Ja| `"1024"`  
`"1536"`  
  
**Hinweis:** Die positive Eingabe muss von einem Direct3D-V3 Conditioning-Node oder einer vorherigen Upsample Stage stammen, andernfalls löst der Node einen Fehler aus.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`positiv`| Positive Konditionierung für diese Stufe.| CONDITIONING  
`negativ`| Negative Konditionierung für diese Stufe.| CONDITIONING  
`LATENT`| Das für diese Stufe erzeugte Latent, zur Einspeisung in einen Sampler; das gesampelte Latent geht an die nächste Upsample Stage.| LATENT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Direct3DV3UpsampleStage/de.md)

* * *

**Source fingerprint (SHA-256):** `2cde6240d7960bac894d1783dffb9397108798f4e68ab4f79cd3fce62808dff7`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Direct3DV3UpsampleStage.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Direct3DV3UpsampleStage)

[Direct3D-V3-Conditioning](https://docs.comfy.org/de/built-in-nodes/Direct3DV3Conditioning)[Empty Ace Step 1.5 Latent Audio](https://docs.comfy.org/de/built-in-nodes/EmptyAceStep1.5LatentAudio)
