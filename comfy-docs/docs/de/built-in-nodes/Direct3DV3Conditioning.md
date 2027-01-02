---
url: https://docs.comfy.org/de/built-in-nodes/Direct3DV3Conditioning/
title: Direct3D-V3-Conditioning - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:17.887851+00:00
---

# Direct3D-V3-Conditioning - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Direct3DV3Conditioning/

Direct3d V3

# Direct3D-V3-Conditioning - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Direct3D-V3 Conditioning-Node kodiert die Referenzbilder und voxelisiert das Mesh in die Sparse-Struktur der ersten Direct3D-V3-Stufe.

Seite kopierenSeite kopieren

Der Direct3D-V3 Conditioning-Node kodiert die Referenzbilder und voxelisiert das Mesh in die Sparse-Struktur der ersten Direct3D-V3-Stufe. Die Stufen sind 512, 1024 und 1536, jede mit ihrem eigenen Modell; die Kaskade kann bei jeder davon beginnen, und der Direct3D-V3 Upsample Stage-Node richtet die späteren ein.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`clip_vision`| DINOv3 ViT-H/16+-Vision-Modell, das zur Kodierung der Bilder verwendet wird.| CLIP_VISION| Ja| N/A  
`Auflösung`| SDF-Raster dieser Stufe; verwenden Sie das Modell mit derselben Auflösung. Die Bilder werden auch für die späteren Stufen kodiert (Standard: `"512"`).| COMBO| Ja| `"512"`  
`"1024"`  
`"1536"`  
`Mesh`| Das grobe Mesh in der Ausrichtung des Frontbilds.| MESH| Ja| N/A  
`front_image`| Das Frontbild, ausgerichtet am Mesh. Clay-Renderings oder Normal-Map-Bilder liefern die meisten Oberflächendetails; Details, die nur in einem Farbfoto gemalt sind, gehen größtenteils verloren.| IMAGE| Ja| N/A  
`front_mask`| Vordergrundmaske, z. B. aus Remove Background. Ohne eine solche ist das gesamte Bild das Motiv.| MASK| Nein| N/A  
`left_image`| Die linke Seite der Figur, direkt von der Seite gesehen und wie das Frontbild beleuchtet. Jeder Schritt sagt außerdem das Mesh aus jeder zusätzlichen Ansicht vorher und blendet es dort ein, wo die Oberfläche dieser Ansicht zugewandt ist.| IMAGE| Nein| N/A  
`left_mask`| Vordergrundmaske des linken Bildes.| MASK| Nein| N/A  
`back_image`| Die Rückseite der Figur, direkt von hinten gesehen und wie das Frontbild beleuchtet. Jeder Schritt sagt außerdem das Mesh aus jeder zusätzlichen Ansicht vorher und blendet es dort ein, wo die Oberfläche dieser Ansicht zugewandt ist.| IMAGE| Nein| N/A  
`back_mask`| Vordergrundmaske des Rückseitenbilds.| MASK| Nein| N/A  
`right_image`| Die rechte Seite der Figur, direkt von der Seite gesehen und wie das Frontbild beleuchtet. Jeder Schritt sagt außerdem das Mesh aus jeder zusätzlichen Ansicht vorher und blendet es dort ein, wo die Oberfläche dieser Ansicht zugewandt ist.| IMAGE| Nein| N/A  
`right_mask`| Vordergrundmaske des rechten Bildes.| MASK| Nein| N/A  
`top_image`| Die Oberseite der Figur, direkt von oben gesehen, wobei die Rückseite oben im Bild liegt, und wie das Frontbild beleuchtet. Jeder Schritt sagt außerdem das Mesh aus jeder zusätzlichen Ansicht vorher und blendet es dort ein, wo die Oberfläche dieser Ansicht zugewandt ist.| IMAGE| Nein| N/A  
`top_mask`| Vordergrundmaske des oberen Bildes.| MASK| Nein| N/A  
`bottom_image`| Die Unterseite der Figur, direkt von unten gesehen, wobei die Rückseite oben im Bild liegt, und wie das Frontbild beleuchtet. Jeder Schritt sagt außerdem das Mesh aus jeder zusätzlichen Ansicht vorher und blendet es dort ein, wo die Oberfläche dieser Ansicht zugewandt ist.| IMAGE| Nein| N/A  
`bottom_mask`| Vordergrundmaske des unteren Bildes.| MASK| Nein| N/A  
  
**Hinweis:** Die Eingaben für zusätzliche Ansichten (links, hinten, rechts, oben, unten) sind optional und als erweitert gekennzeichnet. Die Maskeneingaben werden auf die Bildgröße interpoliert, wenn sie abweichen. Verwenden Sie das Modell, dessen Auflösung zur ausgewählten Stufe passt.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`positiv`| Positive Konditionierung mit den kodierten Bildern und der voxelisierten Sparse-Struktur dieser Stufe.| CONDITIONING  
`negativ`| Negative Konditionierung für diese Stufe.| CONDITIONING  
`LATENT`| Das für diese Stufe erzeugte Latent, zur Einspeisung in einen Sampler; das gesampelte Latent geht an den Upsample Stage-Node.| LATENT  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Direct3DV3Conditioning/de.md)

* * *

**Source fingerprint (SHA-256):** `e3bf8f397b3581fbe08ce02e695516605fded4bf5d5698ff2362e0cff51b43ce`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Direct3DV3Conditioning.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Direct3DV3Conditioning)

[ACE Music Flash Musik generieren](https://docs.comfy.org/de/built-in-nodes/TextEncodeAceMusicFlash)[Direct3D-V3-Upsample-Stufe](https://docs.comfy.org/de/built-in-nodes/Direct3DV3UpsampleStage)
