---
url: https://docs.comfy.org/de/built-in-nodes/VOIDQuadmaskPreprocess/
title: VOID-Quadmask-Vorverarbeitung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:25.101641+00:00
---

# VOID-Quadmask-Vorverarbeitung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/VOIDQuadmaskPreprocess/

Mask

# VOID-Quadmask-Vorverarbeitung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node VOIDQuadmaskPreprocess bereitet eine Maske für das VOID-Inpainting vor, indem er sie in eine spezielle vierstufige „Quadmask“ umwandelt.

Seite kopierenSeite kopieren

## Überblick

Der Node VOIDQuadmaskPreprocess bereitet eine Maske für das VOID-Inpainting vor, indem er sie in eine spezielle vierstufige „Quadmask“ umwandelt. Er nimmt eine Eingabemaske entgegen, dilatiert optional den primären Bereich und quantisiert anschließend die Maskenwerte in vier verschiedene Stufen, die unterschiedliche semantische Bereiche repräsentieren (primäres Objekt, Überlappung, betroffener Bereich und Hintergrund). Schließlich invertiert und normalisiert er die Maske, sodass die Ausgabewerte im Bereich [0, 1] liegen, wobei 1,0 den zu entfernenden Bereich und 0,0 den zu behaltenden Bereich angibt.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Maske`| Die Eingabemaske, die vorverarbeitet werden soll.| MASK| Ja| N/A  
`Dilationsbreite`| Dilatationsradius für den primären Maskenbereich. Ein Wert von 0 bedeutet, dass keine Dilatation angewendet wird. (Standard: 0)| INT| Nein| 0 bis 50 (Schritt: 1)  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`quadmask`| Die vorverarbeitete Quadmask mit Werten in [0, 1], die vier diskrete Stufen repräsentiert: 1,0 (primäres zu entfernendes Objekt), ~0,75 (Überlappung von primärem und betroffenem Bereich), ~0,50 (betroffener Bereich) und 0,0 (zu behaltender Hintergrund).| MASK  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/VOIDQuadmaskPreprocess/de.md)

* * *

**Source fingerprint (SHA-256):** `a972ff74686baaa3a3659a74517d3b6f7335e8f62d09be9329d0e71d1fad137a`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/VOIDQuadmaskPreprocess.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/VOIDQuadmaskPreprocess)

[Schwellenwertmaske](https://docs.comfy.org/de/built-in-nodes/ThresholdMask)[SeedVR2-Ausgabe nachbearbeiten](https://docs.comfy.org/de/built-in-nodes/SeedVR2PostProcessing)
