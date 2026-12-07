---
url: https://docs.comfy.org/de/built-in-nodes/LatentCrop/
title: latent zuschneiden - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:39.211332+00:00
---

# latent zuschneiden - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/LatentCrop/

Transform

# latent zuschneiden - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der LatentCrop-Node ist dafür ausgelegt, Zuschneideoperationen an latenten Repräsentationen von Bildern durchzuführen.

Seite kopierenSeite kopieren

Der LatentCrop-Node ist dafür ausgelegt, Zuschneideoperationen an latenten Repräsentationen von Bildern durchzuführen. Er ermöglicht die Angabe der Zuschneideabmessungen und -position, wodurch gezielte Änderungen des latenten Raums möglich sind.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`samples`| Der Parameter `samples` repräsentiert die latenten Repräsentationen, die zugeschnitten werden sollen. Er ist entscheidend für die Definition der Daten, auf denen die Zuschneideoperation ausgeführt wird.| `LATENT`  
`width`| Gibt die Breite des Zuschneidebereichs an. Sie beeinflusst direkt die Abmessungen der ausgegebenen latenten Repräsentation.| `INT`  
`height`| Gibt die Höhe des Zuschneidebereichs an und beeinflusst die Größe der resultierenden zugeschnittenen latenten Repräsentation.| `INT`  
`x`| Bestimmt die Anfangs-x-Koordinate des Zuschneidebereichs und beeinflusst die Position des Zuschnitts innerhalb der ursprünglichen latenten Repräsentation.| `INT`  
`y`| Bestimmt die Anfangs-y-Koordinate des Zuschneidebereichs und legt die Position des Zuschnitts innerhalb der ursprünglichen latenten Repräsentation fest.| `INT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`latent`| Die Ausgabe ist eine modifizierte latente Repräsentation, auf die der angegebene Zuschnitt angewendet wurde.| `LATENT`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/LatentCrop/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/LatentCrop.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/LatentCrop)

[EmptySD3LatentImage](https://docs.comfy.org/de/built-in-nodes/EmptySD3LatentImage)[latent spiegeln](https://docs.comfy.org/de/built-in-nodes/LatentFlip)
