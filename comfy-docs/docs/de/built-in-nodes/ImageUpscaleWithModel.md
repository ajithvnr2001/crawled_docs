---
url: https://docs.comfy.org/de/built-in-nodes/ImageUpscaleWithModel/
title: Bild hochskalieren (mit Modell) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:32.059697+00:00
---

# Bild hochskalieren (mit Modell) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ImageUpscaleWithModel/

Upscaling

# Bild hochskalieren (mit Modell) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Dieser Node ist für das Hochskalieren von Bildern unter Verwendung eines angegebenen Upscale-Modells konzipiert.

Seite kopierenSeite kopieren

Dieser Node ist für das Hochskalieren von Bildern unter Verwendung eines angegebenen Upscale-Modells konzipiert. Er verwaltet den Upscaling-Prozess effizient, indem er das Bild an das geeignete Gerät anpasst, die Speichernutzung optimiert und das Upscale-Modell in gekachelter Weise anwendet, um potenzielle Fehler aufgrund von Speichermangel zu vermeiden.

## Eingaben

Parameter| Beschreibung| Comfy-Datentyp  
---|---|---  
`Upscale-Modell`| Das Upscale-Modell, das zum Hochskalieren des Bildes verwendet werden soll. Es ist entscheidend für die Definition des Hochskalierungsalgorithmus und seiner Parameter.| `UPSCALE_MODEL`  
`Bild`| Das Bild, das hochskaliert werden soll. Diese Eingabe ist wesentlich für die Bestimmung des Quellinhalts, der dem Hochskalierungsprozess unterzogen wird.| `IMAGE`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`image`| Das hochskalierte Bild, das vom Upscale-Modell verarbeitet wurde. Diese Ausgabe ist das Ergebnis der Hochskalierungsoperation und zeigt die verbesserte Auflösung oder Qualität.| `IMAGE`  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageUpscaleWithModel/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ImageUpscaleWithModel.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ImageUpscaleWithModel)

[Bild auf Gesamtpixelzahl skalieren](https://docs.comfy.org/de/built-in-nodes/ImageScaleToTotalPixels)[WanDancerPadKeyframes](https://docs.comfy.org/de/built-in-nodes/WanDancerPadKeyframes)
