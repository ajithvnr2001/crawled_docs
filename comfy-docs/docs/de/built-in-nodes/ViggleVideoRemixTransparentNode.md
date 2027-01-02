---
url: https://docs.comfy.org/de/built-in-nodes/ViggleVideoRemixTransparentNode/
title: Viggle Video Remix (Transparent) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:19.145488+00:00
---

# Viggle Video Remix (Transparent) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ViggleVideoRemixTransparentNode/

Viggle

# Viggle Video Remix (Transparent) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Viggle Video Remix (Transparent) ersetzt die Hauptperson in einem Video durch eine Figur aus einem Bild mithilfe von Viggle und gibt die Frames sowie

Seite kopierenSeite kopieren

Der Node Viggle Video Remix (Transparent) ersetzt die Hauptperson in einem Video durch eine Figur aus einem Bild mithilfe von Viggle und gibt die Frames sowie eine Maske der Figur zurück. Verwenden Sie Join Image with Alpha und Save WEBM, um ein transparentes Video zu schreiben: Wählen Sie den VP9-Codec (AV1 verwirft den Alpha-Kanal) und setzen Sie fps auf 25 (Standard ist 24). Die Kosten skalieren mit der Ausgabedauer.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Die Figur, die die Hauptperson im Video ersetzt. Ein Bild.| IMAGE| Ja| N/A  
`Video`| Die Bewegungsquelle. Nur die Hauptperson (vorne, mittig) wird ersetzt; andere bleiben erhalten. 0.5–60 s, bis zu 100 MB.| VIDEO| Ja| 0.5 bis 60 Sekunden  
`Modell`| V4 behält die Proportionen und Details der Figur bei; V3 verschlankt die Figur hin zu menschlichen Proportionen (Standard: `"V4"`).| COMBO| Ja| `"V3"`  
`"V4"`  
`Seed`| Der Seed steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 42).| INT| Ja| 0 bis 2147483647  
  
**Hinweis:** Die Bildeingabe muss genau ein Bild enthalten; ein Batch wird abgelehnt. Das Video wird vor dem Upload in MP4 (H.264) konvertiert, ungerade Abmessungen werden auf gerade Werte zugeschnitten und ein Video mit mehr als 100 MB wird abgelehnt.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`Bilder`| Frames mit 25 fps. Setzen Sie fps in Save WEBM auf 25; standardmäßig ist es 24.| IMAGE  
`Maske`| 1, wo der Hintergrund ist. Verwenden Sie Join Image with Alpha und Save WEBM (nur VP9-Codec) für ein transparentes Video; fügen Sie Invert Mask vor Image Composite Masked hinzu.| MASK  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViggleVideoRemixTransparentNode/de.md)

* * *

**Source fingerprint (SHA-256):** `cb2985704f258f2f755abc152d230da166720a155ea2d8e85704b5da55190b05`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ViggleVideoRemixTransparentNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ViggleVideoRemixTransparentNode)

[Viggle Video Remix](https://docs.comfy.org/de/built-in-nodes/ViggleVideoRemixNode)[Textpräfix hinzufügen (VERALTET)](https://docs.comfy.org/de/built-in-nodes/AddTextPrefix)
