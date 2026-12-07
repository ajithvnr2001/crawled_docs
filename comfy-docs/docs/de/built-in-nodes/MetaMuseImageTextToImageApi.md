---
url: https://docs.comfy.org/de/built-in-nodes/MetaMuseImageTextToImageApi/
title: Meta Muse Text zu Bild - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:37:48.631706+00:00
---

# Meta Muse Text zu Bild - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/de/built-in-nodes/MetaMuseImageTextToImageApi/

Meta

# Meta Muse Text zu Bild - ComfyUI Built-in Node Documentation

Seite kopierenSeite kopieren

Meta Muse Image Text to Image erzeugt Bilder aus einem Text-Prompt unter Verwendung von Metas Muse Image-Modell.

Seite kopierenSeite kopieren

Meta Muse Image Text to Image erzeugt Bilder aus einem Text-Prompt unter Verwendung von Metas Muse Image-Modell. Das Modell reflektiert den Prompt vor dem Rendern und kann während der Planung des Bildes Websuche, Bildsuche und Codeausführung verwenden. Der Node ruft die Muse Image API auf und gibt das resultierende Bild oder die resultierenden Bilder zurück.

## Eingaben

### Gemeinsame Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`model`| Zu verwendendes Modell.| DYNAMIC_COMBO| Ja| `"muse-image-1.0"`  
  
Wenn Sie ein Modell in der Liste auswählen, werden die Einstellungen angezeigt, die dieses Modell unterstützt. Das einzige verfügbare Modell ist `muse-image-1.0`; seine Einstellungen sind unten aufgeführt.

### muse-image-1.0 Eingaben

Parameter| Beschreibung| Datentyp| Erforderlich| Bereich  
---|---|---|---|---  
`prompt`| Prompt, der das Bild beschreibt. Das Modell reflektiert den Prompt und kann vor dem Rendern seine integrierte Web- und Bildsuche verwenden.| STRING| Ja| Mehrzeiliger Text, mindestens 1 Zeichen  
`aspect_ratio`| Seitenverhältnis der Ausgabe. Bilder werden mit etwa 2,5 Megapixeln gerendert (1:1 ist 1600x1600, 16:9 ist 2048x1152); „auto“ lässt das Modell anhand des Prompts wählen.| COMBO| Ja| `"auto"`  
`"1:1"`  
`"3:2"`  
`"2:3"`  
`"4:3"`  
`"3:4"`  
`"5:4"`  
`"4:5"`  
`"16:9"`  
`"9:16"`  
`"21:9"`  
`"9:21"`  
`"2:1"`  
`"1:2"`  
`reasoning_strength`| Wie stark das Modell nachdenkt, plant und sich vor dem Rendern selbst verfeinert.| COMBO| Ja| `"high"`  
`"low"`  
`enable_web_search`| Lässt das Modell während der Planung des Bildes das Web nach Fakten und aktuellen Informationen durchsuchen.| BOOLEAN| Nein| True  
False (Standard: True)  
`enable_image_search`| Lässt das Modell während der Planung des Bildes nach Referenzbildern suchen.| BOOLEAN| Nein| True  
False (Standard: True)  
`enable_shell`| Lässt das Modell während der Planung Code ausführen, für präzise Layouts, Diagramme und Schaubilder; wenn deaktiviert, werden Mengen und Ausrichtung angenähert.| BOOLEAN| Nein| True  
False (Standard: True)  
`seed`| Seed, der bestimmt, ob der Node erneut ausgeführt werden soll; die API hat keinen Seed, daher sind die tatsächlichen Ergebnisse unabhängig von diesem Wert nicht deterministisch.| INT| Ja| 0 – 2147483647 (Standard: 42)  
  
Hinweis: Der Prompt muss mindestens ein Zeichen enthalten. Wenn `aspect_ratio` auf „auto“ gesetzt ist, wird keine explizite Größe an die API gesendet und das Modell entscheidet die Ausgabegröße anhand des Prompts. Der Parameter `seed` steuert nur, wann der Node erneut ausgeführt wird; er wird nicht an die API gesendet, sodass die generierten Ergebnisse nicht deterministisch sind.

## Ausgaben

Ausgabenname| Beschreibung| Datentyp  
---|---|---  
`image`| Das von der API zurückgegebene generierte Bild, dekodiert und als Batch-Bild bereitgestellt. Wenn die API-Antwort mehrere Bilder enthält, werden sie zu einem Batch zusammengefasst.| IMAGE  
  
> Diese Dokumentation wurde von KI generiert. Wenn Sie Fehler finden oder Verbesserungsvorschläge haben, tragen Sie gerne dazu bei! [Auf GitHub bearbeiten](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MetaMuseImageTextToImageApi/de.md)

* * *

**Source fingerprint (SHA-256):** `59ebd72fab3db44a35ceac723606de4eabb5fe2b690d0b701db50e0e22a9e699`

War diese Seite hilfreich?

JaNein

[Änderungen vorschlagen](https://github.com/comfy-org/docs/edit/main/de/built-in-nodes/MetaMuseImageTextToImageApi.mdx)[Problem melden](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/de/built-in-nodes/MetaMuseImageTextToImageApi)

[Meta Muse Bildbearbeitung](https://docs.comfy.org/de/built-in-nodes/MetaMuseImageEditApi)[OpenAI GPT Image 2](https://docs.comfy.org/de/built-in-nodes/OpenAIGPTImage1)
