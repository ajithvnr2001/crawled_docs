---
url: https://docs.comfy.org/de/built-in-nodes/Krea2StyleReferenceNode/
title: Krea 2 Stilreferenz - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:35.844417+00:00
---

# Krea 2 Stilreferenz - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Krea2StyleReferenceNode/

Krea

# Krea 2 Stilreferenz - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Krea 2 Style Reference ermöglicht es Ihnen, ein Referenzbild hinzuzufügen, um den Stil einer Krea 2-Bildgenerierung zu beeinflussen.

Seite kopierenSeite kopieren

Der Node Krea 2 Style Reference ermöglicht es Ihnen, ein Referenzbild hinzuzufügen, um den Stil einer Krea 2-Bildgenerierung zu beeinflussen. Sie können mehrere Stilreferenzen miteinander verketten (bis zu insgesamt 10) und das kombinierte Ergebnis in einen Krea 2 Image-Node einspeisen. Jedes von Ihnen bereitgestellte Bild wird in den ComfyAPI-Speicher hochgeladen und als URL übergeben.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Referenzbild, dessen Stil die Generierung beeinflusst.| IMAGE| Ja| -  
`strength`| Referenzstärke (Standard: 1.0).| FLOAT| Ja| 0.0 bis 1.0 (Schritt: 0.05)  
`style_reference`| Optionale eingehende Kette von Stilreferenzen; dieser Node hängt eine weitere an.| STYLE_REF| Nein| -  
  
**Hinweis zu Einschränkungen:** Sie können insgesamt maximal 10 Stilreferenzen verketten. Wenn Sie versuchen, eine 11. Referenz hinzuzufügen, gibt der Node einen Fehler aus.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`style_reference`| Eine Liste von Stilreferenz-Einträgen, die jeweils eine URL und einen Stärkewert enthalten. Speisen Sie diese Ausgabe in einen Krea 2 Image-Node ein.| STYLE_REF  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Krea2StyleReferenceNode/de.md)

* * *

**Source fingerprint (SHA-256):** `6f68e5eea264e77beed4f9c5f4c8830fce7c25dfac813ffbf1951eafbb7edf72`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Krea2StyleReferenceNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Krea2StyleReferenceNode)

[Krea 2 Bild](https://docs.comfy.org/de/built-in-nodes/Krea2ImageNode)[Krea 3 Bild](https://docs.comfy.org/de/built-in-nodes/Krea3ImageNode)
