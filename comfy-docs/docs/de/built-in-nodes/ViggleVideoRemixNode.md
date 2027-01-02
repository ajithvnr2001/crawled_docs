---
url: https://docs.comfy.org/de/built-in-nodes/ViggleVideoRemixNode/
title: Viggle Video Remix - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:19.036882+00:00
---

# Viggle Video Remix - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ViggleVideoRemixNode/

Viggle

# Viggle Video Remix - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Viggle Video Remix-Node ersetzt die Hauptperson in einem Video durch eine Figur aus einem Bild und behält dabei die Bewegung des Videos bei

Seite kopierenSeite kopieren

Der Viggle Video Remix-Node ersetzt die Hauptperson in einem Video durch eine Figur aus einem Bild und behält dabei die Bewegung des Videos bei, mithilfe der Viggle API. Die Kosten skalieren mit der Ausgabedauer.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Die Figur, die die Hauptperson im Video ersetzt. Ein Bild.| IMAGE| Ja| N/A  
`Video`| Die Bewegungsquelle. Nur die Hauptperson (vorne, mittig) wird ersetzt; alle anderen bleiben erhalten. 0.5–90 s, bis zu 100 MB.| VIDEO| Ja| 0.5 bis 90 Sekunden  
`Modell`| V4 behält die Proportionen und Details der Figur bei; V3 verschlankt die Figur in Richtung menschlicher Proportionen (Standard: `"V4"`).| COMBO| Ja| `"V3"`  
`"V4"`  
`Hintergrund`| `original` behält die Szene des Videos bei; `solid` malt eine einfarbige Fläche hinter die Figur.| DYNAMIC_COMBO| Ja| `"original"`  
`"solid"`  
`Seed`| Der Seed steuert, ob der Node erneut ausgeführt werden soll; die Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 42).| INT| Ja| 0 bis 2147483647  
  
### Solid-Eingaben

Wird angezeigt, wenn `background` auf `"solid"` gesetzt ist.

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`color`| Einfarbige Hintergrundfarbe, die hinter die Figur gemalt wird (Standard: `"#00b140"`).| COLOR| Ja| N/A  
  
**Hinweis:** Die Bildeingabe muss genau ein Bild enthalten; ein Batch wird abgelehnt. Das Video wird vor dem Upload in MP4 (H.264) umgewandelt, ungerade Abmessungen werden auf gerade Werte zugeschnitten, und ein Video über 100 MB wird abgelehnt.

## Ausgaben

Ausgabenamen| Beschreibung| Datentyp  
---|---|---  
`VIDEO`| Das remixte Video.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViggleVideoRemixNode/de.md)

* * *

**Source fingerprint (SHA-256):** `bf9b471baf486aca8ce5197470bd36af44eb0f8086b3ee98760fa99655d248b4`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ViggleVideoRemixNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ViggleVideoRemixNode)

[Meta Muse Video Extend](https://docs.comfy.org/de/built-in-nodes/MetaMuseVideoExtendApi)[Viggle Video Remix (Transparent)](https://docs.comfy.org/de/built-in-nodes/ViggleVideoRemixTransparentNode)
