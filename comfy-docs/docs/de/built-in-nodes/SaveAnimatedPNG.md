---
url: https://docs.comfy.org/de/built-in-nodes/SaveAnimatedPNG/
title: Animiertes PNG speichern - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:09.542022+00:00
---

# Animiertes PNG speichern - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SaveAnimatedPNG/

Bild

# Animiertes PNG speichern - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der SaveAnimatedPNG-Node dient zum Erstellen und Speichern animierter PNG-Bilder aus einer Sequenz von Frames.

Seite kopierenSeite kopieren

Der SaveAnimatedPNG-Node dient zum Erstellen und Speichern animierter PNG-Bilder aus einer Sequenz von Frames. Er übernimmt das Zusammenfügen einzelner Bild-Frames zu einer zusammenhängenden Animation und ermöglicht die Anpassung von Frame-Dauer, Schleifen und die Einbeziehung von Metadaten.

## Eingaben

Feld| Beschreibung| Datentyp  
---|---|---  
`images`| Eine Liste von Bildern, die verarbeitet und als animiertes PNG gespeichert werden sollen. Jedes Bild in der Liste stellt einen Frame der Animation dar.| `IMAGE`  
`filename_prefix`| Gibt den Basisnamen für die Ausgabedatei an, der als Präfix für die generierten animierten PNG-Dateien verwendet wird.| `STRING`  
`fps`| Die Bildrate (Frames pro Sekunde) für die Animation, die steuert, wie schnell die Frames angezeigt werden.| `FLOAT`  
`compress_level`| Die auf die animierten PNG-Dateien angewendete Komprimierungsstufe, die Dateigröße und Bildklarheit beeinflusst.| `INT`  
  
## Ausgaben

Feld| Beschreibung| Datentyp  
---|---|---  
`ui`| Stellt eine UI-Komponente bereit, die die generierten animierten PNG-Bilder anzeigt und angibt, ob die Animation aus einem Einzelbild oder mehreren Frames besteht.| N/A  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SaveAnimatedPNG/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SaveAnimatedPNG.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SaveAnimatedPNG)

[Bild/Maske skalieren](https://docs.comfy.org/de/built-in-nodes/ResizeImageMaskNode)[Animiertes WEBP speichern](https://docs.comfy.org/de/built-in-nodes/SaveAnimatedWEBP)
