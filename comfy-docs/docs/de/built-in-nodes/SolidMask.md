---
url: https://docs.comfy.org/de/built-in-nodes/SolidMask/
title: Einfarbige Maske erstellen - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:13.154993+00:00
---

# Einfarbige Maske erstellen - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/SolidMask/

Mask

# Einfarbige Maske erstellen - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der SolidMask-Node erzeugt eine gleichmäßige Maske mit einem angegebenen Wert über ihre gesamte Fläche.

Seite kopierenSeite kopieren

Der SolidMask-Node erzeugt eine gleichmäßige Maske mit einem angegebenen Wert über ihre gesamte Fläche. Er wurde entwickelt, um Masken mit bestimmten Abmessungen und Intensität zu erstellen, was bei verschiedenen Bildverarbeitungs- und Maskierungsaufgaben nützlich ist.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`Wert`| Legt den Intensitätswert der Maske fest und beeinflusst ihr Gesamtbild sowie ihren Nutzen in nachfolgenden Operationen.| FLOAT  
`Breite`| Bestimmt die Breite der erzeugten Maske und beeinflusst direkt ihre Größe und ihr Seitenverhältnis.| INT  
`Höhe`| Legt die Höhe der erzeugten Maske fest und beeinflusst ihre Größe und ihr Seitenverhältnis.| INT  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`mask`| Gibt eine gleichmäßige Maske mit den angegebenen Abmessungen und dem angegebenen Wert aus.| MASK  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SolidMask/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/SolidMask.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/SolidMask)

[Maske in Bild umwandeln](https://docs.comfy.org/de/built-in-nodes/MaskToImage)[Schwellenwertmaske](https://docs.comfy.org/de/built-in-nodes/ThresholdMask)
