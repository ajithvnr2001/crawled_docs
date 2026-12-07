---
url: https://docs.comfy.org/de/built-in-nodes/Rodin3D_Regular/
title: Rodin 3D-Generierung \u2013 Regul\u00e4re Generierung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:05.926016+00:00
---

# Rodin 3D-Generierung – Reguläre Generierung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Rodin3D_Regular/

Rodin

# Rodin 3D-Generierung – Reguläre Generierung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Rodin 3D Regular erzeugt 3D-Assets mithilfe der Rodin API.

Seite kopierenSeite kopieren

Der Node Rodin 3D Regular erzeugt 3D-Assets mithilfe der Rodin API. Er nimmt Eingabebilder entgegen und verarbeitet sie über den Rodin-Dienst, um 3D-Modelle zu erstellen. Der Node übernimmt den gesamten Workflow von der Aufgabenerstellung bis zum Herunterladen der endgültigen 3D-Modelldateien.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bilder`| Eingabebilder, die für die 3D-Modellgenerierung verwendet werden. Es können bis zu 5 Bilder bereitgestellt werden. Mindestens 1 Bild ist erforderlich.| IMAGE| Ja| -  
`Seed`| Zufälliger Seed-Wert für reproduzierbare Ergebnisse (Standard: 0).| INT| Nein| 0 bis 65535  
`Material_Type`| Typ des Materials, das auf das 3D-Modell angewendet wird (Standard: “PBR”).| STRING| Nein| `"PBR"`  
`"Shaded"`  
`Polygon_count`| Ziel-Polygonanzahl und Mesh-Typ für das generierte 3D-Modell (Standard: “18K-Quad”).| STRING| Nein| `"4K-Quad"`  
`"8K-Quad"`  
`"18K-Quad"`  
`"50K-Quad"<br>`”200K-Triangle”`  
  
**Hinweis:** Mindestens 1 Bild ist für die 3D-Modellgenerierung erforderlich. Es können maximal 5 Bilder bereitgestellt werden.

## Ausgaben

Ausgabenamen| Beschreibung| Datentyp  
---|---|---  
`3D Model Path`| Dateipfad zum generierten 3D-Modell (aus Gründen der Abwärtskompatibilität beibehalten).| STRING  
`GLB`| Das generierte 3D-Modell im GLB-Format.| FILE3DGLB  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Rodin3D_Regular/de.md)

* * *

**Source fingerprint (SHA-256):** `e0bd8ef311f33481fec877801dea80302eba076f2d9e12f52467e889242a9637`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Rodin3D_Regular.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Rodin3D_Regular)

[Rodin 3D Gen-2.5 – Text zu 3D](https://docs.comfy.org/de/built-in-nodes/Rodin3D_Gen25_Text)[Rodin 3D-Generierung – Skizzengenerierung](https://docs.comfy.org/de/built-in-nodes/Rodin3D_Sketch)
