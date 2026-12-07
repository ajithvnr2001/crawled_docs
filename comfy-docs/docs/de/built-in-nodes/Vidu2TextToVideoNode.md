---
url: https://docs.comfy.org/de/built-in-nodes/Vidu2TextToVideoNode/
title: Vidu2 Text-zu-Video-Generierung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:27.305485+00:00
---

# Vidu2 Text-zu-Video-Generierung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Vidu2TextToVideoNode/

Vidu

# Vidu2 Text-zu-Video-Generierung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node „Vidu2 Text-to-Video Generation“ erstellt ein Video aus einer Textbeschreibung.

Seite kopierenSeite kopieren

Der Node „Vidu2 Text-to-Video Generation“ erstellt ein Video aus einer Textbeschreibung. Er verbindet sich mit einer externen API, um Videoinhalte basierend auf Ihrem Prompt zu generieren, sodass Sie Länge, visuellen Stil und Format des Videos steuern können.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Das KI-Modell, das für die Videogenerierung verwendet werden soll. Derzeit ist nur ein Modell verfügbar.| COMBO| Ja| `"viduq2"`  
`Prompt`| Eine Textbeschreibung für die Videogenerierung mit einer maximalen Länge von 2000 Zeichen.| STRING| Ja| -  
`Dauer`| Die Länge des generierten Videos in Sekunden. Der Wert kann über einen Schieberegler angepasst werden (Standard: 5).| INT| Nein| 1 bis 10  
`Seed`| Eine Zahl, die verwendet wird, um die Zufälligkeit der Generierung zu steuern, wodurch reproduzierbare Ergebnisse ermöglicht werden. Sie kann nach der Generierung gesteuert werden (Standard: 1).| INT| Nein| 0 bis 2147483647  
`Seitenverhältnis`| Das proportionale Verhältnis zwischen Breite und Höhe des Videos.| COMBO| Nein| `"16:9"`  
`"9:16"`  
`"3:4"`  
`"4:3"`  
`"1:1"`  
`Auflösung`| Die Pixelabmessungen des generierten Videos. Dies ist ein erweiterter Parameter.| COMBO| Nein| `"720p"`  
`"1080p"`  
`Hintergrundmusik`| Ob dem generierten Video Hintergrundmusik hinzugefügt werden soll (Standard: False). Dies ist ein erweiterter Parameter.| BOOLEAN| Nein| -  
  
## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`output`| Die generierte Videodatei.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Vidu2TextToVideoNode/de.md)

* * *

**Source fingerprint (SHA-256):** `27b7c05ae1b3b23d07e775f67474ecef1ffc0bd8240f4aa2219e15949d854f27`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Vidu2TextToVideoNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Vidu2TextToVideoNode)

[Vidu2 Start-/Endbild-zu-Video-Generierung](https://docs.comfy.org/de/built-in-nodes/Vidu2StartEndToVideoNode)[Vidu Q3 Bild-zu-Video-Generierung](https://docs.comfy.org/de/built-in-nodes/Vidu3ImageToVideoNode)
