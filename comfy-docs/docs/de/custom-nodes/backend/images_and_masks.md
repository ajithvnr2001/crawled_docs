---
url: https://docs.comfy.org/de/custom-nodes/backend/images_and_masks/
title: Bilder, Latents und Masken - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-04T15:44:52.653463+00:00
---

# Bilder, Latents und Masken - ComfyUI

> Source: https://docs.comfy.org/de/custom-nodes/backend/images_and_masks/

## Auf dieser Seite

Nach oben

  * Bilder
    * Mit PIL.Image arbeiten
  * Masken
    * Masken aus dem Load Image-Node
    * Maskenformen verstehen
  * Latents



Python (Backend)

# Bilder, Latents und Masken

Seite kopierenSeite kopieren

Backend-Datenverarbeitung für Custom Nodes: PyTorch-Tensor-Formen, PIL-Konvertierung und Latents für Bilder und Masken in ComfyUI.

Seite kopierenSeite kopieren

Wenn Sie mit diesen Datentypen arbeiten, müssen Sie die Klasse `torch.Tensor` kennen. Die vollständige Dokumentation finden Sie [hier](https://pytorch.org/docs/stable/tensors.html), eine Einführung in die wichtigsten Konzepte für Comfy [hier](https://docs.comfy.org/de/custom-nodes/backend/tensors).

Wenn Ihr Node eine einzelne Ausgabe hat, die ein Tensor ist, denken Sie daran, `(image,)` und nicht `(image)` zurückzugeben.

Die meisten der folgenden Konzepte werden in den [Beispiel-Codeschnipseln](https://docs.comfy.org/de/custom-nodes/backend/snippets) veranschaulicht.

## Bilder

Ein IMAGE ist ein `torch.Tensor` mit der Form `[B,H,W,C]`, `C=3`. Wenn Sie Bilder speichern oder laden möchten, müssen Sie in das Format `PIL.Image` und zurück konvertieren. Siehe dazu die Codeschnipsel unten! Beachten Sie, dass einige `pytorch`-Operationen aus Gründen der Recheneffizienz `[B,C,H,W]` anbieten (oder erwarten), was als „channel first“ bekannt ist. Seien Sie einfach vorsichtig.

### Mit PIL.Image arbeiten

Wenn Sie Bilder laden und speichern möchten, verwenden Sie PIL:
    
    
    from PIL import Image, ImageOps
    

## Masken

Eine MASK ist ein `torch.Tensor` mit der Form `[B,H,W]`. In vielen Kontexten haben Masken binäre Werte (0 oder 1), die angeben, welche Pixel bestimmte Operationen durchlaufen sollen. In einigen Fällen werden Werte zwischen 0 und 1 verwendet, um das Ausmaß der Maskierung anzugeben (zum Beispiel um die Transparenz zu ändern, Filter anzupassen oder Ebenen zu kombinieren).

### Masken aus dem Load Image-Node

Der Node `LoadImage` verwendet den Alphakanal eines Bildes (das „A“ in „RGBA“), um MASKs zu erstellen. Die Werte des Alphakanals werden auf den Bereich [0,1] (torch.float32) normalisiert und anschließend invertiert. Der Node `LoadImage` erzeugt beim Laden eines Bildes immer eine MASK-Ausgabe. Viele Bilder (etwa JPEGs) haben keinen Alphakanal. In diesen Fällen erstellt `LoadImage` eine Standardmaske mit der Form `[1, 64, 64]`.

### Maskenformen verstehen

In Bibliotheken wie `numpy`, `PIL` und vielen anderen werden einkanalige Bilder (wie Masken) typischerweise als 2D-Arrays der Form `[H,W]` dargestellt. Das bedeutet, die Dimension `C` (Kanal) ist implizit, und daher haben Batches von MASKs im Gegensatz zu IMAGE-Typen nur drei Dimensionen: `[B, H, W]`. Es ist nicht ungewöhnlich, auf eine Maske zu stoßen, bei der die Dimension `B` implizit entfernt (squeezed) wurde, was einen Tensor `[H,W]` ergibt. Um eine MASK zu verwenden, müssen Sie oft die Formen angleichen, indem Sie per Unsqueeze eine Form `[B,H,W,C]` mit `C=1` erzeugen. Um die Dimension `C` zu unsqueezen, sollten Sie `unsqueeze(-1)` verwenden; um `B` zu unsqueezen, verwenden Sie `unsqueeze(0)`. Wenn Ihr Node eine MASK als Eingabe erhält, sollten Sie immer `len(mask.shape)` prüfen.

## Latents

Ein LATENT ist ein `dict`; das Latent-Sample wird über den Schlüssel `samples` referenziert und hat die Form `[B,C,H,W]` mit `C=4`.

LATENT ist channel first, IMAGE ist channel last

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/custom-nodes/backend/images_and_masks.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/custom-nodes/backend/images_and_masks)

[Datentypen](https://docs.comfy.org/de/custom-nodes/backend/datatypes)[Ausgeblendete & flexible Eingänge](https://docs.comfy.org/de/custom-nodes/backend/more_on_inputs)
