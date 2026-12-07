---
url: https://docs.comfy.org/de/built-in-nodes/NormalizeImages/
title: Bildfarben normalisieren - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:54.692192+00:00
---

# Bildfarben normalisieren - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/NormalizeImages/

Color

# Bildfarben normalisieren - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node normalisiert die Farben eines Eingabebildes

Seite kopierenSeite kopieren

Dieser Node normalisiert die Farben eines Eingabebildes, indem er seine Pixelwerte basierend auf einem angegebenen Mittelwert und einer angegebenen Standardabweichung anpasst. Von jedem Pixel wird der Mittelwert subtrahiert und anschließend durch die Standardabweichung dividiert. Dies ist ein üblicher Schritt, um Bilddaten vor der weiteren Verarbeitung zu standardisieren.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`image`| Das Eingabebild, das normalisiert werden soll.| IMAGE| Ja| -  
`mean`| Mittelwert für die Normalisierung (Standard: 0.5).| FLOAT| Nein| 0.0 - 1.0  
`std`| Standardabweichung für die Normalisierung (Standard: 0.5).| FLOAT| Nein| 0.001 - 1.0  
  
Die Parameter `mean` und `std` steuern die auf das Eingabebild angewendete Normalisierung. Der Standardwert für beide Parameter ist 0.5. Hinweis: Wenn das Eingabebild einen Alpha-Kanal (Transparenz) besitzt, wird dieser Kanal nicht normalisiert. Er wird unverändert in die Ausgabe kopiert, da Alpha Transparenz und nicht Farbe speichert. Hinweis: Der Node funktioniert mit jeder Batch-Größe, sodass mehrere Bilder gleichzeitig verarbeitet werden können.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`image`| Das resultierende Bild, nachdem der Normalisierungsprozess angewendet wurde. Die Pixelwerte werden unter Verwendung des angegebenen Mittelwerts und der angegebenen Standardabweichung angepasst, und der Alpha-Kanal (falls vorhanden) bleibt erhalten.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/NormalizeImages/de.md)

* * *

**Source fingerprint (SHA-256):** `30c0587265754842ff7d1e5f339fc934b58d59bb3ba18716c2a1f9679f2d561d`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/NormalizeImages.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/NormalizeImages)

[YUV-Bild in RGB umwandeln](https://docs.comfy.org/de/built-in-nodes/ImageYUVToRGB)[Maskierte Bildkomposition](https://docs.comfy.org/de/built-in-nodes/ImageCompositeMasked)
