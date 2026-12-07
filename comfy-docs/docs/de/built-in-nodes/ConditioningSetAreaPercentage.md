---
url: https://docs.comfy.org/de/built-in-nodes/ConditioningSetAreaPercentage/
title: Konditionierung (Bereich mit Prozentsatz festlegen) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:09.908249+00:00
---

# Konditionierung (Bereich mit Prozentsatz festlegen) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/ConditioningSetAreaPercentage/

Transform

# Konditionierung (Bereich mit Prozentsatz festlegen) - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node ConditioningSetAreaPercentage ist darauf spezialisiert, den Einflussbereich von Conditioning-Elementen anhand prozentualer Werte anzupassen.

Seite kopierenSeite kopieren

Der Node ConditioningSetAreaPercentage ist darauf spezialisiert, den Einflussbereich von Conditioning-Elementen anhand prozentualer Werte anzupassen. Er ermöglicht die Angabe der Abmessungen und Position des Bereichs als Prozentsätze der Gesamtbildgröße sowie einen `strength`-Parameter, um die Intensität des Conditioning-Effekts zu modulieren.

## Eingaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`CONDITIONING`| Stellt die zu ändernden Conditioning-Elemente dar und dient als Grundlage für die Anwendung von Bereichs- und Strength-Anpassungen.| CONDITIONING  
`Breite`| Legt die Breite des Bereichs als Prozentsatz der gesamten Bildbreite fest und beeinflusst, wie stark das Conditioning horizontal auf das Bild wirkt.| `FLOAT`  
`Höhe`| Bestimmt die Höhe des Bereichs als Prozentsatz der gesamten Bildhöhe und beeinflusst die vertikale Ausdehnung des Conditioning-Einflusses.| `FLOAT`  
`x`| Gibt den horizontalen Startpunkt des Bereichs als Prozentsatz der gesamten Bildbreite an und positioniert den Conditioning-Effekt.| `FLOAT`  
`y`| Gibt den vertikalen Startpunkt des Bereichs als Prozentsatz der gesamten Bildhöhe an und positioniert den Conditioning-Effekt.| `FLOAT`  
`Stärke`| Steuert die Intensität des Conditioning-Effekts innerhalb des angegebenen Bereichs und ermöglicht eine Feinabstimmung seiner Wirkung.| `FLOAT`  
  
## Ausgaben

Parameter| Beschreibung| Datentyp  
---|---|---  
`CONDITIONING`| Gibt die geänderten Conditioning-Elemente mit aktualisierten Bereichs- und Strength-Parametern zurück, bereit für die weitere Verarbeitung oder Anwendung.| CONDITIONING  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ConditioningSetAreaPercentage/de.md)

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/ConditioningSetAreaPercentage.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/ConditioningSetAreaPercentage)

[Konditionierung (Bereich festlegen)](https://docs.comfy.org/de/built-in-nodes/ConditioningSetArea)[Konditionierung (Bereich mit Prozentsatz für Video festlegen)](https://docs.comfy.org/de/built-in-nodes/ConditioningSetAreaPercentageVideo)
