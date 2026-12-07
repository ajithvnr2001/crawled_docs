---
url: https://docs.comfy.org/de/built-in-nodes/GrokImageEditNode/
title: Grok Image Edit - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:24.276644+00:00
---

# Grok Image Edit - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/GrokImageEditNode/

Grok

# Grok Image Edit - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Der Grok Image Edit-Node modifiziert ein vorhandenes Bild basierend auf einem Text-Prompt.

Seite kopierenSeite kopieren

Der Grok Image Edit-Node modifiziert ein vorhandenes Bild basierend auf einem Text-Prompt. Er sendet die Eingabebilder und Ihre Beschreibung an die Grok-API und gibt ein oder mehrere neu generierte Bilder zurück, die dem Prompt folgen. Dieser Node ist als veraltet gekennzeichnet.

## Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Das spezifische KI-Modell, das für die Bildbearbeitung verwendet werden soll.| COMBO| Ja| `"grok-imagine-image-quality"`  
`"grok-imagine-image-pro"`  
`"grok-imagine-image"`  
`image`| Das oder die zu bearbeitenden Eingabebilder.| IMAGE| Ja|   
`prompt`| Der Text-Prompt, der zur Generierung des Bildes verwendet wird. Mehrzeiliger Text; muss mindestens ein Nicht-Leerraum-Zeichen enthalten.| STRING| Ja|   
`resolution`| Die Auflösung für das Ausgabebild.| COMBO| Ja| `"1K"`  
`"2K"`  
`number_of_images`| Anzahl der zu generierenden bearbeiteten Bilder (Standard: 1).| INT| Ja| 1 bis 10  
`seed`| Seed, um zu bestimmen, ob der Node erneut ausgeführt werden soll; die tatsächlichen Ergebnisse sind unabhängig vom Seed nicht deterministisch (Standard: 0).| INT| Ja| 0 bis 2147483647  
`aspect_ratio`| Das Seitenverhältnis für das Ausgabebild. Nur zulässig, wenn mehrere Bilder mit dem `image`-Eingang verbunden sind (Standard: “auto”).| COMBO| Nein| `"auto"`  
`"1:1"`  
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
  
**Hinweis:** `grok-imagine-image-quality` und `grok-imagine-image-pro` wurden von xAI eingestellt und laufen jetzt als `grok-imagine-image-2.0` mit niedriger Qualität. **Wichtige Einschränkungen:**

  * Der `image`-Eingang unterstützt bis zu 3 Bilder, außer bei Verwendung des Modells `grok-imagine-image-pro`, das nur 1 Eingabebild unterstützt.
  * Der Parameter `aspect_ratio` kann nur dann auf einen benutzerdefinierten Wert (nicht “auto”) gesetzt werden, wenn mehrere Bilder mit dem `image`-Eingang verbunden sind. Das Festlegen eines benutzerdefinierten Seitenverhältnisses bei einem einzelnen Eingabebild führt zu einem Fehler.
  * Der `prompt` muss mindestens ein Nicht-Leerraum-Zeichen enthalten.



## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`output`| Das oder die vom Node generierten bearbeiteten Bilder. Wenn mehr als ein Bild generiert wird, werden die Bilder zu einem einzigen Batch zusammengefügt.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GrokImageEditNode/de.md)

* * *

**Source fingerprint (SHA-256):** `8328824c1936120581305d11641d60cc44f4eb548f64ce5a6f325a6fbcfd2747`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/GrokImageEditNode.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/GrokImageEditNode)

[Nano Banana 2.1](https://docs.comfy.org/de/built-in-nodes/GeminiNanoBanana2V2)[Grok Image Edit](https://docs.comfy.org/de/built-in-nodes/GrokImageEditNodeV2)
