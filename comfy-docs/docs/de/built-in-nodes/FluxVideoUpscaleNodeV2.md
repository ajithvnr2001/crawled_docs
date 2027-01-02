---
url: https://docs.comfy.org/de/built-in-nodes/FluxVideoUpscaleNodeV2/
title: Flux Video Upscale - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:30.409722+00:00
---

# Flux Video Upscale - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/FluxVideoUpscaleNodeV2/

Video

# Flux Video Upscale - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Flux Video Upscale V2 vergrößert ein Video mit dem FLUX Video Upscaler V2, entweder auf eine feste Bildgröße von 1080p, 2K oder 4K oder um das 1- bis 5-Fache.

Seite kopierenSeite kopieren

Flux Video Upscale V2 vergrößert ein Video mit dem FLUX Video Upscaler V2, entweder auf eine feste Bildgröße von 1080p, 2K oder 4K oder um das 1- bis 5-Fache. Der Kreativmodus stellt feine Details wieder her und erfindet sie, was zu generiertem Material passt; der Präzisionsmodus schärft die Quelle, ohne sie zu verändern, was zu Gesichtern, Produkten und realem Filmmaterial passt. Der Clip wird hochgeladen, der BFL-Auftrag wird abgefragt, und das fertige Video kommt mit der Bildrate der Quelle bis zu 30 fps zurück (60 fps werden zu 30 fps).

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Video`| Quellclip von bis zu 60 Sekunden mit einem Seitenverhältnis zwischen 1:4 und 4:1; Clips von bis zu 61 Sekunden werden auf 60 gekürzt. Die Ausgabe behält die Bildrate der Quelle bis zu 30 fps (60 fps werden zu 30 fps) und ist auf etwa 14,4 Megapixel pro Bild begrenzt.| VIDEO| Ja| Bis zu 60 Sekunden Dauer; Seitenverhältnis zwischen 1:4 und 4:1  
`Zielauflösung`| Ausgabegröße. `"1080p"`, `"2K"` und `"4K"` passen das Ergebnis in 1920x1080, 2560x1440 oder 3840x2160 Pixel ein, bei Hochformatclips gedreht; `"by factor"` verwendet stattdessen `upscale_factor`. Eine Quelle, die zu klein ist, um das Ziel beim maximalen Faktor (5x im Kreativmodus, 3x im Präzisionsmodus) auszufüllen, wird kleiner ausgegeben.| DYNAMIC_COMBO| Ja| `"2K"`  
`"4K"`  
`"1080p"`  
`"by factor"`  
`Modus`| `"creative"` stellt feine Details wieder her und erfindet sie; am besten für generiertes Material, Texturen und Landschaften. `"precise"` schärft die Quelle, ohne sie zu verändern, für Gesichter, Produkte und reales Filmmaterial. (Standard: `"creative"`)| COMBO| Ja| `"creative"`  
`"precise"`  
`Prompt`| Optionale Beschreibung des Clips in vollständigen Sätzen, die die verbesserten Details steuert; der Kreativmodus ignoriert Phrasen aus drei oder weniger Wörtern. Leer lassen für einen neutralen Upscale. (Standard: leer)| STRING| Ja| Mehrzeiliger Text  
`Automatisches Herunterskalieren`| Quellen, die zu groß sind, herunterskalieren, anstatt sie abzulehnen: über 2560x1440 Pixel in der Fläche oder über der Zielauflösung. Das Seitenverhältnis bleibt erhalten. (Standard: true)| BOOLEAN| Ja| true  
false  
`Sicherheitstoleranz`| Moderationstoleranz, 0 ist am strengsten. (Standard: 2, erweiterter Parameter)| INT| Ja| 0 bis 4  
`Seed`| Der Seed steuert, ob der Node erneut ausgeführt werden soll; FLUX wählt seinen eigenen Seed, sodass die tatsächlichen Ergebnisse unabhängig von diesem Wert nicht deterministisch sind. (Standard: 42)| INT| Ja| 0 bis 4294967295  
  
### Eingaben für „by factor“

Diese Eingaben erscheinen, wenn `target_resolution` auf `"by factor"` gesetzt ist.

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`upscale_factor`| Ausgabegröße relativ zur Quelle: bis zu 5x im Kreativmodus und 3x im Präzisionsmodus; 1x verfeinert den Clip, ohne ihn zu vergrößern. Die Obergrenze von etwa 14,4 Megapixeln pro Bild begrenzt den Faktor: Eine 720p-Quelle erreicht etwa 3,9x. (Standard: 2.0)| FLOAT| Ja| 1.0 bis 5.0 (Schritt: 0.1)  
  
Eine Zielgröße wird als Upscale-Faktor angewendet, der auf das Moduslimit begrenzt wird (5x im Kreativmodus, 3x im Präzisionsmodus). Eine Quelle, die zu klein ist, um den Rahmen bei diesem Faktor auszufüllen, wird daher kleiner ausgegeben, und eine Quelle, die größer als das Ziel ist, wird zuerst herunterskaliert. Bei ausgeschaltetem `auto_downscale` bricht der Node mit einem Fehler ab, anstatt herunterzuskalieren. Die Ausgabe behält die Bildrate der Quelle bis zu 30 fps (60 fps werden zu 30 fps) und ist auf etwa 14,4 Megapixel pro Bild begrenzt, sodass sehr große Quellen möglicherweise um weniger als den angeforderten Faktor hochskaliert werden. Jede Seite der Ausgabe muss mindestens 130 Pixel lang sein.

## Ausgaben

Ausgabename| Beschreibung| Datentyp  
---|---|---  
`video`| Der hochskalierte Videoclip.| VIDEO  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FluxVideoUpscaleNodeV2/de.md)

* * *

**Source fingerprint (SHA-256):** `da388adcfa1bac33bde892d633b79bc920679c929f8ae8c4789d7241a9b34ab1`

Zuletzt geändert am 1. Januar 2027

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/FluxVideoUpscaleNodeV2.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/FluxVideoUpscaleNodeV2)

[Pruna P-Video Upscale](https://docs.comfy.org/de/built-in-nodes/PrunaPVideoUpscaleNode)[Kling 4.0 Video bearbeiten](https://docs.comfy.org/de/built-in-nodes/Kling4EditVideoNode)
