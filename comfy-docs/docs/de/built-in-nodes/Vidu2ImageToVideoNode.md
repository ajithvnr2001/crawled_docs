---
url: https://docs.comfy.org/de/built-in-nodes/Vidu2ImageToVideoNode/
title: Vidu2 Bild-zu-Video-Generierung - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:38:27.395943+00:00
---

# Vidu2 Bild-zu-Video-Generierung - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/Vidu2ImageToVideoNode/

Vidu

# Vidu2 Bild-zu-Video-Generierung - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Node Vidu2 Image-to-Video Generation erstellt eine Videosequenz, die von einem einzelnen Eingabebild ausgeht.

Seite kopierenSeite kopieren

Der Node Vidu2 Image-to-Video Generation erstellt eine Videosequenz, die von einem einzelnen Eingabebild ausgeht. Er verwendet ein angegebenes Vidu2-Modell, um die Szene anhand eines optionalen Text-Prompts zu animieren, und steuert dabei die Länge, Auflösung und Bewegungsintensität des Videos.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Das Vidu2-Modell, das für die Videogenerierung verwendet wird. Verschiedene Modelle bieten unterschiedliche Kompromisse zwischen Geschwindigkeit und Qualität.| COMBO| Ja| `"viduq2-pro-fast"`  
`"viduq2-pro"`  
`"viduq2-turbo"`  
`Bild`| Ein Bild, das als Startframe des generierten Videos verwendet wird. Es ist nur ein Bild erlaubt.| IMAGE| Ja| -  
`Prompt`| Ein optionaler Text-Prompt für die Videogenerierung (maximal 2000 Zeichen). Standard ist eine leere Zeichenkette.| STRING| Nein| -  
`Dauer`| Die Länge des generierten Videos in Sekunden. Standard ist 5.| INT| Ja| 1 bis 10  
`Seed`| Ein Seed-Wert für die Zufallszahlengenerierung, um reproduzierbare Ergebnisse sicherzustellen. Standard ist 1.| INT| Nein| 0 bis 2147483647  
`Auflösung`| Die Ausgabauflösung des generierten Videos. Dies ist ein erweiterter Parameter.| COMBO| Ja| `"720p"`  
`"1080p"`  
`Bewegungsamplitude`| Die Bewegungsamplitude von Objekten im Frame. Dies ist ein erweiterter Parameter.| COMBO| Ja| `"auto"`  
`"small"`  
`"medium"`  
`"large"`  
  
**Einschränkungen:**

  * Die Eingabe `image` muss genau ein Bild enthalten.
  * Das Seitenverhältnis des Eingabebilds muss zwischen 1:4 und 4:1 liegen.
  * Der Text für `prompt` ist auf maximal 2000 Zeichen begrenzt.



## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`output`| Die generierte Videodatei.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Vidu2ImageToVideoNode/de.md)

* * *

**Source fingerprint (SHA-256):** `4cf56654286561f3d211ce50d0dce141880fe0e0a63aa45ab41ae0ff5ab6ccc3`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/Vidu2ImageToVideoNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/Vidu2ImageToVideoNode)

[Google Veo 3 Videogenerierung](https://docs.comfy.org/de/built-in-nodes/Veo3VideoGenerationNode)[Vidu2 Referenz-zu-Video-Generierung](https://docs.comfy.org/de/built-in-nodes/Vidu2ReferenceVideoNode)
