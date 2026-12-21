---
url: https://docs.comfy.org/de/built-in-nodes/Hi3DImageToModelNode/
title: Hi3D: Bild zu Modell - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:26.666750+00:00
---

# Hi3D: Bild zu Modell - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Hi3DImageToModelNode/

3d

# Hi3D: Bild zu Modell - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Erzeugen Sie mit Hi3D v3.0 ein 3D-Modell aus einem einzelnen Bild.

Seite kopierenSeite kopieren

Erzeugen Sie mit Hi3D v3.0 ein 3D-Modell aus einem einzelnen Bild. Wählen Sie eine Stufe: Flash ist am schnellsten und bestimmt die Flächenanzahl selbst; bei Quality und Master können Sie ein Flächenbudget für das endgültige Mesh festlegen. Der Node gibt eine Datei zurück – eine texturierte GLB oder eine einfache STL zum Drucken.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Bild`| Bild des Objekts, das in ein 3D-Modell umgewandelt werden soll.| IMAGE| Ja| Einzelbild  
`Modell`| Qualitätsstufe. `"Flash"` ist am schnellsten und bestimmt die Flächenanzahl selbst; bei `"Quality"` und `"Master"` können Sie `face_count` auf bis zu 2.000.000 bzw. 5.000.000 Flächen festlegen. Die Auswahl einer Stufe blendet deren Eingaben `texture`, `remove_background`, `format` und `seed` ein.| DYNAMIC_COMBO| Ja| `"Flash"`  
`"Quality"`  
`"Master"`  
  
### Flash Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`texture`| `"geometry only"` überspringt die Texturierung, `"texture"` fügt die Farbkarte hinzu, `"texture + PBR"` fügt eine Metall-Rauheits-Karte hinzu (Standard: `"texture + PBR"`).| COMBO| Ja| `"geometry only"`  
`"texture"`  
`"texture + PBR"`  
`remove_background`| Schneidet das Motiv aus dem Hintergrund aus (Standard: True). Ausschalten, um die gesamte Szene einschließlich Hintergrund aufzubauen.| BOOLEAN| Ja| True / False  
`format`| Ausgabedateiformat (Standard: `"GLB"`). STL hat keine Textur.| COMBO| Ja| `"GLB"`  
`"STL"`  
`seed`| Seed, der steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 42).| INT| Ja| 0 bis 2147483647  
  
### Quality Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`texture`| `"geometry only"` überspringt die Texturierung, `"texture"` fügt die Farbkarte hinzu, `"texture + PBR"` fügt eine Metall-Rauheits-Karte hinzu (Standard: `"texture + PBR"`).| COMBO| Ja| `"geometry only"`  
`"texture"`  
`"texture + PBR"`  
`face_count`| Anzahl der Flächen im erzeugten Mesh (Standard: 2000000).| INT| Ja| 100000 bis 2000000 (Schritt 10000)  
`remove_background`| Schneidet das Motiv aus dem Hintergrund aus (Standard: True). Ausschalten, um die gesamte Szene einschließlich Hintergrund aufzubauen.| BOOLEAN| Ja| True / False  
`format`| Ausgabedateiformat (Standard: `"GLB"`). STL hat keine Textur.| COMBO| Ja| `"GLB"`  
`"STL"`  
`seed`| Seed, der steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 42).| INT| Ja| 0 bis 2147483647  
  
### Master Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`texture`| `"geometry only"` überspringt die Texturierung, `"texture"` fügt die Farbkarte hinzu, `"texture + PBR"` fügt eine Metall-Rauheits-Karte hinzu (Standard: `"texture + PBR"`).| COMBO| Ja| `"geometry only"`  
`"texture"`  
`"texture + PBR"`  
`face_count`| Anzahl der Flächen im erzeugten Mesh (Standard: 5000000).| INT| Ja| 100000 bis 5000000 (Schritt 10000)  
`remove_background`| Schneidet das Motiv aus dem Hintergrund aus (Standard: True). Ausschalten, um die gesamte Szene einschließlich Hintergrund aufzubauen.| BOOLEAN| Ja| True / False  
`format`| Ausgabedateiformat (Standard: `"GLB"`). STL hat keine Textur.| COMBO| Ja| `"GLB"`  
`"STL"`  
`seed`| Seed, der steuert, ob der Node erneut ausgeführt wird; die Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 42).| INT| Ja| 0 bis 2147483647  
  
**Hinweis:** `"Flash"` hat keine Eingabe `face_count`; die Flächenanzahl wird selbst gewählt.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`model_3d`| Das erzeugte 3D-Modell im ausgewählten Format.| FILE3D  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DImageToModelNode/de.md)

* * *

**Source fingerprint (SHA-256):** `df3a70b35d8d4d98ab0a7460e9aa7da697eca0a369b3fea9fc0762b92369e043`

Zuletzt geändert am 21. Dezember 2026

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Hi3DImageToModelNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Hi3DImageToModelNode)

[ByteDanceSeed3DImageToModel](https://docs.comfy.org/de/built-in-nodes/ByteDanceSeed3DImageToModel)[Hi3D: Bild zu Relief](https://docs.comfy.org/de/built-in-nodes/Hi3DImageToReliefNode)
