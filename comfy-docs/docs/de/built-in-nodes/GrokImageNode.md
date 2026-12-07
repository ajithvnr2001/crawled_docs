---
url: https://docs.comfy.org/de/built-in-nodes/GrokImageNode/
title: Grok Image - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:24.110113+00:00
---

# Grok Image - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/GrokImageNode/

Grok

# Grok Image - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Grok Image-Node generiert ein oder mehrere Bilder aus einer Textbeschreibung mithilfe des Grok-KI-Modells.

Seite kopierenSeite kopieren

Der Grok Image-Node generiert ein oder mehrere Bilder aus einer Textbeschreibung mithilfe des Grok-KI-Modells. Er sendet Ihren Prompt an einen externen Dienst und gibt die generierten Bilder als Tensoren zurück, die in Ihrem Workflow verwendet werden können.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`Modell`| Das spezifische Grok-Modell, das für die Bilderzeugung verwendet werden soll. Unterschiedliche Modelle können unterschiedliche Qualität, Geschwindigkeit oder Funktionen bieten.| COMBO| Ja| `"grok-imagine-image-2.0"`  
`"grok-imagine-image-quality"`  
`"grok-imagine-image-pro"`  
`"grok-imagine-image"`  
`Prompt`| Der Text-Prompt, der zum Generieren des Bildes verwendet wird. Diese Beschreibung gibt der KI vor, was erstellt werden soll. Muss mindestens 1 Zeichen lang sein (Text, der nur aus Leerzeichen besteht, wird nicht akzeptiert).| STRING| Ja| N/A  
`aspect_ratio`| Das gewünschte Breiten-Höhen-Verhältnis für das generierte Bild.| COMBO| Ja| `"1:1"`  
`"2:3"`  
`"3:2"`  
`"3:4"`  
`"4:3"`  
`"9:16"`  
`"16:9"`  
`"9:19.5"`  
`"19.5:9"`  
`"9:20"`  
`"20:9"`  
`"1:2"`  
`"2:1"`  
`number_of_images`| Anzahl der zu generierenden Bilder (Standard: 1).| INT| Ja| 1 bis 10  
`Seed`| Seed, anhand dessen bestimmt wird, ob der Node erneut ausgeführt werden soll; die tatsächlichen Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 0).| INT| Ja| 0 bis 2147483647  
`Auflösung`| Die gewünschte Ausgabeauflösung für die generierten Bilder (Standard: „1K“).| COMBO| Nein| `"1K"`  
`"2K"`  
`Qualität`| Qualitätsstufe, die nur vom Modell `grok-imagine-image-2.0` unterstützt wird (Standard: „medium“; „low“ ist eine der verfügbaren Optionen). Bei allen anderen Modellen wird diese Einstellung ignoriert.| COMBO| Nein| Mehrere Optionen verfügbar  
  
**Hinweis:** Der Parameter `seed` wird hauptsächlich verwendet, um zu steuern, wann der Node innerhalb eines Workflows erneut ausgeführt wird. Aufgrund der Natur des externen KI-Dienstes sind die generierten Bilder nicht reproduzierbar und über mehrere Ausführungen hinweg nicht identisch, selbst bei identischem Seed. **Hinweis zur Preisgestaltung:** Die Kosten für die Generierung von Bildern hängen vom ausgewählten `model`, `resolution`, `quality` und `number_of_images` ab. Beim Modell `grok-imagine-image-2.0` kostet die Qualität „low“ 0,04 proBildbei1K−Auflo¨sungund0,06pro Bild bei 1K-Auflösung und 0,06proBildbei1K−Auflo¨sungund0,06 pro Bild bei 2K-Auflösung; andere Qualitätsstufen kosten 0,06 proBildbei1Kund0,08pro Bild bei 1K und 0,08proBildbei1Kund0,08 pro Bild bei 2K. `grok-imagine-image-quality` und `grok-imagine-image-pro` wurden von xAI eingestellt und laufen jetzt als `grok-imagine-image-2.0` mit niedriger Qualität, sie kosten daher 0,04 proBildbei1Kund0,06pro Bild bei 1K und 0,06proBildbei1Kund0,06 pro Bild bei 2K. Das Modell `grok-imagine-image` kostet 0,02 $ pro Bild.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`output`| Das generierte Bild oder ein Batch von Bildern. Wenn `number_of_images` 1 ist, wird ein einzelner Bild-Tensor zurückgegeben. Wenn der Wert größer als 1 ist, wird ein Batch von Bild-Tensoren zurückgegeben.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GrokImageNode/de.md)

* * *

**Source fingerprint (SHA-256):** `c5d9f7f0b5c922896495b974708eac70d023a53816b8d584764356e83c859175`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/GrokImageNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/GrokImageNode)

[Grok Image Edit](https://docs.comfy.org/de/built-in-nodes/GrokImageEditNodeV2)[HitPaw Allgemeine Bildverbesserung](https://docs.comfy.org/de/built-in-nodes/HitPawGeneralImageEnhance)
